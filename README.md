# Copy Fail Detection — CVE-2026-31431: Why Your File Integrity Monitoring Can't See It, and What Can

Defensive detection and mitigation guidance for **Copy Fail
(CVE-2026-31431)**, a Linux kernel local privilege escalation, written for
security staff at small organizations — in particular K-12 school district
(PSU) cybersecurity teams running Linux servers with Wazuh and auditd.

## What Copy Fail is, in plain terms

Copy Fail is a flaw in the Linux kernel's `algif_aead` crypto interface that
has been present since 2017. Any unprivileged user who is already logged into
a Linux system — a shell account, a compromised web application, a process
inside a container — can use it to become root. The public exploit is a
**732-byte Python script** that runs in **under a second**, involves no race
condition and no guessing, and works unmodified across the major
distributions.

Key facts:

- **Type:** local privilege escalation (LPE). The attacker needs a foothold
  first — but footholds are common: a web-form injection, a shared-hosting
  neighbor, a phished account, a CI job running outside code.
- **Affected:** Linux kernels **4.14 through 6.18.21** — essentially every
  major distribution released between 2017 and the patch. Fixed in kernel
  **6.18.22**.
- **It crosses container boundaries**, because the mechanism abuses the
  host-wide page cache (see below).
- **The original research names the at-risk profile directly:** schools,
  small businesses, and local government — organizations running Linux
  services without a large security team watching them.

## Why file integrity monitoring misses it completely

Most file integrity monitoring (FIM) — including Wazuh's syscheck — works by
watching files **on disk**: if `/etc/passwd` or a system binary changes on
the filesystem, you get an alert, and periodic hashes confirm the file is
untouched.

Copy Fail never touches the disk. It modifies the **in-memory page cache** —
the kernel's cached copy of a file, which is the copy the kernel actually
executes from. The on-disk file stays byte-for-byte identical. Its hash
stays clean. Your FIM reports nothing wrong, while the kernel runs the
attacker's modified version.

Two consequences worth internalizing:

1. **A clean FIM result is not evidence a system was not exploited this
   way.** Detection has to happen at the **syscall/behavior level** — the
   sequence of kernel operations the exploit performs — not at the file
   level.
2. **The page-cache write itself is undetectable after the fact.** Even the
   upstream detection authors state this plainly. What you can catch is the
   syscall chain around it, while it happens or in logged audit records.

## What this package gives you

- **START-HERE.md** — the plain-language version: how to check whether you
  are affected, the one-line mitigation, and the order to do things in.
- **docs/detection.md** — the technical detail: the auditd-based detection
  approach, what the upstream detection package contains and where to get
  it, and the module-block mitigation pattern this vulnerability shares
  with a whole family of Linux page-cache flaws.

## The upstream detection package — use theirs, not a copy

InsomniSec, the blog that covered this vulnerability in depth, publishes a
**free, ready-made detection package** for Copy Fail:

**https://github.com/insomnisec/public_cve_detections**

It contains:

- **Auditd rules** that capture the exploit's syscall chain at the kernel
  level
- **Wazuh correlation rules** that chain those auditd events into
  prioritized alerts
- **YARA rules** for scanning files and memory for the known exploit
- **A MISP event template** for threat-intelligence platforms
- Honest notes on what the rules can and cannot catch

This repository deliberately does **not** copy those rule files. Detection
content goes stale, the upstream authors maintain theirs, and you should
always deploy the current version from the source. This package is the
guide around it: what the vulnerability is, why your existing monitoring
has a blind spot, how the detection approach works, and how to sequence
mitigation, patching, and hunting.

## Mitigation and fix

If you cannot patch immediately, a one-line mitigation blocks the exploit
primitive entirely:

```bash
echo "install algif_aead /bin/false" | sudo tee /etc/modprobe.d/disable-algif-aead.conf
sudo rmmod algif_aead 2>/dev/null || true
```

This prevents the `algif_aead` module from loading on demand. Per the
original research, it has no impact on standard networking, TLS, or
filesystem encryption; it only affects IPsec configurations using Extended
Sequence Numbers, which are uncommon outside dedicated VPN gateway
hardware. The full fix is a kernel update to **6.18.22 or later**, followed
by a reboot.

Note the pattern, because it recurs: for this whole family of Linux kernel
flaws, the interim fix is a file in `/etc/modprobe.d/` containing
`install <module> /bin/false`. A plain `blacklist` line is **not**
equivalent — blacklisting does not stop a module being loaded on demand by
name; the `install … /bin/false` form does.

## Honest status — read this before you rely on anything here

- The detection rules referenced here are a **published upstream artifact**,
  maintained by InsomniSec at the repository linked above — the strongest
  status anything in this share series carries. Even so, deploy them in
  your own environment, confirm the audit events actually reach your Wazuh
  manager, and confirm a benign control event does not fire, before you
  call the coverage live.
- The guidance in this repository is a **summary and sequencing guide**
  built from the public sources below. It is not a substitute for reading
  the original research.
- Detection is inherently retrospective for the write itself: the rules
  catch the exploit's syscall behavior, not the modified page cache after
  the fact. If a system was exposed and unpatched for a long window, treat
  "no alerts" as "no evidence," not as "clean."

## Sources

- InsomniSec, **"Copy Fail (CVE-2026-31431): What It Is, Who It Affects,
  and What To Do Right Now"** (May 3, 2026) —
  https://insomnisec.com/posts/2026-05-03-cve-2026-31431-copy-fail/
- InsomniSec's published detection package —
  https://github.com/insomnisec/public_cve_detections
- Original research: Taeyang Lee and the Xint Code team at Theori —
  https://copy.fail

## License

See `LICENSE`. In short: free for personal, educational, and internal
defensive use; no redistribution or commercial use without permission.
