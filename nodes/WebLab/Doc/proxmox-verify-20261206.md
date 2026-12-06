# sandbox: Proxmox 9.3.1 install verification, 2026-12-06

Owner's install: Proxmox VE 9.3.1, second 256 GB SSD added. Owner's hands and eyes; Claude asks one step at a time and judges PASS / FAIL from his answers (owner `go` 2026-12-06). Checks from `proxmox-install-guide-20261117-v2.md` §6-§8 (V1-V8, S1-S15) + S16 (two disks).

| Step | Check | Owner's answer | Verdict |
|---|---|---|---|
| P0.1 | IP/CIDR, gateway | 192.168.20.129/24, gateway 192.168.20.1 | recorded |
| P0.2 | .129 outside DHCP range or reserved | not yet reserved | FAIL (open): fix = router reservation .129 for sandbox's MAC |
| P0.2 fix | IP changed to .221 (interfaces + hosts, reboot) | console shows https://192.168.20.221:8006/ | PASS (address); reservation: see P0.3 |
| P0.3 | router reservation .221 | MAC 4c:52:62:a6:2c:a8 (owner: steps 1-5 done) | PASS (owner's word, router not seen by Claude) |

## Status 2026-12-06 (saved on the owner's `save current status`)
- Done: P0.1-P0.3. sandbox = Proxmox VE 9.3.1, **192.168.20.221/24** (changed from .129 at the console: `/etc/network/interfaces` + `/etc/hosts`, reboot), gateway 192.168.20.1, MAC **4c:52:62:a6:2c:a8** (vmbr0), router reservation .221 (owner's word). Two 256 GB SSDs.
- Next: **P0.4** = installer file system and disks (ext4/xfs on one SSD, or zfs RAID1 over both); then P1 login `https://192.168.20.221:8006`, P2-P13 as the plan (guide v2 §6-§8 + S16).
- Claude has not contacted sandbox or the router: every result above is the owner's answer.
