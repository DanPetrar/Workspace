# Preparing the lab on `sandbox` — step by step (after the install check)

Written 2026-12-06 for the owner's hands, after the install verification PASS P0-P13 (`proxmox-verify-20261206.md`).
It covers the preparation section: **Part A** the second disk (your decision), **Part B** the internal network `vmbr1`
with NAT (Fable part 2, step 2), **Part C** the isolation rules (step 3), **Part D** the container `lab1` with
Claude Code and the snapshot `clean` (step 4), then the PASS list.

How to use it: do the parts in order; each step ends with a **check**. If a check does not give the expected result,
stop there and ask me: give the step number and the exact text on the screen.

Marks: **[check]** = from my knowledge, not looked up today (the owner stopped the web lookup 2026-12-06): compare it with
what you see. Commands are typed in **sandbox → Shell** (web page, you are `root`) unless the step says otherwise.

---

## 0. What you build, in plain words

```
 internet
    |
 router 192.168.20.1 ---- bench LAN 192.168.20.0/24 (f22, workstation, units ...)
    |
 sandbox host  vmbr0 = 192.168.20.221   (web page :8006, ssh :22)
    |   NAT: lab traffic leaves with the host's address
    |   RULES: lab -> any private network = dropped; lab -> host = dropped
 sandbox host  vmbr1 = 10.10.10.1  (internal bridge, no network card)
    |
 lab1 = 10.10.10.10  (container: Debian 13, Claude Code)
 nettest = 10.10.10.90 (small test container, used for the checks, then kept stopped)
```

- The lab reaches **the internet only**. It cannot open anything on 192.168.20.x (bench, router, f22, units), nor on
  the host itself (web page, ssh).
- You reach `lab1` from the host: **sandbox → Shell**, then `pct enter 101`. No port of the lab is open to the LAN.
- The rules live on the host, in one file. A container cannot change them, and every new container on `vmbr1`
  gets them without any setting.

Time: Part A 10 min; Part B 30 min; Part C 20 min; Part D 40 min (most of it is downloads and the login).

---

## 1. Decisions and values (fill in before you start)

| # | What | Proposed | Your value |
|---|---|---|---|
| L1 | Second disk `nvme0n1` (one NTFS partition) | (a) keep it as it is, or (b) wipe it and add it as storage `nvmethin`. **Recommended: (b)**, only if nothing on the NTFS partition is needed (Part A) | ______ |
| L2 | Internal network | `10.10.10.0/24`, host `10.10.10.1` | must not exist anywhere else at your site; if it does, take another, e.g. `10.77.0.0/24` |
| L3 | What the lab may not reach | all private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (covers the bench LAN and any other LAN behind the router) | or only `192.168.20.0/24` (Fable's minimum) |
| L4 | DNS for the lab | `1.1.1.1` (public; no exception towards the router needed) | |
| L5 | Test container | ID `900`, name `nettest`, `10.10.10.90`, 512 MB, 4 GB disk | |
| L6 | Lab container | ID `101`, name `lab1`, `10.10.10.10`, 4 GB RAM, 2 cores, 16 GB disk, on `local-lvm` (or `nvme-thin` if L1 = b) | |
| L7 | User inside `lab1` | `lab` (Claude Code runs as this user, not as root) | |

If you change L2, change every `10.10.10.` in this file the same way.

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

---

## Part A — the second disk (decision L1)

**Recommendation (Claude, 2026-12-06): (b), wipe it and put the lab on it**, only if nothing on the NTFS partition is
needed (Claude cannot see what is on it).
- Faster: the lab works on the NVMe, quicker than the SATA disk `sda` that holds the system.
- Separate from the system: a container that fills its disk, or a reinstall of Proxmox on `sda`, does not touch the other.
- One disk failing: backups of `lab1` go to `local` on `sda` (Datacenter → Backup); a dead disk then loses either the
  lab or its backup, never both.
- About 230 GB more room for the lab.
With (b), `lab1` uses `--rootfs nvmethin:16` in D1.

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
   tab; copy them as they are):
   ```
   auto vmbr1
   iface vmbr1 inet static
           address 10.10.10.1/24
           bridge-ports none
           bridge-stp off
           bridge-fd 0
           post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
           post-up   iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
           post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
   ```
   What each line does: `bridge-ports none` = no network card (internal only); `ip_forward` = the host passes packets
   between `vmbr1` and `vmbr0`; `MASQUERADE` = lab packets leave with the host's address 192.168.20.221.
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

In the web page **sandbox → System → Network** now also shows `vmbr1` (Linux Bridge, 10.10.10.1/24, no ports).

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

### B6. Check: what the lab can reach **before** the rules (the "before" picture)

Still inside `nettest`. This line tries to open a connection and prints OPEN or CLOSED:
```
for t in 192.168.20.222/22 192.168.20.221/8006 10.10.10.1/8006 10.10.10.1/22; do
  timeout 4 bash -c "</dev/tcp/${t%/*}/${t#*/}" 2>/dev/null && echo "$t OPEN" || echo "$t CLOSED"; done
```
(f22 ssh, host web page by its LAN address, host web page and ssh by the lab address.)
**Expected now: all four `OPEN`.** This shows the lab can still reach the bench, which Part C closes. If some are
already CLOSED, write down which; it is not a fault, but tell me.

Leave the container: `exit` (the prompt is `root@sandbox` again).

**Part B PASS** = B2 checks, `apt-get update` without `Err:`, the "before" picture written down.

---

## Part C — isolation rules (Fable step 3)

### C1. Add the rules to the `vmbr1` block

```
nano /etc/network/interfaces
```
In the `vmbr1` block, after the last `post-down` line, add (same indentation):
```
        post-up   iptables -I FORWARD -i vmbr1 -d 10.0.0.0/8 -j DROP
        post-up   iptables -I FORWARD -i vmbr1 -d 172.16.0.0/12 -j DROP
        post-up   iptables -I FORWARD -i vmbr1 -d 192.168.0.0/16 -j DROP
        post-up   iptables -I INPUT -i vmbr1 -j DROP
        post-down iptables -D FORWARD -i vmbr1 -d 10.0.0.0/8 -j DROP
        post-down iptables -D FORWARD -i vmbr1 -d 172.16.0.0/12 -j DROP
        post-down iptables -D FORWARD -i vmbr1 -d 192.168.0.0/16 -j DROP
        post-down iptables -D INPUT -i vmbr1 -j DROP
```
What they do:
- `FORWARD ... -d <private range> -j DROP`: a packet coming from the lab (`-i vmbr1`) towards any private network is
  dropped before NAT. With L3 = "only the bench LAN", keep only one FORWARD line with `-d 192.168.20.0/24` (and its
  `post-down` twin).
- `INPUT -i vmbr1 -j DROP`: nothing from the lab reaches the host itself (web page, ssh, any port, on any of its
  addresses).
- Containers on `vmbr1` still talk to each other: that traffic stays inside the bridge and is not routed.
- Traffic from the lab to the internet is not touched; NAT (Part B) still works.

Save and leave (`Ctrl+O`, `Enter`, `Ctrl+X`).

### C2. Apply

`ifreload -a` applies a changed block by taking it down and up again **[check]**. To be sure the rules go in exactly
once:
```
ifdown vmbr1; ifup vmbr1
```
(`nettest` loses its network for a second; it comes back by itself.)

**Check:**
```
iptables -S FORWARD | grep vmbr1
iptables -S INPUT | grep vmbr1
iptables -t nat -S POSTROUTING | grep 10.10.10
```
- three FORWARD lines (or one with L3 = bench LAN only), **each once**;
- one INPUT line `-A INPUT -i vmbr1 -j DROP`, once;
- the MASQUERADE line, once.
If a line shows twice: run `ifdown vmbr1` and look again (each `-D` takes one away), then `ifup vmbr1`.

### C3. Check: the "after" picture

```
pct enter 900
```
Inside `nettest`, the same test as B6 plus the router:
```
for t in 192.168.20.222/22 192.168.20.221/8006 10.10.10.1/8006 10.10.10.1/22 192.168.20.1/80; do
  timeout 4 bash -c "</dev/tcp/${t%/*}/${t#*/}" 2>/dev/null && echo "$t OPEN" || echo "$t CLOSED"; done
apt-get update
```
**Expected:** all five `CLOSED`; `apt-get update` still ends without `Err:`. `exit`.

### C4. Check: the bench is not affected

From the host Shell (not inside a container):
```
ping -c 2 192.168.20.1
ping -c 2 1.1.1.1
```
Both `0% packet loss`. And the web page still works from your PC.

### C5. Check: the rules survive a reboot

1. Web page → **Reboot** (top right) → Yes. Wait up to 3 minutes, log in.
2. Shell:
   ```
   iptables -S FORWARD | grep vmbr1; iptables -S INPUT | grep vmbr1; iptables -t nat -S POSTROUTING | grep 10.10.10
   ```
   **Expected:** the same lines as C2, each once.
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
apt-get -y install curl ca-certificates git sudo less nano
adduser --gecos "" lab
```
`adduser` asks for a password for `lab` twice: choose one and write it down (only for this container).
**Check:**
```
id lab
curl -sI https://www.debian.org | head -1
```
`uid=1000(lab) ...` and a line `HTTP/2 200` (or `HTTP/1.1 200`, or a `301` / `302`: any answer = internet works).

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

```
claude
```
1. It asks for the theme, then the login way: choose the login with your **Claude account** (subscription) **[check]**
   the wording.
2. It prints a **long URL**. Copy it from the web Shell to your PC browser (if copying from the web Shell does not
   take new text, as in P3: select the URL with the mouse, then Ctrl+Insert, or type it).
3. In the browser: sign in, approve. The page shows a **code**. Paste or type the code into the `claude` prompt, Enter.
4. It asks whether you trust the folder: you are in `/home/lab`, answer yes.

**Check:** the Claude Code prompt appears; type `/status` and Enter: it shows your account and the model. Type
`/exit` to leave.

### D5. Lab settings: no connectors, prompts on

Still as `lab`:
```
claude mcp list
cat ~/.claude/settings.json 2>/dev/null || echo "no settings file"
ls -la ~ ~/.ssh 2>&1 | head -30
git config --global --list 2>&1
```
**Expected:**
- `claude mcp list`: no servers ("No MCP servers configured" **[check]**). If it lists connectors from your claude.ai
  account, write their names down and tell me; we switch them off before the snapshot.
- settings: `no settings file`, or a file **without** `"defaultMode"` and without `bypassPermissions` (the prompts
  stay on: Fable "leave the permission prompts on in the lab").
- `~/.ssh`: "No such file or directory" (no keys in the lab).
- `git config`: empty or an error (no credentials stored).

Leave: `exit` (back to `root@lab1`), `exit` again (back to `root@sandbox`).

### D6. Snapshot `clean`

On the host Shell:
```
pct shutdown 101
pct snapshot 101 clean --description "Debian 13 + Claude Code, logged in, no connectors, 2026-12-..."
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

### D7. Check: `lab1` is isolated too

```
pct enter 101
for t in 192.168.20.222/22 192.168.20.221/8006 10.10.10.1/8006 10.10.10.1/22 192.168.20.1/80; do
  timeout 4 bash -c "</dev/tcp/${t%/*}/${t#*/}" 2>/dev/null && echo "$t OPEN" || echo "$t CLOSED"; done
exit
```
**Expected:** all five `CLOSED`.

**Part D PASS** = D1-D7 as expected.

---

## 3. The PASS list (mark each; give me the results as you did for the install)

| # | Check | Expected | PASS |
|---|---|---|---|
| A | second disk | (a) unchanged, or (b) `nvmethin lvmthin active` | ☐ |
| B2 | `vmbr1`, ip_forward, NAT line | 10.10.10.1/24; `1`; one MASQUERADE line | ☐ |
| B5 | nettest internet | `apt-get update` without `Err:` | ☐ |
| B6 | "before" picture | 4 x OPEN (written down) | ☐ |
| C2 | rules in place | FORWARD + INPUT + NAT lines, each once | ☐ |
| C3 | "after" picture | 5 x CLOSED, `apt-get update` still OK | ☐ |
| C4 | host still on the bench | ping router and 1.1.1.1 OK, web page OK | ☐ |
| C5 | after a host reboot | same lines, same C3 result | ☐ |
| D1 | lab1 running | `101 running lab1` | ☐ |
| D2 | user `lab`, internet | `uid=1000(lab)`, HTTP answer | ☐ |
| D3 | Claude Code | `claude --version` | ☐ |
| D4 | login | `/status` shows the account | ☐ |
| D5 | lab settings | no MCP servers, no bypass, no keys, no git credentials | ☐ |
| D6 | snapshot | `clean` listed | ☐ |
| D7 | lab1 isolated | 5 x CLOSED | ☐ |

---

## 4. When something goes wrong

| Symptom | What to do |
|---|---|
| After `ifreload -a` the web page does not answer | At the **console** (monitor + keyboard), log in as root: `cp /root/interfaces.before-lab /etc/network/interfaces` then `ifreload -a`. The web page comes back. Then tell me the error line `ifreload` printed. |
| `ifreload -a` prints an error | Do nothing else; copy the line to me. Usually a typing error in the new lines. |
| `pveam available` lists no `debian-13` | Run `pveam update` again; then `pveam available --section system` and send me the list. |
| `pct create` fails | Copy the last line to me (often the template name or the storage name). |
| B5: `apt-get update` shows `Temporary failure resolving` | DNS: inside the container `cat /etc/resolv.conf` must show `nameserver 1.1.1.1`. Then try `timeout 4 bash -c "</dev/tcp/1.1.1.1/53" && echo OK`. Send me both. |
| B5: `apt-get update` hangs / `Could not connect` | NAT: on the host `cat /proc/sys/net/ipv4/ip_forward` (must be 1) and `iptables -t nat -S POSTROUTING`. Send me both. |
| C3: something still `OPEN` | On the host `iptables -S FORWARD; iptables -S INPUT`. Send me the output. Do not go to Part D. |
| C3: `apt-get update` fails after Part C | The rules block too much: send me `iptables -S FORWARD` and the `vmbr1` block (`grep -A20 "iface vmbr1" /etc/network/interfaces`). |
| D3: `claude: command not found` | `ls ~/.local/bin`; then the PATH lines of D3; `source ~/.bashrc`. |
| D4: the login URL does not work / code refused | Start `claude` again and take a fresh URL (each one is used once **[check]**). |

To take the whole lab network away again (back to the state after the install check):
```
pct stop 101; pct stop 900
cp /root/interfaces.before-lab /etc/network/interfaces
ifreload -a
```
(The `ifreload` takes `vmbr1` down; its `post-down` lines remove the rules. Check with `iptables -S FORWARD`.)
The containers stay on disk; `pct destroy 900` / `pct destroy 101` removes them for good.

---

## 5. Limits (what this plan does not do)

- The host's web page and ssh stay reachable from the whole bench LAN (as after the install). Closing them to only
  your PC and f22 = the Proxmox firewall on the host: a later step, your decision.
- The lab can reach **any** public internet address, including public services of yours (claude.ai, GitHub, your
  external MQTT broker by its public name). Isolation here = away from your local networks, not from the internet.
- IPv6: the lab gets no IPv6 address (no router advertisements on `vmbr1`), so it has no IPv6 way out **[check]**:
  inside a container `ip -6 a` shows only `fe80::` lines.
- Nothing of Zax goes into the lab (no keys, no repos, no units): Fable part 2.
- Next after Part D: Fable part 2 step 5 (Playwright + headless Chromium in `lab1`), each feature with a journal row
  and a snapshot.

## Not checked

Everything marked **[check]**: field names of the Proxmox 9.3 windows, the template file name, the exact text of
`iptables -V`, whether `ifreload -a` runs `post-down` before `post-up` for a changed block, the Claude Code installer
command and its login screens, the output text of `claude mcp list`. Nothing in this file was run on `sandbox`.
