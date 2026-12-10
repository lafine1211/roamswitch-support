# Can the automatic blocks be turned against you? Approach and scope of verification

Written 2026-09-25 for Mac 1.10.3 and Linux 1.10.4. It reads the source and the unit tests. It does not
claim a live attack reproduction except where a lab measurement is named.

An automatic block is a tool for an attacker if a forged packet can make the defence cut off a legitimate
peer. This page lists the points that were considered and the design policy that follows from them.

## Port-scan auto-block (Mac and Linux)

A SYN scan never completes a handshake, so the source address is whatever the sender writes there. The policy:

- Forged SYNs whose source is the default gateway, a DNS resolver, or this host are detected and recorded, never blocked.
- Loopback, broadcast, multicast and unspecified sources are never blocked.
- Linux also checks the source MAC of the frame, and does not block a source that looks forged.
- A block covers only new inbound TCP connections, so replies and established flows keep working.
- Floods of forged packets are handled so that log volume and pf state-table use stay bounded (Linux 1.9.87, Mac 1.9.47).

These are covered by unit tests on Mac and Linux. Where the source cannot be fully verified, some room remains
for a forged source to be blocked. Known limits are tracked internally.

## ARP-spoof detection and the Air-Gap

Detection of a changed gateway MAC can lead to a full network cut (Air-Gap) when lockdown is active, or when
the user chooses "contain now" on the warning. A forged ARP reply is enough to trigger the detection, so an
attacker on the same segment can make the warning appear. This is a denial-of-service path by design.

- Mac: outside lockdown the detection only warns. The Air-Gap needs the user's choice or lockdown. A read-only
  check releases an ARP-caused isolation automatically when it can confirm the cause is gone. When it cannot
  confirm, the isolation stays until it is released by hand.
- Linux: the ARP re-check sends a direct ARP request when the gateway has no neighbour entry
  (`arp_recheck_active_probe`, on by default, from 1.9.91) to reduce isolations that stay stuck.

## Hourly cap on automatic actions (added 2026-11-12)

A flood of forged sources can still ask for many automatic actions. So Mac and Linux cap the number of automatic
actions per hour, and the count carries over a restart. An action over the cap is not carried out: it is
recorded as `refused` and sent as a recommendation. Actions you start by hand are not counted. The keys are
`max_auto_tier`, `ban_per_hour`, `freeze_per_hour` and `airgap_per_hour` (Linux settings; on Mac
`/Library/Application Support/RoamSwitch/auto_action_limits.json`, changed with an administrator's approval).
Emergency restore first undoes the journaled network blocks that are still in effect, newest first.

## Lab results

The Linux cases (forged gateway ARP, forged-source SYN scans, release of an ARP isolation) were run on a real kernel and a real LAN on 2026-09-26; see [REAL_HOST_TESTS_2026-09-26.md](REAL_HOST_TESTS_2026-09-26.md). That run found and fixed a false full cut-off on some device configurations, and an isolation record lost on every service restart.

## Not verified

- How far a rogue access point can mislead the trusted-network decision. Not measured, because it could disrupt the real LAN.
- A third-party reproduction of any of the above.
