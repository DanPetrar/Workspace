# WebLab

Topic of the second Futro S940: an isolated lab to try Claude features and web applications, kept away from the bench and from 192.168.20.x. Not a Zax node; Zax work never runs here. Opened 2026-11-17 (owner).

| Machine | Role | Status | IP | Notes |
|---------|------|--------|-----|-------|
| sandbox | isolated lab (Proxmox VE 9.3.1 installed by the owner) | install verified 2026-12-06: PASS P0-P13 (headless), `Doc/proxmox-verify-20261206.md` | 192.168.20.221 (static, router reservation by MAC; owner 2026-12-06) | Fujitsu Futro S940, 16 GB RAM, two 256 GB SSDs. Hostname `sandbox`. MAC 4c:52:62:a6:2c:a8 (vmbr0, owner 2026-12-06). Web `https://192.168.20.221:8006`. |

## Documents
- Install verification 2026-12-06 (status and next step at its end): `Doc/proxmox-verify-20261206.md`.
- Lab preparation plan 2026-12-06 (second disk, vmbr1 + NAT, isolation rules, lab1 + Claude Code + snapshot; not run): `Doc/sandbox-lab-preparation-20261206.md`.
- Fable review of the plan (16 findings): `Doc/sandbox-lab-preparation-review-fable-20261206.md`. Plan v2 with the review applied (v1 kept until "merge"; not run): `Doc/sandbox-lab-preparation-20261206-v2.md`.
- Session close 2026-11-14: `Doc/second-futro-2026-11-14-close.md` (state, open items 1-4).
- Fable part 1 (3 usages, 2 to avoid): `Doc/second-futro-usage-fable-20261114.md`.
- Fable part 2 (isolated lab, 11 steps, one check each): `Doc/second-futro-usage-fable-20261114-part2.md`. Nothing in it was run.

## Open (owner decides)
1. Proxmox install yes/no, and when (part 2 steps 1-4).
2. Merge of Fable part 1 and part 2: not said.
3. Docs connector for the account: owner's action.
4. Router: DHCP entry and isolation of the lab bridge (not checked).
