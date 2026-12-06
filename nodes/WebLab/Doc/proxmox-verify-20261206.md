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
| P4a (S1) | `pveversion` | pve-manager/9.3.1/4cbab754a7da645d (running kernel: 7.0.14-32-pve) | PASS |
| P4b (V1) | Summary CPU(s), RAM | 4 CPUs; RAM 1.79 GB used of 15.39 GB | PASS |
| P5 (V2, S16) | sandbox → Disks: size, usage, SMART | sda 256GB LVM PASSED; nvme0n1 256GB partitions PASSED (S16: system on sda, from the P0.4 `lsblk`) | PASS |
| P6a (S11) | VG/LV layout | from the P0.4 `lsblk`: VG `pve` with LVs swap 8G, root 69.2G ext4 /, data 140.9G thin pool | PASS |
| P6 (V3, S10, S12) | `pvesm status` | local dir active, 70.9 GB, 8.63 % used; local-lvm lvmthin active, 147.7 GB, 0 % used | PASS (S12: local = root file system, 91 % free) |
| P7 (S3, S4) | `ip -br a`; ping gateway | nic0 UP (no address); vmbr0 UP 192.168.20.221/24 (link-local fe80::4e52:62ff:fea6:2ca8 = MAC 4c:52:62:a6:2c:a8); ping 192.168.20.1: 3/3, 0 % loss, ~1.1 ms | PASS (V4 bridge port and gateway line: in P8) |
| P8 (V4, V5, S5, S6) | vmbr0 in /etc/network/interfaces; resolv.conf; ping 1.1.1.1, deb.debian.org | static 192.168.20.221/24, gateway 192.168.20.1, bridge-ports nic0, stp off, fd 0; search home.arpa, nameserver 192.168.20.1; 1.1.1.1 3/3 ~18 ms; deb.debian.org resolved (debian.map.fastlydns.net 146.75.122.132) 3/3 ~32 ms | PASS |
| P9 (V6, S13) | `timedatectl` | 2026-12-06 14:56:33 EET; Europe/Bucharest (EET, +0200); System clock synchronized: yes; NTP service: active; RTC in local TZ: no | PASS (PC comparison not given; NTP-synced) |
| P10 (S7, S8, S9) | services; /dev/kvm; lscpu | pveproxy, pvedaemon, pve-cluster, pvestatd: 4 x active; /dev/kvm crw-rw---- root kvm 10,232 (Dec 6 14:00); Virtualization: VT-x | PASS |
| P11 (S14, S15) | `apt update`; `dmesg --level=err,crit` | All packages are up to date (no Err:); one line `[0.252582] x86/cpu: SGX disabled or unsupported by BIOS.` | PASS (SGX = Intel enclave feature, not used by Proxmox; one line at boot, not a fault) |
| P12 (§8.3) | reboot from the web page; `uptime -s; ip -br a show vmbr0` | boot 2026-12-06 15:13:09; vmbr0 UP 192.168.20.221/24 | PASS (same address and name after the reboot) |
| P13 (§8.4) | shutdown -h now, monitor and keyboard unplugged, power button; `uptime -s; pveversion` | boot 2026-12-06 15:19:50; pve-manager/9.3.1/4cbab754a7da645d (kernel 7.0.14-32-pve), web page answered | PASS (headless start) |

## Result 2026-12-06 15:20: PASS, P0-P13 (all checks of guide v2 §6-§8 + S16)

- sandbox = Proxmox VE 9.3.1, kernel 7.0.14-32-pve, 4 CPUs (VT-x), 15.39 GB RAM; **192.168.20.221/24** static on vmbr0 (bridge-ports nic0; changed from .129 at the console), gateway and DNS 192.168.20.1, search home.arpa; MAC **4c:52:62:a6:2c:a8**; router reservation .221 (owner's word). System on sda (ext4 + LVM-thin: local 70.9 GB, local-lvm 147.7 GB); nvme0n1 256 GB, one NTFS partition, SMART PASSED, unused by Proxmox. Repositories: no-subscription on, both enterprise off; up to date. NTP synced, Europe/Bucharest. Reboot and headless power-on PASS; runs without monitor and keyboard.
- One FAIL on the way, fixed: P0.2 (address .129 without reservation) -> address .221 + router reservation.
- Open (owner decides; not in this plan): the NTFS partition on nvme0n1 (keep, or wipe and add as storage); the web page on port 8006 is reachable from the whole bench LAN until the firewall / isolation steps (Fable part 2 steps 2-4).
- Note: copying from the web Shell once kept old text (refresh output pasted three times); later pastes worked. My P10 question first said AMD-V: wrong, the S940 is Intel (f22 `lscpu`: Pentium Silver J5005, VT-x).
- Claude has not contacted sandbox or the router: every result above is the owner's answer.
