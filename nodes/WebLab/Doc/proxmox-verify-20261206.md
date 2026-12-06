# sandbox: Proxmox 9.3.1 install verification, 2026-12-06

Owner's install: Proxmox VE 9.3.1, second 256 GB SSD added. Owner's hands and eyes; Claude asks one step at a time and judges PASS / FAIL from his answers (owner `go` 2026-12-06). Checks from `proxmox-install-guide-20261117-v2.md` §6-§8 (V1-V8, S1-S15) + S16 (two disks).

| Step | Check | Owner's answer | Verdict |
|---|---|---|---|
| P0.1 | IP/CIDR, gateway | 192.168.20.129/24, gateway 192.168.20.1 | recorded |
| P0.2 | .129 outside DHCP range or reserved | not yet reserved | FAIL (open): fix = router reservation .129 for sandbox's MAC |
| P0.2 fix | IP changed to .221 (interfaces + hosts, reboot) | console shows https://192.168.20.221:8006/ | PASS (address); reservation: see P0.3 |
| P0.3 | router reservation .221 | MAC 4c:52:62:a6:2c:a8 (owner: steps 1-5 done) | PASS (owner's word, router not seen by Claude) |
| P0.4 | installer file system and disks (`lsblk`) | sda 238.5G: sda2 1G vfat /boot/efi, sda3 237G LVM2 (pve-swap 8G, pve-root 69.2G ext4 /, pve-data 140.9G thin pool); nvme0n1 238.5G: one partition nvme0n1p1 238.5G **ntfs**, not used by Proxmox | PASS: layout (a) ext4 + LVM-thin on sda; second disk = nvme0n1, NTFS, outside Proxmox (owner decides) |
| P1 | web login https://192.168.20.221:8006, sandbox in the tree, no red marks | yes | PASS |
| P2 (V7) | repositories (`grep` of /etc/apt/sources.list.d/*.sources) | pve-enterprise `Enabled: false`; ceph-tentacle enterprise `Enabled: false`; proxmox.sources pve-no-subscription (trixie) enabled; debian trixie, trixie-updates, trixie-security enabled | PASS |
| P3a | Updates → Refresh | 4 sources fetched (debian trixie, trixie-security, trixie-updates, download.proxmox.com pve trixie), no Err/401, `TASK OK` | PASS |
| P3b (V8) | packages to upgrade (`apt list --upgradable`, count; kernel count) | 0 0 | PASS: up to date, no upgrade and no reboot needed |

## Status 2026-12-06 (updated on the owner's `update current status`)
- Done, all PASS: P0.1-P0.4, P1, P2 (V7), P3 (V8). sandbox = Proxmox VE 9.3.1, **192.168.20.221/24** (changed from .129 at the console: `/etc/network/interfaces` + `/etc/hosts`, reboot), gateway 192.168.20.1, MAC **4c:52:62:a6:2c:a8** (vmbr0), router reservation .221 (owner's word). System on sda (ext4 + LVM-thin); nvme0n1 238.5G with one NTFS partition, unused by Proxmox (owner decides). Repositories: no-subscription on, both enterprise off; refresh TASK OK; 0 packages to upgrade.
- Next: **P4** = `pveversion` line, Summary CPU(s), RAM total (asked, not answered yet); then P5 disks (V2 + S16), P6 storage (V3, S10, S11 for layout a), P7-P13.
- Note: copying from the web Shell did not take new text (the same refresh output was pasted three times); the owner types short answers instead.
- Claude has not contacted sandbox or the router: every result above is the owner's answer.
