# Start Here — Copy Fail in Plain Language

You do not need to be a kernel specialist to handle this one. There are
four steps, in this order: **check, block, patch, hunt.**

## First: what happened, in one paragraph

A flaw that has been sitting in the Linux kernel since 2017 lets anyone who
is already logged into a Linux machine — even with the lowest-level
account — become the administrator (root) in under a second, using a script
smaller than this paragraph. It does not break in from the internet by
itself; it turns a small foothold (a hacked web form, a phished password, a
neighbor's compromised app on a shared server) into total control. And it
does its work in the machine's memory, so the tools that watch for changed
files see nothing.

## Step 1 — Check whether you are affected

On each Linux server, run:

```bash
uname -r
```

If the version is between **4.14 and 6.18.21** — which covers essentially
every major Linux distribution released from 2017 until the fix — the
machine is affected. Fixed versions are **6.18.22 and later**. (Distribution
kernels sometimes backport fixes without changing the headline version
number; if your vendor says their update fixes CVE-2026-31431, believe the
vendor, not just the number.)

## Step 2 — Block it today, in one line

If you cannot patch right away, this stops the attack completely:

```bash
echo "install algif_aead /bin/false" | sudo tee /etc/modprobe.d/disable-algif-aead.conf
sudo rmmod algif_aead 2>/dev/null || true
```

It tells the kernel "never load this one component." For almost every
server this changes nothing about normal operations. The one exception is
an uncommon IPsec VPN configuration; if a machine is a dedicated VPN
gateway, check with whoever runs it first — and patch that machine first
instead.

## Step 3 — Patch

Update the kernel to 6.18.22 or later (or your distribution's update that
fixes CVE-2026-31431) and **reboot** — a kernel update does nothing until
the machine restarts into it. Remove the block file from Step 2 once the
patched kernel is confirmed running.

## Step 4 — Hunt backwards

Patching answers "can it happen again." It does not answer "did it already
happen." Because this flaw leaves files on disk untouched, your file
integrity monitoring cannot answer that question — you need the syscall
record. A free, ready-made detection package (auditd rules plus Wazuh
correlation rules) is published here:

**https://github.com/insomnisec/public_cve_detections**

Deploy the auditd rules, make sure the audit logs reach your Wazuh
manager, and review them for the exploit's syscall pattern over the window
the machine was unpatched. `docs/detection.md` explains how the detection
works and why it is built the way it is.

**If you find evidence it ran:** treat the machine as fully compromised —
root was available. Rebuild it rather than cleaning it, and rotate every
credential that machine could reach.

## Where to go next

`docs/detection.md` has the technical version: the auditd approach, the
module-block pattern and why a plain blacklist line is not the same thing,
and the limits of what detection can promise here. Read the status notes in
`README.md` before treating any of it as coverage.
