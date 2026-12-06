# Review: `sandbox-lab-preparation-20261206.md`

Reviewer: Fable, 2026-12-06. The owner's words: "can you ask fable to review the plan?" (the plan = the preparation
section, Parts A-D, with the second-disk recommendation added on his request).
This is a report. The plan was not changed. Nothing was run on `sandbox`, the router or any unit. No web lookup.
One read-only lookup on f22: `~/.claude/settings.json` (for finding 7).
**[check]** = from my knowledge, not looked up today, as in the plan.

**Verdict:** the plan is good and can be followed in its order. Parts A, B and D work as written, apart from small
points. **Part C has three gaps; fix them before C1:**
- the lab can still reach the host's web page and ssh over IPv6 (finding 1);
- the INPUT rule also blocks the answers to the host's own connections into the lab, so the tunnel of the next step
  (Playwright, "the owner watches it through the tunnel") will not work (finding 2);
- the "before / after" test does not prove each CLOSED (finding 3).
Second disk: I agree with **(b)**, with one look at the NTFS partition before the wipe (finding 9) and one backup
step that the plan's reasoning counts on but never does (finding 8).

## What I checked, and how

| Check | Source | Result |
|---|---|---|
| The plan covers Fable part 2 steps 2-4 | `second-futro-usage-fable-20261114-part2.md`, table "Steps" and "What is isolated from what" | Steps 2, 3, 4 all covered. Two points of step 4 are not fully covered: "connectors off" (finding 7) and the tunnel of step 5 (finding 2) |
| Host facts used in the plan | `proxmox-verify-20261206.md` | equal: .221, gateway and DNS .1, vmbr0 on nic0, sda + nvme0n1 238.5G NTFS, local / local-lvm, IPv6 link-local present on vmbr0 (P7) |
| Commands and option names (`pct create`, `pveam`, `pct snapshot`, iptables lines, ifupdown2 lines) | my knowledge | correct as far as I know; the points where I doubt the plan are findings 4, 6, 12 |
| Connector switch on f22 | f22 `~/.claude/settings.json` | key `"disableClaudeAiConnectors": true` |
| Names used twice | the plan itself | one mismatch: `nvme-thin` (L6) vs `nvmethin` (Part A, D1). Finding 10 |

## Findings: fix before Part C

**1. IPv6 is a way from the lab to the host (Part C, section 5 "IPv6").**
The rules are `iptables` only (IPv4). When the first container joins `vmbr1`, the host gives `vmbr1` an IPv6
link-local address `fe80::...` (as `vmbr0` has one, P7) **[check]**. The web page (pveproxy) and ssh listen on
IPv6 too **[check]**. So from the lab, `https://[fe80::...%eth0]:8006` and ssh to that address are not stopped by
`INPUT -i vmbr1 -j DROP`. Section 5 says "only `fe80::` lines": that is exactly the address that opens this way.
The lab cannot reach the bench LAN over IPv6 (link-local addresses are not routed, and the host does not route IPv6).
Fix, one line in the `vmbr1` block (the bridge still passes frames between containers; only the host has no IPv6
address on it):
```
        post-up   echo 1 > /proc/sys/net/ipv6/conf/vmbr1/disable_ipv6
```
Check (host, with `nettest` running): `ip -br a show vmbr1` shows `10.10.10.1/24` and **no** `fe80::` address.
Do the same check now in Part B (B6, "before" picture): if it shows an `fe80::` address, the hole is confirmed.

**2. `INPUT -i vmbr1 -j DROP` also drops the answers to the host's own connections (C1).**
When the host opens a connection into the lab (ping, or the ssh tunnel of Fable step 5:
`ssh -L 8080:10.10.10.10:8080 root@192.168.20.221`), the lab's answer enters the host on `vmbr1` and hits the DROP.
Result: from the host, `ping 10.10.10.90` = 100 % loss, and the tunnel of the next step does not work. Part D does
not notice, because `pct enter` does not use the network.
Fix: accept only answers, above the DROP. The lab still cannot open anything on the host.
```
        post-up   iptables -I INPUT -i vmbr1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
        post-down iptables -D INPUT -i vmbr1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```
It must come **after** the `INPUT ... -j DROP` line in the file: `-I` puts each new rule on top, so the line
written later ends above. Check (host): `ping -c 2 10.10.10.90` = 0 % loss, and C3 still gives all CLOSED.
Add both to the PASS list (C3 and D7).

**3. A CLOSED is a PASS only if the same target was OPEN before (B6, C3, PASS list).**
B6 tests 4 targets, C3 tests 5: the router `192.168.20.1/80` is only in C3. If the router's page is not on port 80,
it is CLOSED before and after, and C3 "proves" nothing for it. B6 also says "if some are already CLOSED, it is not a
fault": correct, but then the C3 result for that target is **NOT TESTED**, not PASS.
Fix: B6 uses the same 5 targets as C3 (take the router port where its web page really answers, 80 or 443). PASS
list: B6 "5 x OPEN"; C3 "5 x CLOSED; a target that was CLOSED in B6 = NOT TESTED".

**4. C2 `ifdown vmbr1; ifup vmbr1` with `nettest` running: it probably does not "come back by itself".**
`ifdown` deletes the bridge; `ifup` makes a new one with `bridge-ports none`. The container's port (`veth900i0`) is
not put back into it **[check]**. Then in C3 all five targets are CLOSED because `nettest` has no network at all,
not because of the rules; only the `apt-get update` line shows it (it fails), and the owner is sent to the
troubleshooting row "rules block too much", which is the wrong lead.
Fix: `pct stop 900` before C1; `pct start 900` at the start of C3. Same in section 4 ("take the lab network
away": the plan already stops both containers first, good).

**5. The router's public address: the lab can reach it (section 5, Limits).**
The rules drop private addresses only. A packet from the lab to the router's own **public** address goes out
through the router, and the router may answer it itself (its admin page) or pass it on through a port forward to a
device on the bench LAN (NAT loopback) **[check: depends on the router]**. Then the lab reaches the bench LAN after
all.
Fix: the owner knows if the router has port forwards to the bench LAN and if its page answers on the public address.
Add one target to B6 and C3: `<public address>/<forwarded port>` (and `/80` or `/443`). If it is OPEN in C3:
either turn off NAT loopback / the forward on the router, or (only with a fixed public address) one more drop line
`-d <public address>` with its `post-down` twin. Name this in section 5 in any case.

**6. Rules added twice after any later `ifreload -a`.**
`ifreload -a` runs the `post-up` lines of **every** interface again, also unchanged ones, and does not run
`post-down` first **[check]**. The web page's "Apply Configuration" (sandbox → System → Network) runs `ifreload -a`
**[check]**. So after any later network change in the web page, every rule is there twice: it still blocks (a
DROP twice is still a DROP), but C2 "each once" fails, and one `ifdown` removes only one copy.
Fix: write each rule so that it is added only when it is not there yet. The plan's own `echo 1 > ...` line already
needs a shell, so `||` works in these lines too **[check]**. Example for one line; all others the same way:
```
        post-up   iptables -C INPUT -i vmbr1 -j DROP 2>/dev/null || iptables -I INPUT -i vmbr1 -j DROP
```
With this, C2 can also use `ifreload -a`, and the duplicate note in C2 is no longer needed.
Also say in the plan: do not edit `vmbr1` in the web page; edit the file only (whether the web page keeps the
`post-up` lines when it rewrites the file: **[check]**).

**The whole `vmbr1` block after findings 1, 2, 6** (proposal; one block for C1 that replaces the Part B block,
so the owner does not add lines in the middle). The `ip_forward` line goes last: at boot, if a line before it fails
and ifupdown2 stops there **[check]**, the host does not route the lab at all.
```
auto vmbr1
iface vmbr1 inet static
        address 10.10.10.1/24
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        post-up   echo 1 > /proc/sys/net/ipv6/conf/vmbr1/disable_ipv6
        post-up   iptables -C FORWARD -i vmbr1 -d 10.0.0.0/8 -j DROP 2>/dev/null || iptables -I FORWARD -i vmbr1 -d 10.0.0.0/8 -j DROP
        post-up   iptables -C FORWARD -i vmbr1 -d 172.16.0.0/12 -j DROP 2>/dev/null || iptables -I FORWARD -i vmbr1 -d 172.16.0.0/12 -j DROP
        post-up   iptables -C FORWARD -i vmbr1 -d 192.168.0.0/16 -j DROP 2>/dev/null || iptables -I FORWARD -i vmbr1 -d 192.168.0.0/16 -j DROP
        post-up   iptables -C INPUT -i vmbr1 -j DROP 2>/dev/null || iptables -I INPUT -i vmbr1 -j DROP
        post-up   iptables -C INPUT -i vmbr1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT 2>/dev/null || iptables -I INPUT -i vmbr1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
        post-up   iptables -t nat -C POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
        post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
        post-down iptables -D FORWARD -i vmbr1 -d 10.0.0.0/8 -j DROP
        post-down iptables -D FORWARD -i vmbr1 -d 172.16.0.0/12 -j DROP
        post-down iptables -D FORWARD -i vmbr1 -d 192.168.0.0/16 -j DROP
        post-down iptables -D INPUT -i vmbr1 -j DROP
        post-down iptables -D INPUT -i vmbr1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
        post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
```
Long lines: in `nano` each `post-up` must stay **one** line (no Enter inside it).

## Findings: fix before Part D

**7. Connectors: the plan checks, but does not switch them off (D5).**
Fable step 4 says "connectors off, the same setting as on f22". On f22 that setting is
`"disableClaudeAiConnectors": true` in `~/.claude/settings.json` (read today). The plan expects "no settings file",
so the lab would run with the account's connectors allowed. `claude mcp list` may not show claude.ai connectors
at all **[check]**, so "no servers" there is not a proof.
Fix, in D5 as `lab`, before the snapshot:
```
mkdir -p ~/.claude
echo '{ "disableClaudeAiConnectors": true }' > ~/.claude/settings.json
cat ~/.claude/settings.json
```
(Only if the file did not exist; if it exists, send it to me first.) Check: start `claude`, type `/mcp`: no
claude.ai entries **[check]**.
Also look at what the account sends by itself (f22 got one skill synced from the account, part 2 "Facts used"):
`ls -la ~/.claude/skills ~/.claude/plugins 2>&1`. Write what is there into the first journal row; do not remove.

**8. The second-disk reasoning counts on a backup that no step makes (Part A, D6).**
"A dead disk then loses either the lab or its backup, never both" holds only if a backup exists. The snapshot
`clean` is on the same disk as the container, so it is not a backup. Also, the container settings (`/etc/pve`)
live on `sda`: after a reinstall of Proxmox, the lab disk on the NVMe is still there but the container must be
restored from a backup to be usable.
Fix: one step **D8** after D6 (`local` holds backups by default **[check]**; it has 64 GB free, P6):
```
vzdump 101 --storage local --mode stop --compress zstd
```
Check: **101 (lab1) → Backup** lists one file. Note: the backup and the snapshot both contain the Claude login of
`lab` (finding 11); keep backup files inside `sandbox`.

## Findings: small

**9. Look before the wipe (Part A (b)).** The plan says Claude cannot see the disk. The owner can, in one minute,
without changing it:
```
mkdir -p /mnt/old && mount -t ntfs3 -o ro /dev/nvme0n1p1 /mnt/old && ls /mnt/old; umount /mnt/old
```
**[check]** that `ntfs3` is in the Proxmox kernel. If the mount refuses (Windows was hibernated, or the disk is
encrypted), it was a Windows system disk: decide from that. My recommendation stays **(b)**: the lab on the NVMe,
the system and the backups on `sda`.

**10. Name mismatch.** L6 says `nvme-thin`; Part A and D1 say `nvmethin`. Use `nvmethin` in all three places.

**11. Order of D6 and D7, and the login in the snapshot.** Do D7 (isolation check) **before** D6, so that `clean`
is a checked state. The snapshot holds the login: after a rollback weeks later, `claude` may ask to log in again
(the stored login may have expired) **[check]**; this is normal, not a fault.

**12. D4 login over the web Shell.** The login URL is long and wraps over several lines; copying it from the web
Shell may cut it or add breaks (the P3 paste problem). Fallback that works with today's setup: from the owner's PC
terminal `ssh root@192.168.20.221`, then `pct enter 101`, `su - lab`, `claude`; copy the URL from there.
Add it to the D4 row of section 4.

**13. D2 details.** `adduser --gecos ""` may print a warning on Debian 13 (`--gecos` is old; `--comment ""` is the
new name) **[check]**; a warning is not a fault. `sudo` is installed but `lab` is not given sudo rights: good (Claude
in the lab has no root); say it in the plan, so the owner knows that root work in the lab (example: the system
packages Playwright needs in step 5) is done by him through `pct enter 101`, as root.

**14. Containers talking to each other (C1, "Containers on vmbr1 still talk to each other").** This holds only if
bridged traffic does not pass through iptables **[check]**. If it does, `-d 10.0.0.0/8` also drops `lab1` →
`nettest`. Check on the host: `sysctl net.bridge.bridge-nf-call-iptables`: "unknown key" or `0` = the sentence
holds; `1` = tell me. Not needed for Parts A-D; it matters for the later service copy inside the lab network.

**15. Keep the checks running after changes (section 5).** Fable part 2, Limit 2: the rules are checked again after
every Proxmox update, every network change and every firewall setting change. The plan does not say it. Add one
line: "after a Proxmox update, a network change, or turning on the Proxmox firewall: `pct start 900`, C2 + C3,
`pct stop 900` (2 minutes)". Turning on the Proxmox firewall later also needs the extra lines of the same manual
section for that case **[check]**.

**16. Optional, the owner's choice.** If the router's internet side uses a `100.64.x.x` address (provider NAT), add
`100.64.0.0/10` to the drop list the same way. The B6/C3 test opens a TCP connection to f22's ssh: harmless
(f22 logs one closed connection); another bench host works the same.

## What is good and should stay

- The order "internet first, then the before picture, then the rules, then the after picture" is the right one.
- Copy of `/etc/network/interfaces` and the console way back, before any network change.
- Rules on the host, not in the container; Proxmox firewall off for now; public DNS so no exception to the router.
- L3 = all private ranges (wider than my minimum in part 2): better, it covers networks behind the router too.
- Unprivileged container, own user `lab`, prompts on, no keys, `nettest` kept stopped for later re-checks.
- The reboot check C5 and the "Not checked" list.

## Changes to the PASS list (summary)

| # | New or changed | Expected |
|---|---|---|
| B6 | changed | 5 targets (same as C3) + public address (finding 5), all OPEN; `fe80::` on `vmbr1` noted |
| C2 | changed | also `disable_ipv6` = 1 on `vmbr1` (no `fe80::`), the ESTABLISHED line once |
| C3 | changed | all CLOSED; a target CLOSED in B6 = NOT TESTED; host `ping 10.10.10.90` 0 % loss |
| D5 | changed | `settings.json` with `disableClaudeAiConnectors: true`; `/mcp` without claude.ai entries; synced skills written down |
| D7 | moved | before D6 |
| D8 | new | backup of 101 on `local` listed |
