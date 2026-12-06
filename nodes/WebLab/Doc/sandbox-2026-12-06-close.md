# WebLab `sandbox` — session close 2026-12-06 16:15

Focus (owner "a separate topic = the second futro S940 preparation as sandbox machine", "you will guide the verification", "prepare a very detailed plan", "v2"): verify the Proxmox install, then the plan for the preparation section. Not in focus: Zax (its own close note `ZaxModbus-PS/Doc/new-hardware/2026-12-06-close.md`; L3 runs alone to about 00:20).

## Done
1. **Install verification PASS P0-P13** (owner's hands and answers, guided one step at a time): record `proxmox-verify-20261206.md`. One FAIL on the way, fixed: P0.2 address .129 without reservation -> .221 (console: `/etc/network/interfaces` + `/etc/hosts`, reboot) + router reservation for MAC 4c:52:62:a6:2c:a8. Reboot and headless power-on PASS.
2. **Machine:** Proxmox VE 9.3.1, kernel 7.0.14-32-pve, 4 CPUs VT-x, 15.39 GB RAM, 192.168.20.221/24 on vmbr0 (nic0), gateway/DNS .1, search home.arpa; system on sda (ext4 + LVM-thin); nvme0n1 256 GB with one NTFS partition, unused; no-subscription source, up to date; NTP synced.
3. **Preparation plan** v1 `sandbox-lab-preparation-20261206.md` (Part A second disk, B vmbr1 + NAT, C isolation rules, D lab1 + Claude Code + snapshot), second-disk recommendation (b) added on the owner's request.
4. **Fable review** (owner "ask fable"; only his words + the plan + the verification record): `sandbox-lab-preparation-review-fable-20261206.md`, saved unedited, 16 findings (Part C: IPv6 to the host, INPUT drop blocks answers to the host's connections, before/after targets).
5. **Plan v2** (owner `v2`): `sandbox-lab-preparation-20261206-v2.md`, all 16 findings applied, change list at its end. v1 kept until "merge". Nothing of it run.
6. `INDEX.md`: sandbox row (IP, MAC, two SSDs, PASS P0-P13), links to the record, v1, review, v2.

## Mistakes of the session
- P10 question said the S940 CPU is AMD (AMD-V): wrong, f22 (same model) `lscpu` = Intel Pentium Silver J5005, VT-x; corrected before the answer.
- "this step": I read it as steps 2-4; the owner said "this section on preparation" (same scope). He rejected my web lookup of the Proxmox/Claude docs; the plan marks unlooked facts [check] instead.

## Next
1. Owner: decisions L1-L9 of v2 (L1 second disk after A0; L8 router page port; L9 router WAN address and port forwards).
2. Owner runs v2 Part A-D at `sandbox`; I guide the steps he asks for and judge each check (as P0-P13).
3. "merge" of v1 and v2: owner's word (v1 stays until then).
4. After Part D: Fable part 2 step 5 (Playwright + headless Chromium in lab1).

## Not checked
Everything marked [check] in v2. Claude has not contacted `sandbox` or the router: every result is the owner's answer.
