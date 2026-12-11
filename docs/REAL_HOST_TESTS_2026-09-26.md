# Real-host tests, 2026-09-26

The Docker suite has no systemd, no fanotify permission events and no second machine on the same Ethernet
segment. These tests were run where those exist. The scripts are in [`../test/realhost`](../test/realhost).

## Environment

- Victim: an Ubuntu 24.04 (aarch64) VM on a Mac, bridged to a real wired LAN. The real router is the gateway.
  The `.deb` was built from the source of the day and installed with `dpkg`. An attacker VM sat on the same segment.
- One physical x86_64 Ubuntu 24.04 machine with an older build.
- Not run on macOS: see "What was not done".

## Forged ARP against a Linux client (lockdown)

- A forged ARP reply claiming the gateway, sent from another device, was detected, and the Air-Gap started in about 1 second. The cause and the trusted MAC were recorded.
- With the gateway ARP lock on, the kernel keeps the pinned entry and nothing was cut.
- After the attack stopped, the isolation was released automatically once the gateway MAC was verified as the trusted one.
- When the cause cannot be verified, `roamswitch emergency-restore` without `--force` refuses and prints the state.
  With `--force`, firewall tables, records, ARP lock, DNS and connection tracking are restored.

## A harmless multi-address machine (found by these tests)

A machine answering for several IPs with one MAC (a PC that runs virtual machines, a NAS with alias addresses) is not an attack.
Before the fix, lockdown wrongly started a full Air-Gap on this setup. After the fix it only notifies and does not cut,
and a real forgery is still detected.

## The isolation record and a service restart

Because of `RuntimeDirectory=roamswitch`, the isolation record was deleted when the service stopped.
With `RuntimeDirectoryPreserve=yes`, the record was the same before and after a restart.

## Forged-source SYN scans (Linux client)

SYN scans from a forged source are detected but, by design, not blocked. A real scanner whose source can be verified is blocked.
In the default-deny profile, a source that cannot be verified is not blocked, which errs on the safe side.

## Ransomware behaviour on a real kernel (fanotify)

A simulation in which one process rewrote 40 files in a watched folder was run.

- Full encryption was detected and the process was frozen.
- The tests found a flaw in how the writer was identified, and it was fixed. False notices for short-lived legitimate tools
  (`cp`, `rsync`, `tar` and similar) were fixed at the same time.
- Detection may not work depending on how files are written. Keep backups separately.

## The GTK app, driven for real

The app was run on a dedicated virtual display in the VM. Two settings save/display defects and one defect that released
isolation without confirmation were found and fixed.

## Packages

| Target | Result |
|---|---|
| Fedora (aarch64), a built `.rpm`, `rpm -e` | the removal script ran `roamswitch uninstall --scripted`: firewall table and isolation record gone |
| Arch Linux ARM, a package with the shipped `.INSTALL`, `pacman -R` | same |
| Debian 12 and Ubuntu 22.04 (aarch64) | `apt install ./roamswitch.deb` resolves dependencies; no unresolved library; `purge` works |

## What was not done

- **macOS uninstaller, end to end.** Unregistering the helper's daemons and the system extension needs approvals in System Settings.
  In a macOS VM it could not proceed without a person answering the prompt.
- **x86_64 packages other than the machine above**; the tests here were aarch64.
- **Some forgeries on a live LAN.** They could disrupt the real switch, so they were not measured.
- **Third-party reproduction.**
