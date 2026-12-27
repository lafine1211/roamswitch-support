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

### 2.8.26

- Updated the bundled PathScope to 1.0.8, which fixes how names with special characters are handled (includes a security fix).
- Fixed a problem where the check could stop partway with some styles of configuration.
- The bundled PathScope now stops at a limit when there are very many paths, and marks the result as cut off.
- When the analysis cannot be completed, PathScope now exits with code 3 and gives no result, so it cannot be mistaken for "no paths".

### 2.8.25

- Fixed missed and wrong entries in the ssh login record (record only).
- Fixed a problem where appended logs and the confirmed-items record could become unreadable after a sudden power cut.

### 2.8.24

- Fixed false detections in the judgment of startup scripts and autostart entries.
- The "action" items of the daily report now say how to mark an item as confirmed and close it.

### 2.8.23

- Fixed `roamswitch frozen kill all` also ending the interactive shell that was frozen along with the process, which could drop an ssh connection. The shell is now resumed.
- ssh logins, and detections related to sources seen for the first time, are now recorded on the device. This is a record only; nothing is blocked or notified.
- Fixed notifications to an ntfy URL with templating enabled being rejected.
- "Stop" chosen in a question is recorded as an operation by a person.

### 1.10.0 - 2.8.22 (summarized)

Unless noted otherwise, these apply to both the Client and Server editions.

**2.x**

- **Ransomware protection**: Improved detection and Air-Gap. Client rules pause a process when its writer is judged to be of low trust. A stopped process can be resumed or ended in the app or with `roamswitch frozen`. Some judgments now only record instead of isolating.
- **Recovery**: Added a copy taken just before a rewrite (Vault, enabled with your consent), a check that files can be retrieved, and a free-space check before restoring. The Server now ships recovery snapshots too (not enabled automatically; enable with `sudo systemctl enable --now roamswitch-ransomware-rollback-watch`). New snapshots stop being created when free space is low.
- **Tampering and persistence watch**: Wider coverage, changed lines shown in notifications, and fewer false detections from package updates.
- **Web protection (Server)**: A source that sends a request used only in attacks is blocked automatically. Blocking is on by default. To turn it off, use `attack=warn` in `web_guard.conf`.
- **Notifications**: Added a dedicated ntfy channel, the `auto` body format and a digest for low severity. Notifications from Server, Sensor and PulseGuard on the same host are coordinated, and recent changes are attached as possible causes.
- **Network**: Standard protection does not answer ping from outside. Added an option to allow inbound traffic over Tailscale, a notification when Tailscale routes overlap your LAN, and a Server setting for allowed forwarding directions (`forward_allow`). Secure DNS falls back to the original DNS on networks where it cannot be reached.
- **Headless machines**: You can still get in over ssh on an unregistered network (`ssh_keep_reachable_when_headless`).
- **Permissions**: Detection and notification history can be read by root and by the administrator group (the first of `roamswitch`, `sudo`, `wheel` that exists). Other users see only their own entries.
- **New features**: A check before opening links, link and email address diagnosis, version checks of containers and images, periodic-communication detection, kernel module watch, `roamswitch incidents`, and a beginner setup for the Server with a dedicated investigation account.
- **Setting changes**: The per-hour count settings for automatic responses were removed. The `dry_run` setting also reads the older `shadow`. The open-file limit (`LimitNOFILE`) was raised.
- **Installation and supported OSes**: RHEL, AlmaLinux and Rocky Linux 9 or later are supported; 8 is not. The Client RPM does not target the RHEL 9 family (it targets Fedora and CentOS Stream). `tshark` is now a required dependency. If Debian or Ubuntu asks whether non-root users may capture packets, choose "No".

**1.10 - 1.17**

- **Protection levels and presets**: The strictest level is now named "Maximum Lockdown", and four setting presets were added. New installs default to "Balanced".
- **Air-Gap**: A high-confidence isolation is no longer lifted automatically when the causing process exits. `roamswitch airgap` without arguments only shows the status. On the Server, `emergency-restore` and `uninstall` may require typing a confirmation or `--force`.
- **SSH and Web**: Added SSH brute-force blocking, restriction of allowed sources, use alongside fail2ban or CrowdSec and `ssh -R` notifications, and improved the Web guard.
- **AI agents**: Added a destination check before execution (`agent-check`), audits of AI agent and MCP settings, more MCP tools and outbound communication limits.
- **Vulnerabilities and diagnosis**: Package CVE matching now covers Ubuntu, and more diagnosis items were added. Items that cannot be checked are not counted as passing. The exit codes of `scan-vulns` and `audit-secrets` changed.
- **Notifications and records**: Added a daily report (Server), maintenance windows, incident and operation records, and a timeline. Webhook and syslog targets at internal addresses are refused until added to the allow list.
- **Updates and installation**: Added rollback to the previous version when an update fails, and signing key rotation. Added a signed Arch Linux repository.
- **Fixes**: Fixed false detections and problems with display languages, startup and uninstall.

### 1.9.39 - 1.9.94 (summarized)

- Rebuilt Air-Gap and added a process execution record, event forwarding, a Server TUI and an investigation agent.
- Strengthened Docker and container protection, port-scan and vulnerability checks, and integration with RoamSwitch Sensor.
- Fixed security and network control defects, and made notifications available in 10 languages.

### 1.0.0 - 1.9.38 (initial release through the stable era, summarized)

- Ported the approach of the Mac edition to Linux, then added VPN with a kill switch, automatic port blocking, link protection and USB protection.
- Introduced the Server Edition (eBPF threat detection, FIM, server diagnosis).
- Added package CVE matching, log auditing, supply chain measures and more.

---
## RoamSwitch for Mac

## 2.4.17

Updating to this version replaces the helper. If an operation right after the update fails with "could not communicate with the helper application", quit RoamSwitch and open it again.

- **Recovery**: Added checks of recovery snapshots and "Run restore test".
- **Alerts**: Notifies you of missed events and of the Endpoint Security or link protection extension stopping.
- **Ransomware detection**: The writer is now handled in two stages: stopped, or paused while you are asked. Fewer false detections that cut communication during harmless work.
- **Network**: Added a setting that limits inbound traffic over Tailscale to chosen ports, and the inclusion of your own `/etc/pf.conf` rules.
- **Credential notifications**: Added an "Allow this program" button.
- **Fixes**: Fixed problems in link protection, port watching, pf and notification display.

## 2.4.16

Updating to this version replaces the helper and system extensions.

- Fixed a problem where appended logs and evidence records could become unreadable after a sudden power cut.

## 2.4.15

Updating to this version replaces the helper.

- Fixed ending and resuming after processes are stopped. An interactive shell is resumed rather than ended. The app can be quit while a question window is open.
- Fixed old Vault copies not being preserved after a ransomware detection.
- Fixed errors in ntfy notifications and startup script checks, and removed an empty "Settings…" item.

## 1.10.0 - 2.4.14 (summarized)

**2.x**

- **Ransomware detection**: The Endpoint Security extension identifies the writer by signature, and detection errors were reduced. Added decoys, Vault (Pro, off by default), excluded folders, pausing and questions. Some judgments only record instead of isolating.
- **System extension**: Added the Endpoint Security extension. Allow it in System Settings and grant Full Disk Access. An update may ask for approval again.
- **Status display**: Shows whether protections are actually working and notifies you when one stops.
- **New features**: A check before opening links, periodic-communication detection, container and Time Machine checks, and event forwarding.
- **Network**: Added an option to allow inbound traffic over Tailscale in standard protection, and signature verification of VPN tools. Fixed pf handling and being unable to get in over ssh after leaving Lockdown.
- **Uninstall**: The system extensions are removed too. You can choose to keep or delete your data.
- **Performance and notifications**: Lower resident CPU use; wrong notifications and texts fixed.
- **Permissions and MCP**: Some histories can no longer be read by other users. What MCP can read changed, and some information is unavailable while the app is not running.

**1.10 - 1.17**

- **Ransomware recovery**: Improved retrieval of files from APFS snapshots and added detection of partial encryption, among other things.
- **Isolation and helper**: The helper runs in a sandbox; fixed problems with lifting isolation and emergency recovery.
- **Notifications and records**: Added an activity log, maintenance windows, an operation record and updating of the important-file baseline.
- **Settings**: Added four protection presets, a protection status window, restriction of SSH sources and brute-force blocking.
- **AI agents**: Added audits of agent and MCP settings, and MCP tools.
- **Vulnerabilities and Web**: Added package CVE matching, Web shell detection rules and ClickFix warnings. When ClickFix Guard is on, it only warns and does not clear the clipboard. When it is off, a matching command is cleared automatically.
- **Bundled apps**: AccessScope, PathScope and PersonalSOC are now bundled.
- **Fixes**: Fixed problems with display languages, false detections and repeated notifications.

## 1.9.6 - 1.9.54 (summarized)

- Rebuilt isolation (Air-Gap) and added ransomware recovery, a process execution record (Pro) and port-scan blocking.
- Added integration with RoamSwitch Sensor, supply chain and secret checks, log auditing and important-file watching.
- Fixed items that reported success without succeeding, and problems with updates and languages.

## 1.0.0 - 1.9.5 (initial release through the stable era, summarized)

- Released automatic identification of trusted networks based on the gateway, automatic firewall and sharing service switching, unknown-port blocking and a read-only MCP server.
- Added VPN with a kill switch, USB approval, link protection, download detection, vulnerability diagnosis and more.

## RoamSwitch Sensor

A separate product you install on your own hardware (PC, Raspberry Pi, etc.,
x86_64 / arm64). It pairs with RoamSwitch endpoints using a pairing code for
active vulnerability audits and detects new devices and spoofing on the LAN.
It is under development. See
<https://lafine.net/roamswitch-sensor-manual.html>.

### 1.0.21

- A package update no longer enables or starts a service that the administrator stopped.

### 1.0.20

- Fixed notifications to an ntfy URL with templating enabled being rejected.
- Corrected the example shown for operations that need administrator rights.

### 1.0.19

- Notifications of an unreachable gateway or DNS and of abnormal termination now attach recent changes recorded by RoamSwitch Server or PulseGuard on the same host as possible causes.

### 0.2.1 - 1.0.18 (summarized)

- **When updating**: On new installs, the three kinds of LAN probing are off by default. Probing left on by an earlier default is turned off once by the update. If you installed an earlier version and already paired it, run `sudo roamswitch-sensor config set control.tls required` and restart.
- **Audits**: Added light audits of devices without RoamSwitch, checks for services answering without authentication, checks for known product vulnerabilities and, optionally, for differences from API specifications. All are limited to the range you have authorized.
- **LAN watch**: Added detection of rogue DHCP and IPv6 routers and unusual device behavior, and monitoring of the gateway, DNS and link state. Areas it could not see are also shown.
- **Notifications and operation**: Added Webhook, syslog, ntfy, Telegram, a central collector, Prometheus metrics, revocation and lockdown, and a tamper-evident operation log. Arguments and exit codes of commands such as `unpair` changed.
- **Safety**: The control API uses TLS, and authorization for pairing and local connections is stricter. Broken state files are no longer overwritten as if empty.
- **Display**: Available in 10 languages.

### 0.1.0 - 0.2.0 (summarized)

- Started distribution as deb and rpm packages.
- Moved pairing to a pairing code.
- Added IoT device classification, ARP reconnaissance detection and reference information.

## AccessScope

A security diagnosis tool for access logs. It is a separate app from RoamSwitch (Apache-2.0). The Server Edition deb and rpm bundle the command (`accessscope`), and the Linux Client and Mac editions bundle the command and the GUI app.

### 1.0.10

- Each detection in `--format brief-json` now includes the evidence of whether the attack had an effect (`effect`).

### 1.0.9

- Detections that could not be evaluated because of the log format are shown as `not_evaluable`, and output filtering (`--filter` and others) was added.
- Added detection types and decoy pages aimed at AI (experimental, off by default).

### 1.0.8

- Sources that appear to be AI crawlers or LLM tools are now shown.
- Fixed reading of nginx JSON logs and duplicated evidence in attack chains.

### 0.1.0 - 1.0.7 (summarized)

- **First release**: Finds attack attempts in Web and SSH logs and shows them with the log lines and confidence. Read-only; analysis uses neither an LLM nor the network.
- **Detection and input**: Added CVE rules, handling of evasive spellings, more log formats, and detection of behavior across logs and of differences from the usual.
- **Output**: Added CSV, SARIF, JSON, blocklist export, Markdown tables and 10 languages.
- **LLM**: Optionally passes only a summary and evidence lines. It can now run as root; the LLM may then run with root privileges.
- **Affects scripts**: A failed `--llm` run exits with code 5. `--fail-on-partial` (exit code 4) was added.

## PathScope

A separate app that analyzes privilege escalation paths, read-only.

### 1.0.8

- Fixed how names with special characters are handled (includes a security fix).
- Fixed a problem where the check could stop partway with some styles of configuration.
- When the analysis cannot be completed, PathScope now exits with code 3 and gives no result, so it cannot be mistaken for "no paths".
- On Linux: RoamSwitch for Linux already includes PathScope. Do not install the standalone PathScope on a PC that uses RoamSwitch (you would be asked to remove RoamSwitch).

### 1.0.7

- The path search now has limits, and the output says when it was cut off. Change them with `--max-paths` and others.
- When TCC.db cannot be read, writable apps are listed as unconfirmed candidates (macOS).

### 1.0.6

- Fixed `--version` of `pathscope-diff` and `pathscope-fleet`.

### 1.0.5

- Fixed the error output on a closed pipe, plural forms and handling of broken saved files. Newly created exports are readable only by the owner.

### 0.1.0 - 1.0.4 (summarized)

- **First release**: Bundled with the Mac edition; shows paths and where to fix first.
- **Wider coverage**: Added 10 languages, bundling with Linux, matching against known vulnerabilities, LLM assistance for configuration files (optional, off by default) and scheduled checks.
- **Safety**: Private keys and API keys are never sent to an LLM, whatever the setting.
- **Affects scripts**: The default command output is Markdown; use `--plain` for the earlier text form. Create the baseline file with the same privileges and start point as the scheduled run.

## PersonalSOC

A separate app that collects device logs and defense status, read-only, and turns them into a report.

### 1.0.10

- Notifications on Linux now carry the name and icon, and pressing one opens PersonalSOC. When there are "high" detections, their titles are listed in the body.

### 1.0.9

- Notifications appear under PersonalSOC's name, and the notified detections can be reviewed in a dialog and in the app. Fixed empty tabs appearing.

### 1.0.8

- The investigation agent's hypotheses are kept in a ledger; added output filtering and follow-up questions (off by default).

### 0.1.0 - 1.0.7 (summarized)

- **First release**: Collects logs and defense status into a report. LLM integration is optional and off by default.
- **Sources**: Takes in results from RoamSwitch, AccessScope, PathScope and Sensor, Web logs and dependency vulnerabilities.
- **Usage change**: The "consent" step for reading logs was removed. There is no `personalsoc consent` command. Run with `sudo` for logs only root can read.
- **Scheduled runs**: Failures and unreadable logs are notified, and `schedule status` was added.
- **LLM**: More LLM tools are started with their own tools disabled, secrets are masked, and values not found in the material are shown.
- **Fixes**: Fixed problems with notifications, screens and the 10 languages.
