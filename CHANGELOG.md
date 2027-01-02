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

### 2.8.30

**External disk scans**

- When you connect an external HDD or SSD for the first time, RoamSwitch now asks whether to scan it. The scan pauses as needed, depending on other work and the state of the disk. If it stops partway, it continues from where it left off at the next opportunity.
- When malware is found, you are now notified without waiting for the scan to finish.
- When a disk is connected but not being scanned, its card on the screen now shows the reason.
- When a scan finds malware and some files were left unchecked, the notification now gives the reason and what to do next.

**Ransomware protection**

- Separate disks mounted inside your home folder are now watched for file changes as well. When recovery copies are on, files on those disks are also copied. On Server, separate disks mounted inside the watched folders are watched too.
- Places not covered by monitoring or recovery are now shown on the screen and in the status output.
- Scheduled copies and copies made just before a write are now counted and kept separately.
- Notifications about file changes that happen one after another are now grouped together.
- Files being encrypted one after another sometimes went undetected. Detection has been improved.
- Fixed an issue where files belonging to version control software could be mistaken for encrypted files.
- Fixed an issue where recovering a location not included in a snapshot could create an empty folder and report success.
- Removed the processing of records that were not used for detection.

**Malware checks**

- Fixed an issue where some malware could be mistaken for a harmless test file.
- Fixed an issue where checking a downloaded file could affect the results for other files.
- Fixed an issue where ClamAV could keep running after being turned off.

**Display and notifications**

- While the device is isolated, the screen now shows the conditions for ending the isolation.
- Invisible characters in names are now displayed in a visible form.
- Fixed an issue where a question about file changes could say that a process was still running after it had ended.
- The counts in the subject and the opening line of the daily report now match.

**Other**

- On Server, the DNS sinkhole now pauses its connection checks during isolation and checks again right after the isolation ends.
- Improved the guidance shown when updating or removing the packages.
- Updated the bundled PathScope to 1.0.9.

### 2.8.29

Unless noted otherwise, these apply to both Client and Server.

**Behaviour changes in this version**

- (Client) With USB protection on, USB disks you have not allowed are stopped from right after startup. USB disks that also have volume buttons and the like now ask for permission as disks. Allowing one makes the whole device usable.
- (Client) The "standard" USB protection makes keyboards and mice usable first. Where this is not supported, it works as before.
- (Client) If you choose "Deny" for a stopped USB storage device, it stays stopped until you unplug it. When you plug it in again, you are asked again.
- (Client) When you stop or remove protection, USB devices that RoamSwitch stopped become usable again.
- (Client) The first-time setup adds only the keyboards you are using to the allow list.
- (Client) Newly created settings files can be read only by their owner.

**Added**

- (Client) `roamswitch usb list` shows the stopped USB devices and why, and `roamswitch usb allow` allows them.
- (Client) Files of users whose home directory is on a different disk from `/home` are now watched too.
- You are told when virus definition updates keep failing and the definitions have become old.

**Scanning USB disks and backup disks (Client)**

- The disk is no longer kept busy during a scan; it is read a little at a time.
- Reading starts after writes to the disk have finished. `roamswitch status` and other views show what the scan is waiting for.
- A disk that was removed during a scan, or could not be scanned completely, is not counted as fully scanned, and you are told what to do next.
- Scanning also works where the ClamAV service does not respond. On PCs with little memory, scans do not run side by side.
- btrfs disks are now scanned.

**Encrypted home directories and separate disks**

- Fixed: the file watch could get in the way of closing an encrypted home directory or removing a disk. The watch resumes by itself when you open or reconnect it.
- Fixed: closing an encrypted home directory or removing a disk could report that files or decoys had been deleted. While something is not being watched, the status says so.
- Decoy credential files that could not be placed at startup are now placed automatically once that becomes possible.

**Other fixes**

- (Client) Fixed: USB notices and lists could say a disk had been stopped when it had not. Devices are shown by product name, with their numbers.
- (Client) Fixed: settings saved with `sudo` could be reported as "Applied" or "On" although they were not being used.
- (Client) Fewer false reports that correct files placed during a package update do not match the package records.
- (Client) When rechecking for file changes, other disks and subvolumes inside home directories are checked too. If some places could not be checked, they are listed instead of saying no matching files were found.
- Before restoring a whole folder from a snapshot, if another disk or the like is inside it, nothing is changed and you are shown how to detach it.
- Fixed how the strength of the response is decided when reading of credentials is detected.
- (Client) Improved: the check made when a file is opened could keep the operation waiting for a long time.

### 2.8.28

- Fixed a problem where data written to a USB stick could be lost if the stick was unplugged right after ejecting it.
- Remove USB sticks before updating. If you update with one still plugged in, eject it after the update has finished.

### 2.8.27

Unless noted otherwise, these apply to both the Client and Server editions.

**Behavior that changes in this release**

- Only administrators can read the detection records, the locations of the decoy files, the unreviewed detections and the state of the SSH protection. For other users, the app, the commands and MCP say that permission is missing and how to check.
- (Client) When several people share one computer, settings are used in this order: an administrator's, root's, then other users'. After the update the settings in use may switch to another person's; you are told once when that happens.
- (Client) Settings that weaken real-time scanning, and vulnerabilities marked as handled, are used only when an administrator or root set them.
- (Client) Only the person who imported a WireGuard configuration and administrators can replace or remove it. Anyone can still use "Disconnect" and emergency recovery.
- (Client) When the Tailscale exit node in use goes down, the VPN and the kill switch stay on, traffic stays blocked, and you are told once. The kill switch also stays on when traffic stops going through the exit node.
- Emergency recovery no longer resumes a stopped process when the reason it was stopped cannot be confirmed. At the end it shows the process ID and says that the reason cannot be confirmed. Resume it with `--resume-frozen` or from the list of frozen processes.
- (Client) With Link Protection set to "Ask first", when too many connections are already waiting for your answer, new connections to sites that need confirmation (such as ones judged to be phishing) are blocked without waiting.
- When an unknown port is blocked automatically, other ports the same program opens are blocked too until it is allowed. On the Client, "Allow" applies to the program, not to one port number, and lifts all blocks made for it. On the Server, `allowed_ports` still works per port number.
- MCP and `--json` answers return `null` for lists and counts that could not be read, and include a field that says whether they could be read.
- The secret scan ends with exit code 2 when the single file you named could not be read.
- Commands now end with exit code 1 when an operation failed and 3 when its result could not be confirmed. Incorrect use also ends with a code other than 0. Some of them used to end with 0 even after a failure. Check any scripts that use them.
- (Client) After an isolation caused by a detection is lifted, the stricter of the automatic protection level for that network and the level you had chosen by hand is applied. When your choice is dropped, you are told, along with where to choose it again.
- When file changes need to be checked again, this is first recorded in the notification history and the status, and the re-check runs automatically. You are notified when this goes on for a long time, or when the re-check finds a problem. The notification for a long-lasting state names the program using the most CPU when it can be told.

**Added**

- `sudo roamswitch incidents review` groups unreviewed detections by kind, target and date and lets you choose which ones to close. Before that, unimportant ones and isolations that have been lifted are closed automatically. The Server does the same when it sends the daily report.
- You can create a narrow exception from the ID of a notification or alert: `sudo roamswitch exception from-notice <ID>` or "Make an exception…" in the notification history on the Client, and `sudo roamswitch server exception from-alert <ID>` on the Server.
- (Server) Added a watch for reads of credential files such as SSH keys. Exceptions go in `credential_access_watch_allow` in `server.conf`.
- (Client) Added an "Allow this program" button to credential file notifications. You can list and remove what you allowed in the settings window or with `sudo roamswitch credential-watch`.
- When a decoy file is deleted, you are told and the file is put back in the same place.
- Changes to the SSH keys of system accounts that can log in are now watched too.
- Rewrites that encrypt only the end of a file are now detected, and so is slow encryption on the Server.
- (Client) The check before a program runs stays in force even if the daemon crashes. If it cannot stay in force, you are told. Files that changed while it was stopped are reviewed after it starts.
- (Client) In standard protection you can choose which ports accept incoming connections over Tailscale (`sudo roamswitch tailscale-inbound`).
- (Client) An exit node that RoamSwitch removed because it was offline is connected again automatically when it is back online. You are told when IPv6 traffic may leave outside the exit node.
- (Client) When another user stops the VPN, the person who was using it is told. When a WireGuard configuration is replaced or removed, the person who imported it is told.
- (Client) Before connecting with a WireGuard configuration imported by another user who is not an administrator, a window asks you to confirm the server. Removing a configuration and changing the VPN type also ask first.
- You are told when an automatic recovery snapshot could not be taken.
- (Server) You are told when Falco or Tetragon stops, even if the other one is still running.
- `sudo roamswitch doctor` and other views show the last failure of the script that runs after a detection.
- When the record used to check evidence for tampering breaks partway, the broken record is kept, a new one is started, and you are told.
- (Client) Files that arrive inside a folder in your downloads folder are now checked too. What could not be checked completely is shown on the status screen.
- (Client) You are told when the pinned router stops responding.

**Notifications**

- Fixed files and accounts changed by a package update (apt, dpkg, dnf, zypper, pacman) sometimes being reported as tampering. Changes that cannot be confirmed as coming from the update are still reported.
- Fixed notifications sometimes being delayed or not sent because RoamSwitch misjudged whether a package update was running.
- Fixed traffic sometimes being cut just because ordinary work such as `userdel -r` deleted decoy files, or because decoy files were moved. Traffic is still cut when their content has changed or when the change cannot be confirmed as ordinary work.
- Fewer false detections that treated backups, encryption tools or updates inside containers as attacks.
- Fixed the second and later notifications sometimes not appearing when detections about different files, programs or containers followed each other. Those that follow within a short time are grouped into one.
- Fixed the notification sometimes not being sent when an isolation started again after one was lifted.
- An unchanged ongoing state is no longer notified again at every update or restart.
- If the daemon stops right after a detection, the notification is sent at the next start.
- Fixed notifications sometimes arriving late when the notification history had grown long.
- Fewer cases where a notification named a program other than the one that made the change.
- File integrity notifications show the time in both the device's time zone and UTC (Japan time and UTC when the language is Japanese).
- (Server) The daily report lists unhandled items that continue from earlier days separately.
- Notifications are shorter, with the target and what to do first. The full text stays in the notification history.
- Notifications that ask you to do something say where in the app to do it or which command to run.
- The text of PulseGuard notifications now matches what actually happens. RoamSwitch does not stop any work.
- Added the missing `sudo` to commands that need administrator rights in notifications, the app, help and MCP.
- (Server) The daily report, its notification and the MCP summary no longer show commands that change the owner or permissions of places in home folders or in the OS.

**Display and guidance**

- Failure messages now say what to do next. The app and notification texts are available in 10 languages.
- Fixed "none", "0", "on" or "off" being shown when a record or state could not be read. It now says that it could not be read and how to check.
- (Client) Fixed the app saying that protection was running while the service was stopped, and not showing a protection level that had been lowered temporarily.
- (Client) `roamswitch status` and the VPN page show why the VPN is not connecting automatically and what to do next.
- (Client) Fixed text that could not be read with light themes.
- (Server) When no folder is set for the File Scan Guard, it now says that nothing is scanned and how to set one.
- (Client) Fixed the app sometimes closing when it showed the result of an operation, and the isolation window sometimes staying open.
- (Client) Fixed operations that were only taking a while sometimes being shown as failed, or as the daemon being stopped. The app shows "Working…" until they finish.
- (Client) Fixed being asked whether to keep a port blocked or allow it when the port had not been blocked.
- Fixed programs that open a UDP port only to send data sometimes being reported as unknown listeners. The text of the notification was also revised.
- Fixed the WireGuard connection made by RoamSwitch sometimes being reported as a listener whose owner is unknown. Other WireGuard connections are now reported by interface name.
- (Client) When you choose "Deny" for a USB keyboard or disk, RoamSwitch now checks that it was really stopped, and tells you to unplug it if it was not.
- (Client) Revised the description of the USB storage hold to match what it actually does. In Maximum lockdown, or when "New USB devices are not allowed by default" is on, a drive is stopped as soon as it is plugged in. Otherwise, a drive that has been mounted automatically may not be stopped.
- Fixed some diagnostic rows giving the heading again as the reason. The reason and what you can do are now written separately.
- (Client) Fixed the app sometimes freezing or using CPU continuously while it checked the state of the radios.
- (Client) Fixed the app sometimes freezing until a service restart finished, and the "Harden" button in the diagnosis sometimes staying disabled after you cancelled it.
- (Client) Fixed the network sometimes being blocked again when router spoofing ended and the real router came back.
- (Client) Fixed the network sometimes being blocked again right after you lifted a block caused by suspected router spoofing.
- Fixed files that were already quarantined, or no longer in place, being reported as failures to quarantine.
- The list of npm install scripts separates the ones that really run from the ones that usually do not.
- Protections now have the same names in the app, notifications, commands and help. Also fixed guidance naming a button or tab differently from what the screen shows.
- When the work of a protection stops, you are now told on the status screen and by a notification. Until now it could still be shown as on.
- Fixed files that were too large or could not be read, and scans that ended partway, sometimes being counted as checked or as having no problem. The number of files ClamAV could not finish checking is shown in status and other views.
- Fixed the link check sometimes giving no result for a domain in Japanese or another script entered without `https://`. Links written with an uppercase `HTTPS://` are now read correctly as well.
- The "Gateway ARP lock" diagnostic now passes only while the lock is actually in effect.
- Dependency lists that cannot be parsed (lock files, `pom.xml` and others) are shown as not read. Also fixed entries being missed in `requirements.txt` with extras or a BOM, and in `pom.xml` with a prefix.
- Revised the guidance shown after restoring a folder from a btrfs snapshot. The folder that keeps your previous data also holds other snapshots and the contents of subvolumes that were inside the original folder, so do not delete it as a whole without checking.
- (Client) A WireGuard configuration with items that cannot be used now shows those items and how to fix them.
- (Client) Fixed a manual Air-Gap being shown as if an attack had been detected.
- (Client) Fixed a possibly fake router sometimes being remembered as a trusted router or as the one to pin.

**Isolation, recovery and VPN**

- When blocking the network fails, it keeps trying until it succeeds and shows how to stop traffic yourself right away. Fixed the app saying that traffic was blocked when it was not.
- (Client) Fixed the computer sometimes staying offline after emergency recovery because the VPN server did not answer. Without an answer, the VPN is disconnected and the app says so.
- When the program that deleted a decoy file is identified, it is stopped if an attack is suspected and it is still running. Otherwise the notification gives its name and what to do next.
- Fixed Wi-Fi sometimes staying off after emergency recovery.
- (Client) Fixed WireGuard configurations not being imported, and configurations that specify DNS not connecting.
- (Client) Fixed the VPN sometimes reconnecting automatically on the same network after you chose "Disconnect".
- (Client) Fixed the notification that traffic is blocked sometimes staying on screen after the VPN was disconnected.
- (Client) Fixed RoamSwitch sometimes removing an exit node that you chose in Tailscale yourself.
- (Client) Fixed RoamSwitch sometimes removing a working exit node when Tailscale showed it as offline.
- (Client) Fixed the VPN sometimes still being shown as connected when the exit node in use was not responding. You are now told on screen and by a notification.
- (Client) Traffic that does not go through the VPN is shown in the app and in `roamswitch status`. The app does not say traffic is stopped unless the block was confirmed.
- (Client) Fixed automatic connection sometimes never happening when Tailscale was not yet available at startup. It now connects once Tailscale is available.
- Fixed traffic sometimes stopping on a network adapter connected after startup while a Tailscale exit node was in use. If you choose an exit node directly with the `tailscale` command, connections that have already stalled may take a while to recover.
- (Client) Fixed the exit node setting being left behind, and used again the next time Tailscale started, after you chose "Disconnect" or ran emergency recovery while Tailscale was not running. RoamSwitch now removes it once Tailscale is running.
- (Client) When the kill switch keeps blocking traffic because Tailscale stopped or was logged out, RoamSwitch now tells you once, with the reason and what to do. The same applies when there is no WireGuard tunnel.
- Fixed startup sometimes being cut off by a timeout while the disk was busy.
- (Client) If the kill switch comes off while the VPN is connected, it is put back automatically. You are told when it cannot be put back or when its state stays unconfirmed.
- (Client) Fixed the automatic VPN not connecting after a restart when maximum lockdown was fixed by hand.
- (Client) Fixed the unusual port guard sometimes blocking the distribution's SSH port, and blocks that were no longer needed staying in place.
- Fixed traffic sometimes being cut afterwards when you recovered or lifted an isolation while it was still being applied.
- (Client) Fixed the network sometimes taking a long time to come back after you lifted an isolation on a busy computer.
- Lifting an isolation, lifting a block and deleting a quarantined file are now confirmed before you are told that they worked. When they did not, the reason and what to do next are shown.
- Fixed radios that you had turned off yourself being turned on when an isolation was lifted. Emergency recovery still turns them on.
- Fixed confirmation windows acting on outdated information when the situation changed while they were open: lifting an isolation and allowing a port.
- (Client) When traffic is stopped because of the VPN, the tray menu now shows it and offers "Disconnect".
- (Client) Fixed the VPN being shown as established while Air-Gap was stopping all traffic.
- (Client) Fixed "Connect now" for Tailscale showing nothing when the VPN did not connect. It now shows the reason and what to do next. The same applies when you turn on automatic connection.
- (Client) Fixed the VPN being cut when you chose another exit node while connected with "Connect now". It now stays connected through the exit node you chose.
- (Client) Fixed the connection sometimes being lost when you connected WireGuard again while it was already connected.
- (Client) Fixed a VPN you connected yourself being disconnected when the service restarted or was updated.
- (Server) Fixed the host still being shown as isolated after another operation removed the blocking rules. They are now applied again automatically.
- When a reboot ends an isolation, you are told once that traffic can flow again and what to check. Radios turned off for the isolation are turned back on.
- (Client) Fixed emergency recovery from the app sometimes not restoring everything. Steps that failed are shown by name.
- (Client) Fixed the isolation display disappearing when only the radios were turned back on during an isolation.
- Fixed the record of a released isolation sometimes staying unresolved.
- (Client) Fixed the protection level on screen sometimes differing from the rules actually in place after an isolation was lifted.
- (Client) Fixed a protection level chosen by hand sometimes ending although the machine had not moved to another network.
- (Client) Fixed a protection level chosen "Until the next disconnect" sometimes staying in force after the machine moved to another network.
- Fixed a problem where, with DNS Threat Guard (on the Server, the DNS sinkhole) off or after turning it off, the DNS servers you had set could be replaced by others, or removed so that names could not be resolved. On computers that use NetworkManager and are already in this state, the setting is restored automatically.

**Performance and stability**

- Fixed the daemon's memory use growing and not coming back down.
- Less load while copying many files and when many programs start at once.
- Fixed some of the work that delayed stopping and restarting. A forced stop is now reported separately from a crash.
- USB disks can be ejected even during a scan. You are told when a scan starts.
- (Client) Removing a USB drive from the allow list while it is in use no longer disconnects it at once. The next time you plug it in, it is treated as a device that is not allowed.
- A failure partway through the work of a protection no longer stops the whole of it.
- Fixed recovery copies sometimes not being kept for a changed file, and identical copies being kept more than once.
- Stricter checks of the place where recovery copies are kept. When a copy could not be kept for lack of free space, this is now shown.
- Fixed the saving of recovery copies sometimes being counted as a mass change of files when a user's home (`/home/<name>`) is a separate file system of its own. If copying has stopped because of this, it stays stopped after the update. It resumes by itself 7 days after it stopped. `sudo roamswitch-ransomware-rollback vault status` shows whether it is stopped. If you have had no mass-change notice that you do not recognise, `sudo roamswitch-ransomware-rollback vault hold-clear` resumes it at once.
- (Server) Fixed the web access watch sometimes stopping after a certain access.
- (Client) Fixed a download sometimes staying unchecked when the service stopped while checking it.

**Sensor, settings and updates**

- (Client) Fixed the previous version sometimes staying in use after an update that took two minutes or more (2.8.10 to 2.8.26). If `sudo ls -l /proc/$(systemctl show -p MainPID --value roamswitch)/exe` ends with `(deleted)`, run `sudo systemctl restart roamswitch`.
- (Server) Fixed updates turning timers back on that an administrator had disabled, and `roamswitch-webgate` staying on the previous version after an update.
- (Debian, Ubuntu) Fixed RoamSwitch being removed when the standalone PersonalSOC, PathScope or AccessScope was installed with apt. When you remove RoamSwitch while a standalone tool is installed, you are told to reinstall it. On 2.8.26 or earlier, update RoamSwitch first.
- Fixed duplicates when a Sensor audit was requested twice, results that were not received, and problems with unpairing and entering the pairing code.
- Fixed changes sometimes being lost when the app, a command and the service wrote settings at the same time.
- Fixed passwords sometimes staying in the execution record.
- Fixed the Falco and ClamAV settings not being written on openSUSE, Fedora and the RHEL family. (Server) Also fixed Falco sometimes not starting because of an exception it could not use.
- Fixed ClamAV sometimes being unable to read files, and so giving no scan result, on the RHEL family and Fedora with SELinux enabled. No SELinux setting needs to be changed.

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

## 2.4.23

- Improved notifications and records about network isolation. Whether your Mac was isolated is now recorded after the detection.
- When the network could not be isolated, the notification now shows what to do near the top.
- Improved how approval of USB storage is handled.
- Improved how files and folders created after monitoring has started are handled.
- Reviewed the notifications about changes to logs and history files. Different changes are now notified separately, and grouped changes stay in the history.

## 2.4.22

- Improved how ransomware protection judges file changes.
- Prompts asking whether to allow several external disks are now shown one at a time.
- The title of the notification shown when USB storage is ejected now matches what actually happened.
- Fixed an issue where the AI Agent Setup Audit screen could show a monitoring status that did not match the setting.
- Fixed an issue where RoamSwitch could report that it had quit unexpectedly when starting after the Mac had been shut down.
- Improved how the app starts so that it does not run twice at the same time.
- Fixed an issue where time when your Mac was turned off could be shown as time when monitoring had stopped.
- Fixed an issue where some monitors could be shown as having nothing to watch even though they were working.
- Updated the bundled PathScope to 1.0.10.

## 2.4.21

- Fixed an issue where, with automatic blocking of USB storage turned on, an allowed external disk left connected while the Mac restarted could not be used until it was reconnected.
- Fixed an issue where an external disk allowed for reading and writing could stay read-only.
- Malware found while scanning external HDDs, SSDs and Time Machine backups is now reported right away, without waiting for the scan to finish.
- Improved how RoamSwitch decides whether to end a scan early on external disks with many read errors.
- Fixed an issue where some malware could be mistaken for a harmless test file.
- When a scan of an external disk finds a harmless test file (EICAR), it is now kept in the notification history.
- Fixed an issue where the "partly active" status of ransomware detection could fail to clear.
- Fixed an issue where, with automatic blocking of USB storage turned on, the prompt for a reinserted USB storage device might not appear.
- Notifications about external disk scans now use the actual name of the menu they point to.
- Updated the bundled PathScope to 1.0.9.

## 2.4.20

**Scanning external hard disks and SSDs (Pro)**

- For a disk you connect for the first time, RoamSwitch asks a little while after you connect it whether to scan it. You can scan now, decide later, or never scan that disk automatically.
- Scanning now has a speed limit. It pauses while other work is using the disk and when the disk is slow to respond. A disk that stays read-only until its scan ends is scanned without waiting for other work.
- Disks that were already connected before RoamSwitch started are now scanned too. A little while after it starts, RoamSwitch asks or begins the scan.
- You can change automatic scanning per disk under "USB / BadUSB Guard Settings…" in the menu. Turning it off requires an administrator password.
- If a scan stops partway, RoamSwitch tells you so and what to do next.

## 2.4.19

- Fixed a problem where, with some features turned on, the app could quit right after launch (introduced in 2.4.18).
- If 2.4.18 is installed and does not open, it cannot update itself. Download <https://lafine.net/downloads/RoamSwitch.dmg>, replace RoamSwitch in the Applications folder with it and open it. Your settings are kept.
- External HDDs and SSDs may be scanned in full automatically when connected or after you log in. Large disks take a long time. You can stop the scan with "Stop virus scan" in the menu.

## 2.4.18

2.4.18 was withdrawn because of a defect. Use 2.4.19.

Updating to this version replaces the helper and system extensions.

**External disks**

- USB storage permission and scanning now also apply to external HDDs and SSDs. A disk you allowed for read and write is usable that way from the moment you connect it.
- Folders are now scanned to the end, and items that could not be checked are reported as a count. Telling disk read errors apart is also improved.
- If you eject or unmount a disk during a scan, the scan stops and releases the disk.
- Fixed notifications that could name a different disk, appear twice, or not match the actual state.

**Notifications and status**

- You can create a narrow exception from credential file and decoy credential file notifications.
- You are notified when a decoy credential file is deleted or replaced, and a deleted one is put back.
- Notifications are shorter and say what to do next.
- When a record cannot be read, the app says so instead of showing "0" or "OK".
- "Launch at login" now shows the actual registration state in macOS.

**VPN, isolation and other accounts**

- Fixed how WireGuard and Exit Node state is shown, and how routes and DNS are handled after disconnecting or recovering.
- Fixed returning from isolation or emergency recovery, and handling of a protection level chosen by hand.
- A VPN or block set by another account is no longer changed automatically. Weakening protection for the whole Mac requires administrator authentication.

**Other**

- When launched only to open a link, the app quits after handing over the link.
- Fixed virtual machine and Internet Sharing traffic being cut when pf was reloaded.
- Fixed problems with responsiveness, memory use, windows and menus.

**Limitations in this version**

- External disks already connected before RoamSwitch starts are not scanned automatically. You can check them with "📁 Custom Folder Scan…".
- On macOS 27, the list of connected USB devices or the connection notification may not appear.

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

### 1.0.11

- The report and the screen now start with the conclusion: the numbers of the detections to check, that there is no sign an attack succeeded, and whether some part could not be checked.
- Fixed a crash that could occur when the period was given as a very large number or with a unit in full-width characters. It is now reported as a mistake in the option.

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

### 1.0.10

- Instructions for setting up scheduled runs now match the operating system you are using.
- Fixed an issue where the setup button and its explanation could contradict each other when scheduled runs could not be set up.
- Fixed an issue where text in the previous language remained after switching languages while a comparison with the previous result or a what-if result was shown.
- Fixed an issue where long paths ran off the edge of the screen.

### 1.0.9

- Fixed a problem on Linux where PathScope could suggest a command that changes the owner or permissions of shared folders or a user's home folder. If you followed such a suggestion for the temporary folders (/tmp, /var/tmp), restore them with `sudo chmod 1777 /tmp /var/tmp`. If you changed the owner of a home folder, restore it with `sudo chown USER: /home/USER`.
- Reads more of the scheduled job and service settings to find files that run as administrator. Forms it cannot read are listed as not collected.
- Also checks the folders that scheduled job and service settings name as places to search for components.
- No longer suggests commands that change the owner or permissions of the standard /usr/local folders themselves.
- Long commands and paths now wrap.
- Times in the history and in the comparison with the previous run follow your computer's time zone and the selected language.
- Replaced internal names shown on screen with plain wording.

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

### 1.0.12

- The report, the screen and the terminal output are shorter. Only what to do today and what to check when you have time come first. The evidence, counts and charts are under "Details".
- Fixed the overall risk being high even without a single finding of high severity. Because the calculation changed, the first check after the update says that the value cannot be compared with the previous one.

### 1.0.11

- An entry made up only of vulnerabilities the distributor has not fixed yet is now rated "low" and says so. Those known to be exploited, or likely to be, are not affected.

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
