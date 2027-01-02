# Changelog

**English** | [日本語](CHANGELOG.ja.md)

All notable user‑facing changes to RoamSwitch. The Mac
edition and the Linux edition (a separate series) are versioned
independently. Older releases are summarized in ranges.

Products: [RoamSwitch for Linux](#roamswitch-for-linux) | [RoamSwitch for Mac](#roamswitch-for-mac) | [RoamSwitch Sensor](#roamswitch-sensor) | [AccessScope](#accessscope) | [PathScope](#pathscope) | [PersonalSOC](#personalsoc)

---

## RoamSwitch for Linux

The Linux edition (systemd + nftables), distributed via apt / dnf / zypper
(GPG‑signed). See <https://lafine.net/linux>.

### 2.8.31

**External disk scans**

- You can now choose on the screen whether disks are scanned automatically when you plug them in.
- When a disk scan is postponed, the disk's card now shows when RoamSwitch will check again.
- On disks with repeated read errors, the scan now ends early and waits before the next automatic scan.
- When some files or folders cannot be read, the scan now continues elsewhere and tells you what could not be read.
- If you unplug a disk during a scan you requested, the scan now continues from where it left off the next time you connect the disk.
- Harmless test files are now recorded in the history without a notification.

**Ransomware protection**

- Client: detection that finds encryption from the affected files, rather than from the program that wrote them, is now on by default. When it finds encryption, it notifies you and cuts off the network.
- To switch this detection off, write `"ransomware_set_evidence_mode": "off"` in the settings file `~/.config/roamswitch/config.json`. The values `dry_run` and `shadow`, written by earlier versions, now count as on. Only the settings of an administrator or of a user logged in at the computer can switch it off (where an administrator has settings, only the administrator's). If those settings already say `off`, it stays off after the update.
- Home folders outside /home are now watched as user home folders as well.
- Improved how files are checked when many of them are changed in a short time.
- Fixed an issue where harmless files could be mistaken for encrypted files.
- Notifications about file changes now name the program that made the changes, and changes from the same write are grouped into one notification.
- Questions about a process started from an SSH login now say when and where the login came from.
- Fixed an issue where a question waiting for your answer could disappear when there were many questions.
- When recovery copies cannot be made, the reason now says which disk is short of free space.

**Malware quarantine**

- If a file changes between detection and quarantine, it is now checked again before it is quarantined.
- If a file changes while RoamSwitch is waiting for your answer and no threat is found any more, the file is left in place and you are told that it has changed.
- Improved how files that ClamAV could not check are handled.
- Fixed the confirmation windows for quarantine and USB devices sometimes not appearing again.

**Server**

- Malware found by the file scan is now quarantined in places where this was not possible before. When a file cannot be quarantined, you are told why and what to do next.
- Fixed an issue where the DNS sinkhole could record that the original settings had been restored before this was finished.

**Display and notifications**

- Fixed an issue where switches on the settings screen could differ from the actual settings.
- Fixed an issue where the note that a restart is needed could disappear soon after applying a preset.
- Fixed an issue where the DNS protection status and the "manual" label of the protection level could differ from the actual state.
- The daily report no longer suggests commands that change the owner or permissions of standard system folders and shared folders.

**Other**

- The glibc version required by the packages now matches what the programs actually need.
- Updated the bundled PathScope to 1.0.10.

### 1.10.0 - 2.8.30 (summary)

Unless noted otherwise, these apply to both Client and Server.

**Notes for upgrading**

- Detection records and the like can be read only by administrators. On a computer shared by several people, settings are taken from an administrator, then root, then others.
- Commands exit with code 1 on failure and 3 when the result cannot be confirmed.
- (Client) With USB protection on, USB disks you have not allowed are stopped from right after startup.
- (Client) In 2.8.10 to 2.8.26 the old version could keep running after an update. If `sudo ls -l /proc/$(systemctl show -p MainPID --value roamswitch)/exe` ends with `(deleted)`, run `sudo systemctl restart roamswitch`.
- RHEL, AlmaLinux and Rocky Linux are supported from version 9.

**Changes**

- **Ransomware protection and recovery**: improved detection and Air-Gap, pausing a process and asking you, recovery copies and snapshots, and watching of other disks and encrypted home folders.
- **Malware and USB**: scanning of external disks, listing and allowing USB devices, and a notice when virus definitions are out of date.
- **Monitoring and notifications**: wider tamper and persistence monitoring with fewer false alerts from package updates. Notifications are shorter and put the target and what to do first.
- **Network and VPN**: fixes for WireGuard and Tailscale connections, the kill switch, lifting isolation and emergency recovery.
- **Server**: automatic blocking of web attack sources, SSH protection, watching of credential files and a daily report.
- **AI agents and diagnostics**: auditing of agent and MCP settings, and package CVE matching.

### 1.0.0 - 1.9.94 (initial releases, summary)

- Brought the ideas of the Mac version to Linux: VPN and kill switch, automatic port blocking, link protection and USB protection.
- Introduced Server Edition (eBPF threat detection, FIM, diagnostics) and its TUI.
- Added package CVE matching, log auditing, supply chain checks and container protection, with notifications in 10 languages.

---
## RoamSwitch for Mac

## 2.4.24

**Ransomware protection**

- Fixed writes made while the app was not running sometimes being judged as a new attack after it started.
- Files whose permissions, tags or similar were changed, and whose content is known to be unchanged, are no longer counted as rewritten.
- Improved the checks made when many files are rewritten in a short time.
- Fixed folders sometimes being counted as files that could not be read.

**Malware scanning**

- Automatic ClamAV checks now run one after another instead of many at once, which lowers the load when many files arrive together.
- Fixed the check of files with certain names.
- Fixed the check started by the emergency window sometimes being started twice.
- Improved how permissions are handled for files restored from quarantine.

**Notifications**

- Repeats of the same thing are kept in the notification history only, and a different change is reported separately.
- Saving the SSH authorized keys file now gives one notification per save.
- Fixed restored log and history files sometimes being reported as deleted.
- Scan notifications no longer show a warning mark or unnecessary advice when no threat was found.

**DNS protection**

- Fixed DNS protection sometimes turning off after network isolation was lifted.

## 1.10.0 - 2.4.23 (summary)

**Good to know**

- 2.4.18 was withdrawn because of a defect. If RoamSwitch no longer opens after installing it, download <https://lafine.net/downloads/RoamSwitch.dmg> and overwrite RoamSwitch in the Applications folder.
- RoamSwitch uses an Endpoint Security extension. Allow the extension and Full Disk Access in System Settings.

**Changes**

- **Ransomware protection and recovery**: detection that identifies the writing program by its signature, pausing and asking you, decoy files, Vault (Pro, off by default) and restoring from APFS snapshots, with fewer false alerts.
- **External disks and USB**: approval and scanning (Pro) extended to external HDDs and SSDs, with better scan load, ejecting and approval handling.
- **Monitoring and notifications**: you are told about logs and history files, credential files and protection that has stopped. Notifications are shorter and say what to do next.
- **Network and VPN**: choice of ports reachable over Tailscale, and fixes for WireGuard, Exit Node, isolation and emergency recovery.
- **AI agents and diagnostics**: auditing of agent and MCP settings, package CVE matching, web shell detection and ClickFix warnings.
- **Bundled**: AccessScope, PathScope and PersonalSOC.

## 1.0.0 - 1.9.54 (initial releases, summary)

- Added trusted network recognition based on the gateway, automatic firewall and sharing switching, blocking of unknown ports, VPN and kill switch, USB approval and link protection.
- Added isolation (Air-Gap), ransomware recovery, process execution records (Pro), supply chain and secret checks, and pairing with RoamSwitch Sensor.

---
## RoamSwitch Sensor

A separate product you install on your own hardware (PC, Raspberry Pi, etc.,
x86_64 / arm64). It pairs with RoamSwitch endpoints using a pairing code for
active vulnerability audits and detects new devices and spoofing on the LAN.
It is under development. See
<https://lafine.net/roamswitch-sensor-manual.html>.

### 1.0.21

- A package update no longer enables or starts a service that the administrator stopped.

### 0.1.0 - 1.0.20 (summary)

- **Notes for upgrading**: LAN probing is off by default on new installations. If you paired with an earlier version, run `sudo roamswitch-sensor config set control.tls required` and restart.
- Added vulnerability audits, LAN monitoring such as rogue DHCP and IPv6 routers, and notification integrations, and hardened pairing and the control API. Available in 10 languages.

## AccessScope

A security diagnosis tool for access logs. It is a separate app from RoamSwitch (Apache-2.0). The Server Edition deb and rpm bundle the command (`accessscope`), and the Linux Client and Mac editions bundle the command and the GUI app.

### 1.0.11

- The report and the screen now start with the conclusion: the numbers of the detections to check, that there is no sign an attack succeeded, and whether some part could not be checked.
- Fixed a crash that could occur when the period was given as a very large number or with a unit in full-width characters. It is now reported as a mistake in the option.

### 0.1.0 - 1.0.10 (summary)

- Finds attack attempts in web and SSH logs and shows the supporting log lines with a confidence level. Read-only.
- Added CVE rules, log formats, output formats and 10 languages over time. LLM use is optional.
- **Affects scripts**: a `--llm` failure exits with code 5, and `--fail-on-partial` with code 4.

## PathScope

A separate app that analyzes privilege escalation paths, read-only.

### 1.0.10

- Instructions for setting up scheduled runs now match the operating system you are using.
- Fixed an issue where the setup button and its explanation could contradict each other when scheduled runs could not be set up.
- Fixed an issue where text in the previous language remained after switching languages while a comparison with the previous result or a what-if result was shown.
- Fixed an issue where long paths ran off the edge of the screen.

### 0.1.0 - 1.0.9 (summary)

- Read-only analysis of privilege escalation paths, in 10 languages, bundled with RoamSwitch for Mac and Linux.
- **1.0.8 includes a security fix.**
- If you changed temporary folders as a Linux version before 1.0.9 advised, restore them with `sudo chmod 1777 /tmp /var/tmp`. If you changed the owner of a home folder, use `sudo chown user: /home/user`.
- Do not install standalone PathScope on a computer that uses RoamSwitch for Linux.
- **Affects scripts**: the default output is Markdown (`--plain` for the earlier text). Exit code 3 means the analysis could not be done.

## PersonalSOC

A separate app that collects device logs and defense status, read-only, and turns them into a report.

### 1.0.12

- The report, the screen and the terminal output are shorter. Only what to do today and what to check when you have time come first. The evidence, counts and charts are under "Details".
- Fixed the overall risk being high even without a single finding of high severity. Because the calculation changed, the first check after the update says that the value cannot be compared with the previous one.

### 0.1.0 - 1.0.11 (summary)

- Collects logs and the state of your defences, read-only, into a report. LLM use is optional and off by default.
- Added scheduled runs, notifications and investigation aids.
- The `personalsoc consent` command was removed. Run with `sudo` for logs that only root can read.
