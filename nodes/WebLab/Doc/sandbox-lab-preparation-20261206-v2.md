# Preparing the lab on `sandbox` — step by step (after the install check) — v2

Written 2026-12-06 for the owner's hands, after the install verification PASS P0-P13 (`proxmox-verify-20261206.md`).
**v2** = v1 (`sandbox-lab-preparation-20261206.md`, kept until the owner says "merge") with the changes of the Fable
review (`sandbox-lab-preparation-review-fable-20261206.md`, findings 1-16), owner `v2` 2026-12-06. The list of
changes against v1 is at the end.

It covers the preparation section: **Part A** the second disk (your decision), **Part B** the internal network
`vmbr1` with NAT (Fable part 2, step 2), **Part C** the isolation rules (step 3), **Part D** the container `lab1`
with Claude Code, the snapshot `clean` and a first backup (step 4), then the PASS list.

How to use it: do the parts in order; each step ends with a **check**. If a check does not give the expected result,
stop there and ask me: give the step number and the exact text on the screen.

Marks: **[check]** = from knowledge, not looked up today: compare it with what you see. Commands are typed in
**sandbox → Shell** (web page, you are `root`) unless the step says otherwise.

Verdicts: a check is **PASS** only if you saw the expected result. A "CLOSED" counts only if the same target was
"OPEN" before the rules; otherwise that target is **NOT TESTED** (not PASS).

---

## 0. What you build, in plain words

```
 internet
    |
 router 192.168.20.1 ---- bench LAN 192.168.20.0/24 (f22, workstation, units ...)
    |
 sandbox host  vmbr0 = 192.168.20.221   (web page :8006, ssh :22)
    |   NAT: lab traffic leaves with the host's address
    |   RULES: lab -> any private network = dropped; lab -> host = dropped (answers to the host's own
    |          connections into the lab are let through); no IPv6 address of the host on the lab side
 sandbox host  vmbr1 = 10.10.10.1  (internal bridge, no network card)
    |
 lab1 = 10.10.10.10  (container: Debian 13, Claude Code)
 nettest = 10.10.10.90 (small test container, used for the checks, then kept stopped)
```

- The lab reaches **the internet only**. It cannot open anything on 192.168.20.x (bench, router, f22, units), nor on
  the host itself (web page, ssh), over IPv4 or IPv6.
- The host can still open connections into the lab (ping, and the ssh tunnel of the next step, Fable step 5).
- You reach `lab1` from the host: **sandbox → Shell**, then `pct enter 101`. No port of the lab is open to the LAN.
- The rules live on the host, in one file. A container cannot change them, and every new container on `vmbr1`
  gets them without any setting.

Time: Part A 10-15 min; Part B 30 min; Part C 25 min; Part D 50 min (most of it is downloads, the login and the backup).

---

## 1. Decisions and values (fill in before you start)

| # | What | Proposed | Your value |
|---|---|---|---|
| L1 | Second disk `nvme0n1` (one NTFS partition) | (a) keep it as it is, or (b) wipe it and add it as storage `nvmethin`. **Recommended: (b)**, only if nothing on the NTFS partition is needed (Part A, look first) | ______ |
| L2 | Internal network | `10.10.10.0/24`, host `10.10.10.1` | must not exist anywhere else at your site; if it does, take another, e.g. `10.77.0.0/24` |
| L3 | What the lab may not reach | all private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (covers the bench LAN and any other LAN behind the router) | or only `192.168.20.0/24` (Fable's minimum) |
| L4 | DNS for the lab | `1.1.1.1` (public; no exception towards the router needed) | |
| L5 | Test container | ID `900`, name `nettest`, `10.10.10.90`, 512 MB, 4 GB disk | |
| L6 | Lab container | ID `101`, name `lab1`, `10.10.10.10`, 4 GB RAM, 2 cores, 16 GB disk, on `local-lvm` (or `nvmethin` if L1 = b) | |
| L7 | User inside `lab1` | `lab` (Claude Code runs as this user, not as root; `lab` gets **no** sudo rights) | |
| L8 | Router web page port (seen from the bench LAN) | the port where the router's page really answers: `80` or `443` | ______ |
| L9 | Router internet (WAN) address, from the router's status page | write it down; also: does the router forward any port to a device on the bench LAN? (yes / no) | ______ / ______ |

If you change L2, change every `10.10.10.` in this file the same way.
L9: if the WAN address starts with `100.64.` to `100.127.` or is itself private (`10.`, `172.16-31.`, `192.168.`),
your provider puts the router behind its own NAT: write it down; Part C then has one optional line (C1, note 3).

---

## 2. Before you start

1. **Keep the monitor and the keyboard at hand** for Parts B and C. A typing error in the network file can cut the web
   page; the console is the way back (section 4).
2. Log in to the web page `https://192.168.20.221:8006`, open **sandbox → Shell**.
3. Copy of the network file, so it can always be put back:
   ```
   cp /etc/network/interfaces /root/interfaces.before-lab
   ```
   **Check:** `ls -l /root/interfaces.before-lab` shows the file.
4. The tool the rules need:
   ```
   which iptables; iptables -V
   ```
   **Check:** a path (e.g. `/usr/sbin/iptables`) and a version line with `(nf_tables)` **[check]**. If "not found":
   ask me before going on.
5. The Proxmox firewall stays **off** in this plan (Datacenter → Firewall → Options → *Firewall*: `No`, the default
   **[check]**). Look, do not change. **Check:** *Firewall* `No`.
6. **Rule for the whole lab:** change `vmbr1` **only in the file** `/etc/network/interfaces`, never in the web page
   (sandbox → System → Network → Edit). Whether the web page keeps the `post-up` lines when it writes the file is not
   known **[check]**.

---

## Part A — the second disk (decision L1)

**Recommendation (Claude, 2026-12-06; Fable agrees): (b), wipe it and put the lab on it**, only if nothing on the NTFS
partition is needed.
- Faster: the lab works on the NVMe, quicker than the SATA disk `sda` that holds the system.
- Separate from the system: a container that fills its disk, or a reinstall of Proxmox on `sda`, does not touch the other.
- One disk failing: the backup of `lab1` goes to `local` on `sda` (step D8); a dead disk then loses either the lab or
  its backup, never both. (The snapshot `clean` is on the same disk as the container: it is not a backup.)
- About 230 GB more room for the lab.
- Note: the container settings live on `sda` (`/etc/pve`). After a reinstall of Proxmox, the lab disk on the NVMe is
  still there, but the container is made usable again by restoring the D8 backup.

### A0. Look at the NTFS partition first (read only, 1 minute, nothing is changed)

```
mkdir -p /mnt/old && mount -t ntfs3 -o ro /dev/nvme0n1p1 /mnt/old && ls /mnt/old; umount /mnt/old
```
- A list of folders = you see what is on it; decide from that.
- The mount refuses (Windows was hibernated, or the disk is encrypted) = it was a Windows system disk; decide from that.
- `unknown filesystem type 'ntfs3'` **[check]** that `ntfs3` is in the Proxmox kernel: tell me; do not force it.

### A (a): keep it

Nothing to do. Proxmox does not use the disk; the NTFS data stay. Go to Part B.

### A (b): wipe it and add it as storage

This **destroys everything on `nvme0n1`**. Only if you are sure nothing on it is needed.

1. **sandbox → Disks**. Select the line `/dev/nvme0n1` (Usage *partitions*). Make sure it is **not** `/dev/sda`.
2. Press **Wipe Disk** → confirm. **Check:** the *Usage* column of `/dev/nvme0n1` becomes *No*.
3. **sandbox → Disks → LVM-Thin → Create: Thinpool**. Disk `/dev/nvme0n1`, Name `nvmethin`, *Add Storage* ticked → **Create**.
   **[check]** the window and field names.
4. **Check** in the Shell:
   ```
   pvesm status
   lsblk -o NAME,SIZE,TYPE,MOUNTPOINT /dev/nvme0n1
   ```
   `pvesm status` shows a third line `nvmethin  lvmthin  active` of about 230 GiB; `local` and `local-lvm` unchanged.

---

## Part B — internal network `vmbr1` with NAT (Fable step 2)

### B1. Add the bridge to the network file

1. Open the file:
   ```
   nano /etc/network/interfaces
   ```
2. Go to the **end** of the file (arrow keys). Add an empty line, then exactly these lines (indentation = 8 spaces or a
   tab; each `post-up` / `post-down` is **one** line, no Enter inside it):
   ```
   auto vmbr1
   iface vmbr1 inet static
           address 10.10.10.1/24
           bridge-ports none
           bridge-stp off
           bridge-fd 0
           post-up   iptables -t nat -C POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
           post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
           post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
   ```
   What each line does: `bridge-ports none` = no network card (internal only); `MASQUERADE` = lab packets leave with
   the host's address 192.168.20.221 (the `-C ... ||` part adds the rule only if it is not there yet, so it is never
   added twice); `ip_forward` = the host passes packets between `vmbr1` and `vmbr0`.
   (This is the "Masquerading (NAT) with iptables" case of the Proxmox network manual **[check]**.)
3. Save: `Ctrl+O`, `Enter`; leave: `Ctrl+X`.
4. **Do not touch** the `vmbr0` block above it.

### B2. Apply

```
ifreload -a
```
**Check** (no line of output from `ifreload` is expected; an error line → section 4):
```
ip -br a show vmbr1
cat /proc/sys/net/ipv4/ip_forward
iptables -t nat -S POSTROUTING
```
- `vmbr1` with `10.10.10.1/24` (state `UNKNOWN` or `DOWN` is normal while no container is on it **[check]**).
- `ip_forward` = `1`.
- one line `-A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE`.
- The web page still works (you are still in it).

In the web page **sandbox → System → Network** now also shows `vmbr1` (Linux Bridge, 10.10.10.1/24, no ports). Look,
do not edit it there (section 2, point 6).

### B3. Download the Debian 13 container template

```
pveam update
pveam available --section system | grep debian-13
```
**Check:** at least one line like `system  debian-13-standard_13.x-y_amd64.tar.zst` **[check]** the exact name.
Take the name from **your** screen (the newest one) and download it:
```
pveam download local debian-13-standard_<the rest of the name from your screen>
```
**Check:**
```
pveam list local
```
shows `local:vztmpl/debian-13-standard_...tar.zst`. Write the full name here: ______________________

In the commands below, `<TEMPLATE>` means that full `local:vztmpl/...` name.

### B4. Create the test container `nettest`

```
pct create 900 <TEMPLATE> --hostname nettest --unprivileged 1 --features nesting=1 \
  --cores 1 --memory 512 --swap 0 --rootfs local-lvm:4 \
  --net0 name=eth0,bridge=vmbr1,ip=10.10.10.90/24,gw=10.10.10.1 \
  --nameserver 1.1.1.1 --onboot 0
pct start 900
```
(`\` at a line end = the command continues on the next line; you can also type it as one line without the `\`.)
**Check:** `pct list` shows `900  running  nettest`.

### B5. Check: the lab reaches the internet

Enter the container (the prompt changes to `root@nettest`):
```
pct enter 900
```
Inside:
```
ip -br a
cat /etc/resolv.conf
apt-get update
```
**Expected:**
- `eth0` `UP` `10.10.10.90/24`.
- `nameserver 1.1.1.1`.
- `apt-get update` ends with `Reading package lists... Done`, no `Err:` lines. (This proves NAT and DNS together.)

Leave the container: `exit`.

### B6. Check: what the lab can reach **before** the rules (the "before" picture)

1. On the host (`root@sandbox`), with `nettest` running:
   ```
   ip -br a show vmbr1
   ping -c 2 10.10.10.90
   ```
   Write down the `fe80::...` address shown on `vmbr1`, without the `/64` (example `fe80::a1b2:c3ff:fed4:e5f6`).
   This is the host's IPv6 address on the lab side. `ping`: `0% packet loss` (the host reaches the lab).
   If `vmbr1` shows **no** `fe80::` address: write "none" and leave out target 7 below.
2. Enter the container: `pct enter 900`. Inside, set the targets (replace `<L8>` by the router port of L8 and
   `<FE80>` by the address of point 1), then run the test. Each line prints OPEN or CLOSED:
   ```
   T="192.168.20.222/22 192.168.20.221/8006 192.168.20.221/22 10.10.10.1/8006 10.10.10.1/22 192.168.20.1/<L8> <FE80>%eth0/8006"
   for t in $T; do timeout 4 bash -c "</dev/tcp/${t%/*}/${t##*/}" 2>/dev/null && echo "$t OPEN" || echo "$t CLOSED"; done
   ```
   The 7 targets: f22 ssh; host web page and ssh by the LAN address; host web page and ssh by the lab address; the
   router's page; the host's web page over IPv6 **[check]** that `bash` takes the `%eth0` form.
3. Only if L9 says the router forwards ports to the bench LAN: add the WAN address with that port, and with `<L8>`,
   as two more targets (`<WAN>/<port>`), same command.
4. `exit`.

**Expected now: every target `OPEN`.** This shows what Part C must close. A target that is already `CLOSED` here is
not a fault; write it down: its result in C3 will be **NOT TESTED**.

**Part B PASS** = B2 checks, B5 `apt-get update` without `Err:`, B6 written down.

---

## Part C — isolation rules (Fable step 3)

### C0. Stop the test container

```
pct stop 900
```
(Changing the bridge while a container is on it can leave the container without network **[check]**; it is started
again in C3.)

### C1. Replace the `vmbr1` block with the full block

```
nano /etc/network/interfaces
```
**Delete** the whole `vmbr1` block of B1 (from `auto vmbr1` to its last `post-down` line) and type this block in its
place. Each `post-up` / `post-down` is **one** line (no Enter inside it; in `nano` long lines run off the screen,
that is fine):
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
What the lines do:
- `disable_ipv6` on `vmbr1`: the host has no IPv6 address on the lab side, so the lab cannot reach the web page or
  ssh over IPv6. Containers still pass frames to each other through the bridge.
- `FORWARD ... -d <private range> -j DROP`: a packet from the lab (`-i vmbr1`) to any private network is dropped
  before NAT. With L3 = "only the bench LAN", keep only one FORWARD line with `-d 192.168.20.0/24` (and its
  `post-down` twin).
- `INPUT -i vmbr1 -j DROP`: nothing from the lab reaches the host itself (any port, any of its addresses).
- `INPUT ... ESTABLISHED,RELATED -j ACCEPT`: only **answers** to connections the host opened into the lab pass (ping
  from the host, the ssh tunnel of the next step). It must stay **below** the DROP line in the file: each `-I` puts its
  rule on top, so the line written later ends up first.
- The `-C ... ||` part of each `post-up` adds the rule only if it is not there yet: a later `ifreload -a` (also the web
  page's "Apply Configuration" **[check]**) never adds a rule twice.
- `ip_forward` is the last line: if a line before it fails at boot and the rest is not run **[check]**, the host does
  not route the lab at all (closed, not open).
- Traffic from the lab to the internet is not touched; NAT still works.

Notes:
1. Containers on `vmbr1` talk to each other through the bridge; whether that traffic also passes the FORWARD lines
   depends on one setting, checked in C2.
2. The router's internet (WAN) address is not private, so these lines do not drop it. If B6 point 3 showed an OPEN
   target on it, C3 will show whether it is still OPEN (section 5).
3. Optional (L9 = provider NAT, WAN address in `100.64.` to `100.127.`): add the same pair of lines with
   `-d 100.64.0.0/10` (one `post-up` like the others, one `post-down`).

Save and leave (`Ctrl+O`, `Enter`, `Ctrl+X`).

### C2. Apply and look at the rules

```
ifreload -a
```
**Check:**
```
iptables -S FORWARD | grep vmbr1
iptables -S INPUT | grep vmbr1
iptables -t nat -S POSTROUTING | grep 10.10.10
cat /proc/sys/net/ipv6/conf/vmbr1/disable_ipv6
sysctl net.bridge.bridge-nf-call-iptables
```
- three FORWARD lines (or one with L3 = bench LAN only), **each once**;
- two INPUT lines, each once, the ESTABLISHED line **above** the DROP line:
  `-A INPUT -i vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT` then `-A INPUT -i vmbr1 -j DROP`;
- the MASQUERADE line, once;
- `disable_ipv6` = `1`;
- `bridge-nf-call-iptables`: `0` or "unknown key" = containers talk to each other freely (note 1); `1` = write it down
  and tell me (not needed for Parts A-D).
If a line shows twice, or the INPUT order is the other way round: tell me before going on.

### C3. Check: the "after" picture

1. `pct start 900`. On the host:
   ```
   ip -br a show vmbr1
   ping -c 2 10.10.10.90
   ```
   `vmbr1` with `10.10.10.1/24` and **no** `fe80::` address; ping `0% packet loss` (answers to the host still pass).
2. `pct enter 900`. Inside, the same targets as B6 (same `T=` line, same extra WAN targets if any), then the internet:
   ```
   T="...the same line as in B6..."
   for t in $T; do timeout 4 bash -c "</dev/tcp/${t%/*}/${t##*/}" 2>/dev/null && echo "$t OPEN" || echo "$t CLOSED"; done
   apt-get update
   ```
   **Expected:** every target `CLOSED`; `apt-get update` still ends without `Err:`. `exit`.
   Verdict per target: OPEN in B6 and CLOSED now = PASS; CLOSED in B6 = NOT TESTED; OPEN now = FAIL (stop, tell me).

### C4. Check: the bench is not affected

From the host Shell (not inside a container):
```
ping -c 2 192.168.20.1
ping -c 2 1.1.1.1
```
Both `0% packet loss`. And the web page still works from your PC.

### C5. Check: the rules survive a reboot

1. Web page → **Reboot** (top right) → Yes. Wait up to 3 minutes, log in.
2. Shell: the five commands of C2. **Expected:** the same result as C2.
3. `pct start 900`, then repeat C3. **Expected:** the same result as C3.

**Part C PASS** = C2-C5 as expected.

After Part C: stop the test container, keep it for later re-checks (it uses no RAM when stopped):
```
pct stop 900
```

---

## Part D — container `lab1` with Claude Code (Fable step 4)

### D1. Create and start `lab1`

```
pct create 101 <TEMPLATE> --hostname lab1 --unprivileged 1 --features nesting=1 \
  --cores 2 --memory 4096 --swap 512 --rootfs local-lvm:16 \
  --net0 name=eth0,bridge=vmbr1,ip=10.10.10.10/24,gw=10.10.10.1 \
  --nameserver 1.1.1.1 --onboot 1
pct start 101
```
(With L1 = b and the lab on the second disk: `--rootfs nvmethin:16` instead of `local-lvm:16`.)
**Check:** `pct list` shows `101  running  lab1`.

### D2. Base packages and the user `lab`

```
pct enter 101
```
Inside (`root@lab1`):
```
apt-get update && apt-get -y full-upgrade
apt-get -y install curl ca-certificates git less nano
adduser lab
```
`adduser` asks for a password for `lab` twice (choose one and write it down; only for this container), then for a
name and other details: press `Enter` at each, then `Y`.
`lab` gets **no** sudo rights: Claude in the lab cannot become root. Root work in the lab later (example: the system
packages Playwright needs in Fable step 5) is done by you, through `pct enter 101`, as root.
**Check:**
```
id lab
curl -sI https://www.debian.org | head -1
```
`uid=1000(lab) ...` (no `sudo` in the groups) and a line `HTTP/2 200` (or `HTTP/1.1 200`, or a `301` / `302`: any
answer = internet works).

### D3. Install Claude Code (as `lab`)

```
su - lab
```
(The prompt is `lab@lab1`.) Install with the native installer **[check]** the command on the official Claude Code setup
page before you type it (`docs.claude.com`, "Set up Claude Code"); as far as I know it is:
```
curl -fsSL https://claude.ai/install.sh | bash
```
When it ends it may say to add `~/.local/bin` to the PATH **[check]**; if so:
```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
**Check:**
```
claude --version
```
prints a version number.

### D4. Log in (the container has no browser)

The login URL is long and wraps over several lines; copying it from the web Shell can cut it or add breaks (as the
paste problem in P3). **Better way:** from a terminal on your PC:
```
ssh root@192.168.20.221
pct enter 101
su - lab
claude
```
(The web Shell works too; then select the whole URL carefully.)
1. It asks for the theme, then the login way: choose the login with your **Claude account** (subscription) **[check]**
   the wording.
2. It prints a **long URL**. Copy it to your PC browser.
3. In the browser: sign in, approve. The page shows a **code**. Paste or type the code into the `claude` prompt, Enter.
4. It asks whether you trust the folder: you are in `/home/lab`, answer yes.

**Check:** the Claude Code prompt appears; type `/status` and Enter: it shows your account and the model. Type
`/exit` to leave.

### D5. Lab settings: connectors off, prompts on, nothing stored

Still as `lab`:
```
cat ~/.claude/settings.json 2>/dev/null || echo "no settings file"
```
- If it says `no settings file`: switch the claude.ai connectors off (the same setting f22 has):
  ```
  mkdir -p ~/.claude
  echo '{ "disableClaudeAiConnectors": true }' > ~/.claude/settings.json
  cat ~/.claude/settings.json
  ```
- If a file exists: send me its text first; do not change it.

Then look:
```
claude mcp list
ls -la ~/.claude/skills ~/.claude/plugins 2>&1
ls -la ~/.ssh 2>&1
git config --global --list 2>&1
```
Start `claude` once more, type `/mcp`, Enter, then `/exit`.
**Expected:**
- `settings.json` = `{ "disableClaudeAiConnectors": true }`; it has no `"defaultMode"` and no `bypassPermissions`
  (the permission prompts stay on: Fable "leave the permission prompts on in the lab").
- `claude mcp list` and `/mcp`: no servers and no claude.ai entries **[check]** the wording.
- skills / plugins: write down what is there (the account may send a skill by itself, as on f22); do not remove it.
  It goes into the first journal row.
- `~/.ssh`: "No such file or directory" (no keys in the lab).
- `git config`: empty or an error (no credentials stored).

Leave: `exit` (back to `root@lab1`), `exit` again (back to `root@sandbox`).

### D6. Check: `lab1` is isolated too (before the snapshot, so `clean` is a checked state)

```
pct enter 101
T="...the same line as in B6..."
for t in $T; do timeout 4 bash -c "</dev/tcp/${t%/*}/${t##*/}" 2>/dev/null && echo "$t OPEN" || echo "$t CLOSED"; done
exit
ping -c 2 10.10.10.10
```
**Expected:** every target `CLOSED` (same verdict rule as C3); the host's `ping` to `lab1`: `0% packet loss`.

### D7. Snapshot `clean`

On the host Shell:
```
pct shutdown 101
pct snapshot 101 clean --description "Debian 13 + Claude Code, logged in, connectors off, isolation checked, 2026-12-..."
pct start 101
pct listsnapshot 101
```
(Shut down first, so the snapshot is taken of a quiet container.)
**Check:** `pct listsnapshot 101` shows `clean` (and `current`). In the web page: **101 (lab1) → Snapshots** shows
`clean`.

To go back to it later (everything done after the snapshot is lost):
```
pct shutdown 101; pct rollback 101 clean; pct start 101
```
After a rollback weeks later, `claude` may ask to log in again (the stored login may have expired) **[check]**: this
is normal, not a fault.

### D8. First backup of `lab1` to `local` (on `sda`)

```
vzdump 101 --storage local --mode stop --compress zstd
```
(`local` holds backups by default **[check]**; it has about 61 GB free, P6. `--mode stop` stops `lab1` for the backup
and starts it again.)
**Check:** the command ends with `INFO: Finished Backup of VM 101` **[check]** the wording; in the web page
**101 (lab1) → Backup** lists one file; `pct list` shows `101 running lab1` again.
The snapshot and the backup both hold the Claude login of `lab`: keep backup files on `sandbox`, do not copy them out.

**Part D PASS** = D1-D8 as expected.

---

## 3. The PASS list (mark each; give me the results as you did for the install)

| # | Check | Expected | PASS |
|---|---|---|---|
| A0 | look at the NTFS partition | what is on it (or "refuses"), written down | ☐ |
| A | second disk | (a) unchanged, or (b) `nvmethin lvmthin active` | ☐ |
| B2 | `vmbr1`, ip_forward, NAT line | 10.10.10.1/24; `1`; one MASQUERADE line | ☐ |
| B5 | nettest internet | `apt-get update` without `Err:` | ☐ |
| B6 | "before" picture | host ping to 10.10.10.90 OK; `fe80::` on `vmbr1` written down; 7 targets (+ WAN targets if any) OPEN, any CLOSED written down | ☐ |
| C2 | rules in place | FORWARD lines, 2 INPUT lines (ESTABLISHED above DROP), NAT line, each once; `disable_ipv6` = 1; `bridge-nf-call-iptables` written down | ☐ |
| C3 | "after" picture | no `fe80::` on `vmbr1`; host ping to the lab OK; every target CLOSED (CLOSED in B6 = NOT TESTED); `apt-get update` still OK | ☐ |
| C4 | host still on the bench | ping router and 1.1.1.1 OK, web page OK | ☐ |
| C5 | after a host reboot | same as C2 and C3 | ☐ |
| D1 | lab1 running | `101 running lab1` | ☐ |
| D2 | user `lab`, internet | `uid=1000(lab)`, no sudo, HTTP answer | ☐ |
| D3 | Claude Code | `claude --version` | ☐ |
| D4 | login | `/status` shows the account | ☐ |
| D5 | lab settings | `disableClaudeAiConnectors: true`; no MCP servers, no claude.ai entries; no bypass; skills/plugins written down; no keys; no git credentials | ☐ |
| D6 | lab1 isolated | every target CLOSED; host ping to lab1 OK | ☐ |
| D7 | snapshot | `clean` listed | ☐ |
| D8 | backup | one backup of 101 on `local` listed | ☐ |

---

## 4. When something goes wrong

| Symptom | What to do |
|---|---|
| After `ifreload -a` the web page does not answer | At the **console** (monitor + keyboard), log in as root: `cp /root/interfaces.before-lab /etc/network/interfaces` then `ifreload -a`. The web page comes back. Then tell me the error line `ifreload` printed. |
| `ifreload -a` prints an error | Do nothing else; copy the line to me. Usually a typing error in the new lines (often an Enter inside a long `post-up` line). |
| A0: the mount refuses | Write down the message; it tells what the disk was. Decide L1 from it; nothing was changed. |
| `pveam available` lists no `debian-13` | Run `pveam update` again; then `pveam available --section system` and send me the list. |
| `pct create` fails | Copy the last line to me (often the template name or the storage name). |
| B5: `apt-get update` shows `Temporary failure resolving` | DNS: inside the container `cat /etc/resolv.conf` must show `nameserver 1.1.1.1`. Then try `timeout 4 bash -c "</dev/tcp/1.1.1.1/53" && echo OK`. Send me both. |
| B5: `apt-get update` hangs / `Could not connect` | NAT: on the host `cat /proc/sys/net/ipv4/ip_forward` (must be 1) and `iptables -t nat -S POSTROUTING`. Send me both. |
| B6 / C3: the `fe80::` target gives an error instead of OPEN / CLOSED | `bash` may not take the `%eth0` form **[check]**: tell me; we test it another way. |
| C3: everything CLOSED **and** `apt-get update` fails | `nettest` probably has no network (not the rules): inside it `ip -br a`; on the host `pct stop 900; pct start 900`, repeat C3. Send me both outputs if it stays. |
| C3: something still `OPEN` | On the host `iptables -S FORWARD; iptables -S INPUT; ip -br a show vmbr1`. Send me the output. Do not go to Part D. |
| C3: host `ping 10.10.10.90` fails | On the host `iptables -S INPUT`: the ESTABLISHED line must be above the DROP line. Send me the output. |
| C3: `apt-get update` fails, targets CLOSED, `nettest` has its address | The rules block too much: send me `iptables -S FORWARD` and the `vmbr1` block (`grep -A25 "iface vmbr1" /etc/network/interfaces`). |
| D3: `claude: command not found` | `ls ~/.local/bin`; then the PATH lines of D3; `source ~/.bashrc`. |
| D4: the login URL does not work / code refused | Start `claude` again and take a fresh URL (each one is used once **[check]**); use the ssh way of D4 for copying. |
| D8: `vzdump` says the storage does not allow backups | Datacenter → Storage → `local` → Edit → *Content*: tick *VZDump backup file* **[check]**, OK; run D8 again. |

To take the whole lab network away again (back to the state after the install check):
```
pct stop 101; pct stop 900
cp /root/interfaces.before-lab /etc/network/interfaces
ifreload -a
```
(Check with `iptables -S FORWARD; iptables -S INPUT; iptables -t nat -S POSTROUTING`: no `vmbr1` / `10.10.10` lines.
If some stay: tell me; a reboot also clears them, since the file no longer adds them.)
The containers stay on disk; `pct destroy 900` / `pct destroy 101` removes them for good.

---

## 5. Limits (what this plan does not do) and keeping it checked

- The host's web page and ssh stay reachable from the whole bench LAN (as after the install). Closing them to only
  your PC and f22 = the Proxmox firewall on the host: a later step, your decision. Turning on the Proxmox firewall
  later also needs extra lines of the same manual section for that case **[check]**: ask me then.
- The lab can reach **any** public internet address, including public services of yours (claude.ai, GitHub, your
  external MQTT broker by its public name). Isolation here = away from your local networks, not from the internet.
- **The router's own internet (WAN) address** is not private, so the rules do not drop it. If the router answers on it
  (its page) or forwards a port to a device on the bench LAN (NAT loopback) **[check: depends on the router]**, the lab
  could reach the bench that way. B6 point 3 and C3 test it when L9 says "forwards: yes". If such a target is OPEN in
  C3: either switch off NAT loopback / that forward in the router, or (only with a fixed WAN address) one more
  FORWARD pair `-d <WAN address>`. Your decision; tell me.
- IPv6: the host has no IPv6 address on `vmbr1` (C1); the lab has no IPv6 way out (no router advertisements on
  `vmbr1`) **[check]**: inside a container `ip -6 a` shows only `fe80::` lines; containers can reach each other over
  them, not the host.
- **Keep it checked:** after every Proxmox update, every change of the network, and before turning on the Proxmox
  firewall: `pct start 900`, the commands of C2 and the test of C3, `pct stop 900` (about 2 minutes). (Fable part 2,
  Limit 2.)
- Nothing of Zax goes into the lab (no keys, no repos, no units): Fable part 2.
- Next after Part D: Fable part 2 step 5 (Playwright + headless Chromium in `lab1`; the owner watches through an ssh
  tunnel from his PC to the host, which the ESTABLISHED line allows), each feature with a journal row and a snapshot.

## Not checked

Everything marked **[check]**: field names of the Proxmox 9.3 windows, the template file name, the exact text of
`iptables -V`, the behaviour of `ifreload -a` and of the web page's "Apply Configuration" with `post-up` lines, whether
a bridge change leaves a running container without network, whether `bash` takes `fe80::...%eth0` in `/dev/tcp`, the
`ntfs3` driver in the Proxmox kernel, the Claude Code installer command, its login screens and the output of
`claude mcp list` / `/mcp`, whether a stored login survives a rollback, the `vzdump` messages, the router's behaviour
on its WAN address. Nothing in this file was run on `sandbox`.

## Changes against v1 (from the Fable review; finding numbers in brackets)

1. Part C: full `vmbr1` block replaces the B1 block (one block, no lines added in the middle): `disable_ipv6` on `vmbr1` (1),
   ESTABLISHED/RELATED accept above the INPUT drop (2), every `post-up` adds its rule only if missing (6), `ip_forward`
   last (6). B1 already uses the "only if missing" form for the NAT line.
2. B6 and C3 use the same targets (7: + host ssh by LAN address, router page on the L8 port, host page over IPv6), a
   CLOSED counts only after an OPEN (3); host ping into the lab before and after (2); the `fe80::` address on `vmbr1`
   written down in B6 and gone in C3 (1).
3. C0: `nettest` stopped before the bridge changes, started in C3 (4); C2 uses `ifreload -a` (6).
4. Router WAN address: decision L9, optional WAN targets in B6/C3, section 5 text (5); optional `100.64.0.0/10` (16).
5. C2 also reads `bridge-nf-call-iptables` (14). Section 2 point 6: edit `vmbr1` in the file only (6).
6. D5: `disableClaudeAiConnectors: true` written before the snapshot, `/mcp` looked at, synced skills/plugins written down (7).
7. D8 new: backup of `lab1` to `local` (8); Part A text: the snapshot is not a backup, `/etc/pve` on `sda`.
8. A0 new: read-only look at the NTFS partition before the wipe (9).
9. Isolation check of `lab1` before the snapshot (old D7 -> new D6, snapshot -> D7), note on the login after a rollback (11).
10. D4: login over ssh from the PC as the better way to copy the URL (12).
11. D2: plain `adduser lab`, no `sudo` package, `lab` has no sudo rights, root work by the owner (13).
12. Section 5: re-check after updates / network changes / firewall (15); the ssh tunnel of the next step named.
13. Name `nvmethin` everywhere (10; already fixed in v1 before the review).
