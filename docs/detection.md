# Detection Approach and Mitigation Pattern — Technical Detail

Copy Fail (CVE-2026-31431) in technical outline, why the detection has to
live at the syscall layer, and the mitigation pattern it shares with the
wider Linux page-cache flaw family. Rule files themselves are **not**
reproduced here — deploy the maintained upstream package (below).

## The mechanism, briefly

The flaw is in the kernel's AF_ALG socket interface for AEAD ciphers
(`algif_aead`). A missing copy-on-write protection in the in-place decrypt
path lets an unprivileged process splice file pages into the operation so
that the "decrypted" output is written back into the **page cache** copy of
a file — including files the process has no write permission for, such as a
setuid binary. The on-disk file is never modified. The next execution of
that file runs the attacker's in-memory version with the file's privileges
(root, for a setuid binary).

Properties that drive the defensive strategy:

- **No race.** The exploit is deterministic and effectively instant, so
  "they probably didn't win the timing window" reasoning does not apply.
- **Disk state is clean.** Hashes, FIM, and package verification all pass.
- **Container-crossing.** The page cache is host-wide, so a process inside
  a container can affect the host's cached files.

## Why detection is auditd-shaped

Because the write leaves no file artifact, the only observable evidence is
the **behavior**: an unprivileged process driving the AF_ALG interface
through the specific syscall sequence the exploit needs. That is exactly
what the Linux Audit framework (auditd) records.

The upstream package — InsomniSec's
**https://github.com/insomnisec/public_cve_detections** — provides:

| Component | Role |
|---|---|
| Auditd rules | Capture the exploit's syscall chain at the kernel level, keyed so the events are findable |
| Wazuh correlation rules | Chain the individual auditd events into a prioritized alert, so one suspicious syscall does not page anyone but the full sequence does |
| YARA rules | Scan files and process memory for the known exploit script itself |
| MISP event template | Share indicators through a threat-intelligence platform, if you run one |

Deployment notes that apply to any auditd-based detection:

1. **Confirm the events arrive.** Auditd rules on the endpoint are only
   coverage if the audit log is actually forwarded to and decoded by your
   Wazuh manager. Generate a benign event that matches one audit key and
   watch it land before you trust the chain.
2. **Correlation is the point.** Individual AF_ALG operations have
   legitimate uses. The Wazuh layer exists to fire on the *sequence*, not
   on any single call — do not "simplify" the deployment by alerting on the
   raw auditd events alone.
3. **Know the limit.** The upstream authors state it themselves: the
   page-cache write is undetectable after the fact. This detection catches
   the attempt's behavior, ideally as it happens. A silent result over a
   long unpatched window is absence of evidence, not proof of absence.

## The mitigation pattern (learn it once, reuse it)

The interim mitigation is a one-line file:

```bash
echo "install algif_aead /bin/false" | sudo tee /etc/modprobe.d/disable-algif-aead.conf
sudo rmmod algif_aead 2>/dev/null || true
```

Two details matter:

- **`install <module> /bin/false` is not the same as `blacklist <module>`.**
  A blacklist entry only prevents automatic loading by alias; a process (or
  the kernel, on demand) can still load the module by name. The `install`
  directive replaces the load command itself with `/bin/false`, so every
  load attempt fails. For vulnerabilities whose primitive lives in a
  loadable module, this is the form that actually closes the hole.
- **Unload what's already loaded.** The config file governs future loads;
  `rmmod` removes the currently loaded copy. If `rmmod` reports the module
  in use, schedule the reboot instead of forcing it.

This same pattern is the published interim mitigation for several other
page-cache/kernel flaws in the same family (the Dirty Frag / DirtyClone /
Dirty Wrap line of issues), with different module names (`esp4`, `esp6`,
`rxrpc`, `tls`). When a kernel LPE advisory says "block the module," reach
for this shape first and verify which form the advisory actually specifies.

After patching to kernel 6.18.22+ and rebooting, remove the block file so
the system returns to a stock configuration.

## Verification checklist

- [ ] `uname -r` recorded for every Linux server (or vendor advisory
      confirming the backported fix)
- [ ] Mitigation file in place on every unpatched host; module not loaded
      (`lsmod | grep algif`)
- [ ] Kernel updated and host **rebooted** into the fixed kernel
- [ ] Block file removed after the patched kernel is confirmed
- [ ] Upstream auditd rules deployed; a test audit event confirmed visible
      in Wazuh
- [ ] Audit records reviewed for the exposure window before patching
- [ ] Any host with matching activity treated as root-compromised:
      rebuild, don't clean; rotate reachable credentials

## Sources

- InsomniSec, "Copy Fail (CVE-2026-31431): What It Is, Who It Affects, and
  What To Do Right Now" (May 3, 2026) —
  https://insomnisec.com/posts/2026-05-03-cve-2026-31431-copy-fail/
- InsomniSec detection package —
  https://github.com/insomnisec/public_cve_detections
- Original research (Theori, Xint Code) — https://copy.fail
