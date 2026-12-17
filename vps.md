# Logos node on a rented server: 15 steps

Follow in order. Each step has a command to paste and what you should see back. If you see
something else, check [reference.md](reference.md).

**Everything from Step 2 onward runs on the server, logged in as `root`.**

Versions in this guide: `blockchain_module` **0.4.4** and `logosctl` **0.4.0**, the same pair
as the official guide, running on my server since 17 December 2026. 0.4.4 is node release
0.4.2 plus one fix, for a memory leak in Blend, so what this guide says about 0.4.2 and 0.4.3
holds for 0.4.4 too ([what changes](reference.md#updates)).

**The testnet moved to new rules (era 1) on 7 December 2026 at 15:10 UTC.** Nodes still on
0.3.x no longer follow it. Still running 0.3.x? Go to [Step 15](#updating-from-03x).

How I got here: I installed my node on a Windows PC, then moved it, keys and chain data
included, to a server where it runs under systemd. These steps follow what runs on that
server. The `logos` shortcut and the start script are tidied versions of the commands and the
script I use there.

---

## Step 1: Rent the server

No commands. When ordering, make sure you get:

- **2+ cores whose CPU has ADX.** Any AMD Zen or Intel Broadwell or newer has it, but some
  providers show a generic CPU model (`kvm64`, `qemu64`) that hides it, and then the node
  crashes on start. Step 5 checks it before you install anything
- **4+ GB RAM**: the node uses 1 to 4 GB once synced. On 0.4.0 its first sync needed about
  **8 GB**, RAM and swap together; 0.4.2 and later should need far less, but I have not
  synced from scratch on them, so Step 2 still adds 8 GB of swap ([why](reference.md#memory))
- **25+ GB on an SSD or NVMe disk.** The chain data is a few GB and the swap takes 8
  ([disk writes](reference.md#disk-writes))
- **Ubuntu 24.04** (or newer). Not 22.04: its system library is too old for the node
- **A public IPv4 address** and **root access over SSH**

**Which provider?** Mine runs on a **Contabo** VPS, next to an Octra validator on the same
machine. Any provider that meets the list above works.

If the provider offers its own cloud firewall, **leave it off**. You set up the firewall on
the machine itself in Step 4, and running both makes problems twice as hard to find.

---

## Step 2: Log in, update and add swap

```bash
ssh root@YOUR_SERVER_IP
```

```bash
apt-get update && apt-get upgrade -y && reboot
```

Wait a minute, then log back in.

Add 8 GB of swap. On 0.4.0 the first sync needed about 8 GB, and without swap the system
would have killed the node. 0.4.2 and later should stay far below that, but I keep the
swap as a margin ([why](reference.md#memory)):

```bash
fallocate -l 8G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
swapon --show
```

**You should see:** a line starting with `/swapfile file 8G`.

> **On Windows?** In PowerShell, always put **double quotes outside, single quotes inside**
> for remote commands. Otherwise the quotes get eaten and you get confusing errors. See
> [reference.md](reference.md#windows-powershell-quoting).

---

## Step 3: Lock down SSH

**On your own computer**, make a key and copy it up:

```bash
ssh-keygen -t ed25519 -C "logos node"
```

```bash
ssh-copy-id root@YOUR_SERVER_IP
```

Windows has no `ssh-copy-id`. In PowerShell, use this instead:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh root@YOUR_SERVER_IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**Open a second terminal and check the key login works. Keep both open.**

Now **on the server**, turn off password logins:

```bash
cat > /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
PasswordAuthentication no
PermitRootLogin prohibit-password
KbdInteractiveAuthentication no
EOF
```

```bash
sshd -T | grep -iE '^(passwordauthentication|permitrootlogin)'
```

**You should see:**

```
permitrootlogin without-password
passwordauthentication no
```

(`without-password` is OpenSSH's other name for `prohibit-password`.)

**If it still says `yes`, do not reload: see [reference.md](reference.md#ssh-hardening-does-nothing).**

```bash
systemctl reload ssh
```

Open a third terminal and confirm you can still log in. Then close the others.

---

## Step 4: Firewall

```bash
apt-get install -y ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp comment 'ssh'
ufw allow 3000/udp comment 'logos blockchain p2p'
ufw --force enable
ufw status
```

**You should see:** `22/tcp` and `3000/udp` allowed. **`8080` must not be there.**

The official guide opens three more ports, `9000/udp`, `30303/tcp` and `30303/udp`. They
belong to the messaging module, which this guide does not run.

---

## Step 5: Check the CPU and the system

```bash
grep -o adx /proc/cpuinfo | head -1
ldd --version | head -1
```

**You should see:** `adx`, then a line ending in `2.39` or a higher number.

**No `adx`? Stop here.** The node will crash with `signal 4`. Ask the provider for the
`host` CPU model, or pick another server. ([details](reference.md#adx-and-signal-4))

---

## Step 6: Install `logosctl`

`logosctl` is the program that downloads, starts and talks to the node.

```bash
apt-get install -y curl jq tar fuse3
mkdir -p /root/logosctl-download && cd /root/logosctl-download
curl -fL -o logosctl-x86_64-linux.tar.gz \
  https://github.com/logos-co/logos-logoscore-cli/releases/download/0.4.0/logosctl-x86_64-linux.tar.gz
sha256sum --check <<'EOF'
3b466ff4053c0a5fb70d8a7c8dd4b435a6910fe6e5f6e5e9f7e3e14e224d4349  logosctl-x86_64-linux.tar.gz
EOF
tar -xzf logosctl-x86_64-linux.tar.gz
sha256sum --check <<'EOF'
b76445c7677198c1f926ff6e5161b3ab665a12531ed2dd0d5f1c5bc660117de0  logosctl-x86_64.AppImage
EOF
```

**You should see:** `logosctl-x86_64-linux.tar.gz: OK` and `logosctl-x86_64.AppImage: OK`.

**If either says `FAILED`, stop.** The file is not the one the Logos team published.

```bash
install -m755 logosctl-x86_64.AppImage /usr/local/bin/logosctl
cd /root && rm -rf /root/logosctl-download
logosctl --version | head -1
```

**You should see:** `logosctl version 0.4.0`

The checksums are the ones in the official guide; the first one also matches the digest
GitHub shows for the release file, and both matched my download on 7 December.

> **ARM server?** I have only run x86_64. Download `logosctl-aarch64-linux.tar.gz` from the
> same release instead and check it against
> `d2d368390b951cc760347bfef5ad0ded280baec28cf164339c6c3c5cc714d254` (GitHub's digest).
> List it with `tar -tzf` to get the AppImage's name. There is no published checksum for the
> ARM AppImage itself, so skip the second check.

---

## Step 7: Create the `logos` user and the `logos` shortcut

The node runs as its own user, with everything in `/var/lib/logos-node`:

```bash
useradd --system --home /var/lib/logos-node --create-home --shell /usr/sbin/nologin logos
mkdir -p /var/lib/logos-node/.logosctl
chown -R logos:logos /var/lib/logos-node
chmod 700 /var/lib/logos-node/.logosctl
```

Every `logosctl` command has to run as that user, from that folder: the node keeps its chain
data in `./state`, relative to the folder it was started from. This one-time shortcut does
both, so the rest of the guide stays short:

```bash
cat > /usr/local/bin/logos <<'EOF'
#!/bin/sh
cd /var/lib/logos-node || exit 1
exec runuser -u logos -- env HOME=/var/lib/logos-node \
  LOGOSCTL_CONFIG_DIR=/var/lib/logos-node/.logosctl /usr/local/bin/logosctl "$@"
EOF
chmod 755 /usr/local/bin/logos
logos --version | head -1
```

**You should see:** `logosctl version 0.4.0`

From now on you type `logos status` instead of the long form.

---

## Step 8: Install the blockchain module

```bash
printf '{}\n' | logos daemon config set -
logos daemon start --detach
logos catalog refresh
logos package install blockchain_module \
  --version 0.4.4 \
  --root-hash c7f2db8f8ba3e06d4ebb8b48ed0e311663ba94459a4f409c023a89ccc4874241 \
  --yes
```

**The install can take a few minutes and prints nothing while it works.** That is normal.

```bash
logos package ls --type core
jq -r .hashes.root /var/lib/logos-node/.logosctl/modules/blockchain_module/manifest.json
```

**You should see:** a line `blockchain_module   0.4.4   core   user` among a few others,
then `c7f2db8f8ba3e06d4ebb8b48ed0e311663ba94459a4f409c023a89ccc4874241`.

**If the hash is anything else, stop.** `logosctl` does not enforce `--root-hash`, so this
check is the one that counts. The hash is the one the official guide pins, and the official
module catalogue lists the same ([why the check](reference.md#the-root-hash-is-not-checked)).

**Leave the daemon running** for the next step.

---

## Step 9: Make your keys

The node needs a list of peers to start from. These four are the ones in the
[release notes of node 0.4.4](https://github.com/logos-blockchain/logos-blockchain/releases/tag/0.4.4),
the same as for 0.3.x, 0.4.0 and 0.4.2; if a newer release lists others, use those.

```bash
cat > /var/lib/logos-node/peers.json <<'EOF'
{
  "initial_peers": [
    "/ip4/65.109.51.37/udp/3000/quic-v1/p2p/12D3KooWFrouXfmrR4nsLMtE7wu15DoMJ6VtoUtHinREZCvbWHar",
    "/ip4/65.109.51.37/udp/3001/quic-v1/p2p/12D3KooWJRGau8M1rjT7R5e4YYsgdFhsMX35nRDtMwCDjxQkXAHz",
    "/ip4/65.109.51.37/udp/3002/quic-v1/p2p/12D3KooWQXJavMDTRscjauFSgVAB1VLB6Rzpy2uY5SU9Tk7927tb",
    "/ip4/65.109.51.37/udp/50001/quic-v1/p2p/12D3KooWSQc7CcGtvWDPF1yCbBthFnQjprfCVHmfmNDUrSmqQsU1"
  ]
}
EOF
chown logos:logos /var/lib/logos-node/peers.json
```

Now generate your keys and your configuration, lock them down, and stop the daemon:

```bash
logos module load blockchain_module
logos call blockchain_module generate_user_config @peers.json
chmod 600 /var/lib/logos-node/user_config.yaml /var/lib/logos-node/keystore.yaml
logos daemon stop
ls -l /var/lib/logos-node
```

**You should see:** `keystore.yaml` and `user_config.yaml`, both `-rw------- 1 logos logos`.

`keystore.yaml` holds your keys. `user_config.yaml` only lists the peers, plus any setting
you change later.

**Run `generate_user_config` once per node.** A second run refuses while `user_config.yaml`
exists, and it never overwrites `keystore.yaml`. You only get new keys where `keystore.yaml`
is missing, for example on a new machine: that is why Step 10 matters.

(I made my keys on 0.3.2 and have run this step on 0.3.x only. My node reached 0.4.x by
updating, so on 0.4.x this one step is the official guide's, not tested by me.)

---

## Step 10: Back up your keys

```bash
cat /var/lib/logos-node/keystore.yaml
```

Copy **the whole thing** into a password manager. Then close the terminal output.

**Do this before you mine.** The file says it too: do not share your secret keys. Nobody
ever needs this file from you.

`user_config.yaml` is worth keeping next to it (it is not secret). With both files you can
rebuild the node anywhere.

---

## Step 11: Run it under systemd

Two pieces: a service that keeps the daemon running, and a small script that loads and
starts the blockchain module every time the daemon starts. The official guide describes that
script but does not provide one; this is a shortened copy of the one I run.

**1. The start script:**

```bash
cat > /usr/local/bin/logos-node-start <<'EOF'
#!/bin/bash
# Load and start blockchain_module once the logosctl daemon answers.
# Run by logos-node-bootstrap.service after every daemon (re)start.
set -u
DIR=/var/lib/logos-node
API=http://127.0.0.1:8080
lc() { timeout 120 runuser -u logos -- env HOME="$DIR" LOGOSCTL_CONFIG_DIR="$DIR/.logosctl" /usr/local/bin/logosctl "$@"; }
running() { lc daemon status 2>/dev/null | jq -e '.daemon.status == "running"' >/dev/null 2>&1; }
loaded() { lc daemon status 2>/dev/null | jq -e '.modules[] | select(.name == "blockchain_module") | .status == "loaded"' >/dev/null 2>&1; }

cd "$DIR" || exit 1
for f in user_config.yaml keystore.yaml; do
  [ -s "$f" ] || { echo "Missing $DIR/$f: not starting blockchain_module."; exit 1; }
done
# The node syncs its clock over the network; right after boot DNS can take a minute.
for i in $(seq 1 36); do getent hosts pool.ntp.org >/dev/null && break; sleep 5; done
echo "Waiting for the daemon..."
for i in $(seq 1 60); do running && break; sleep 2; done
running || { echo "The daemon is not running after 2 minutes."; exit 1; }
if loaded; then
  echo "blockchain_module already loaded: not starting it again."
else
  echo "Loading and starting blockchain_module..."
  lc module load blockchain_module >/dev/null || { echo "module load failed"; exit 1; }
  # On a synced node the start replays stored blocks first and this call can time out.
  # Not fatal: the API check below decides.
  lc call blockchain_module start "$DIR/user_config.yaml" "" >/dev/null 2>&1
fi
for i in $(seq 1 160); do
  if info=$(curl -sf -m 5 "$API/cryptarchia/info"); then
    echo "blockchain_module is up: $(jq -r '.cryptarchia_info | "state=\(.state) height=\(.height)"' <<<"$info")"
    exit 0
  fi
  sleep 15
done
echo "No answer from the node API after 40 minutes. Log: $DIR/.logosctl/logs/daemon.log"
exit 2
EOF
chmod 755 /usr/local/bin/logos-node-start
```

**2. The two services:**

```bash
cat > /etc/systemd/system/logos-node.service <<'EOF'
[Unit]
Description=Logos node (logosctl daemon)
After=network-online.target
Wants=network-online.target logos-node-bootstrap.service

[Service]
User=logos
Group=logos
# The chain data goes to ./state, relative to this folder.
WorkingDirectory=/var/lib/logos-node
Environment=HOME=/var/lib/logos-node
Environment=LOGOSCTL_CONFIG_DIR=/var/lib/logos-node/.logosctl
ExecStart=/usr/local/bin/logosctl daemon start
ExecStop=/usr/local/bin/logosctl daemon stop
Restart=on-failure
RestartSec=10
TimeoutStopSec=120
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

cat > /etc/systemd/system/logos-node-bootstrap.service <<'EOF'
[Unit]
Description=Load and start blockchain_module in the Logos node
After=logos-node.service
BindsTo=logos-node.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/logos-node-start
TimeoutStartSec=45min
StandardOutput=journal
StandardError=journal
EOF
```

**3. Start it, and have it start at every boot:**

```bash
systemctl daemon-reload
systemctl enable --now logos-node
journalctl -u logos-node-bootstrap -f
```

**You should see, within a minute or two:** `Waiting for the daemon...`, then
`Loading and starting blockchain_module...`, then
`blockchain_module is up: state=Bootstrapping height=...`

Leave the log with **Ctrl+C** (the node keeps running).

Why two services: the module must be started after the daemon is up, and the official guide
warns against doing it from the daemon's own service, where a slow start can get the daemon
killed. `Wants=` in the daemon's service starts the script with the daemon, and `BindsTo=`
stops it with the daemon, so it runs again after every restart, including automatic ones.

---

## Step 12: Wait for `Online`

```bash
curl -s 127.0.0.1:8080/cryptarchia/info | jq
curl -s 127.0.0.1:8080/network/info | jq .n_peers
```

**You should see:** `"state": "Bootstrapping"` with a `height` that climbs quickly, and a
peer count well above zero within a minute.

The first sync happens in two parts:

1. **The download.** On 1 December, on 0.4.0, mine fetched all 124,630 blocks in
   **66 minutes**. Memory climbed the whole time, to about 8 GB at the end, and stayed there
   until the node restarted. From 0.4.2 on, the node keeps only recent states in memory and
   should stay far lower; I have not synced from scratch on it ([why](reference.md#memory)).
2. **Then one hour of waiting.** The height reaches the tip and moves one block at a time,
   and the state still says `Bootstrapping`. That hour is a fixed setting, not a problem.
   ([details](reference.md#the-hour-in-bootstrapping))

**On 0.4.0, with only 4 GB of RAM, it took longer.** Most of that 8 GB then sat in swap, as
on my node, which I hold to 3 GB: there the hour stretched to 2.5 hours, `curl` printed
nothing for long stretches, and the restart after `Online` cost one more hour. If yours
does that, leave it alone; it gets there. ([why](reference.md#memory))

**Avoid restarting the node during this first sync.** Until it has been `Online` once, it
has no final block, so a restart makes it replay every block it already has, with the API
down, before going on. ([details](reference.md#the-hour-in-bootstrapping))

Run the first command again after that hour.

**You should see:** `"state": "Online"` and `"phase": "Following"`.

Prove it survives a reboot. **Do not skip this one:** on 0.4.0 the reboot was also what
gave back the memory the first sync took ([why](reference.md#memory)), and on any version
it proves the node comes back by itself.

```bash
systemctl reboot
```

Wait two minutes, log back in, and run the first command again. It should say `Online`
again: off for less than 20 minutes, the node skips the hour of bootstrapping. A later
reboot of my server, on 0.4.0, was `Online` about 50 seconds after the command. The first
restart after `Online` took one more hour, I think because my node had spent hours
swapping, as above.

---

## Step 13: Get test tokens by mining

**Only once Step 12 says `Online`.** ([why](reference.md#pow_status-hangs-and-everything-after-fails))

The testnet hands out tokens through a small proof-of-work game, not a faucet. Start it:

```bash
logos call blockchain_module pow_start_mining
```

**You should see:** `"success": true`

Two minutes later:

```bash
logos call blockchain_module pow_status | jq -r .result.value | jq
```

**You should see:** `"is_mining": true`, `"is_armed": true`, and under `auto_claim.targets` a
`balance` that is no longer `"0"`.

Each claim pays about 1.9 million units. On one thread of my desktop CPU it made about one
claim a minute, and the default target of **2,000,000,000** took about 16 hours of mining.
**Then it stops by itself.** While it runs it uses one to two cores.

> **Mining does not survive a restart.** If the node restarts before the target is reached,
> run `pow_start_mining` again once it is `Online`.

0.4.x can do that for you. Add this to `/var/lib/logos-node/user_config.yaml`, then restart
it (`systemctl restart logos-node`; on WSL, stop and start it as in local-wsl.md Step 5):

```yaml
pow:
  mining:
    start_on_boot: true
```

If the file already has a `pow:` section, put the lower lines inside it, and if that
already has `mining:`, add only the `start_on_boot` line there. From then on it starts
mining each time it reaches `Online`
([PR #3698](https://github.com/logos-blockchain/logos-blockchain/pull/3698)). I have not
tried it.

> **The figures above are from 0.3.4.** Since the era change on 7 December 2026 each claim
> pays about 19.2 million, ten times more, and the minimum difficulty is one step higher,
> 20 instead of 19 ([PR #4309](https://github.com/logos-blockchain/logos-blockchain/pull/4309)).
> I have not mined on 0.4.x yet.

---

## Step 14: Wait for your first block

Nothing to do for the first days. Your tokens are also your stake: with them the node can be
picked to propose blocks, but only after they have aged in.

The testnet counts in **epochs of 300,000 one-second slots, about 3.5 days.** Tokens count
once they have existed since the start of the previous epoch, so your node can start
proposing **3.5 to 7 days after you mined**. The release notes say about 3.5 hours; that is
wrong for this testnet. ([details](reference.md#epochs-and-your-first-block))

Even then, blocks are rare: with 2 billion units against the testnet's starting stake of
about 25 trillion, the odds give about one block every four or five days. Mine proposed six
in two weeks in November, and four in the five days from 3 to 7 December, so luck swings it
a lot. Check for proposals and rewards with:

```bash
journalctl -u logos-node --since -7d | grep -c 'proposed block'
logos call blockchain_module wallet_get_claimable_vouchers | jq -r .result.value | jq
```

**You should see:** a count (0 for the first days), then `"vouchers": []` until a block of
yours has made it onto the chain.

If `vouchers` is not empty, claim them. Nothing claims them for you on 0.4.x: the automatic
claiming in the `pow` settings is for mining rewards only.

**First, put a little on your `LeaderFunding` key.** Each claim pays its fee from that key,
and a new node has nothing there, so the claim fails with
`Wallet does not have enough funds, available=0`. The official guide does not say so. Move
1 million from your mining key; that pays for a few hundred claims:

```bash
K=/var/lib/logos-node/keystore.yaml
POW=$(sed -n '/^public_keys:/,/^secret_keys:/s/^  PoWClaim: //p' $K)
LF=$(sed -n '/^public_keys:/,/^secret_keys:/s/^  LeaderFunding: //p' $K)
logos call blockchain_module wallet_transfer_funds $POW "json:[\"$POW\"]" $LF str:1000000 ""
```

**You should see:** `"success": true` and a transaction hash. The two `sed` lines read only
the public half of the file. A minute later:

```bash
logos call blockchain_module wallet_get_notes $LF "" | jq -r .result.value | jq '[.notes[].value | tonumber] | add'
```

**You should see:** `1000000` (mine after 24 seconds). Then claim, once per voucher:

```bash
logos call blockchain_module leader_claim
```

**You should see:** `"success": true` and a transaction hash. Right after a claim, the next
one can fail with the same `available=0`: the key's only note is tied up in the first claim
until that is in a block. Wait a minute and run it again. My four took three minutes.

`No claimable voucher found` means there is nothing to claim yet; try again later.

> **On 0.3.4, proposed blocks rarely made it onto the chain.** My node proposed six between
> 5 and 19 November and none of them stayed. Two bugs that may explain some of these are
> fixed from 0.3.6, and the wrongly rejected blocks behind another loss are no longer kept
> out for hours from 0.3.7. **On 0.4.0 all four of my proposals from 3 to 7 December are on
> the chain**, and the four vouchers paid 53,787 in all, for about 18,700 in claim fees.
> ([details](reference.md#blocks-that-never-make-it))

---

## Step 15: Keep it updated

**Check for a new release every week or so** on the
[releases page](https://github.com/logos-blockchain/logos-blockchain/releases). Pre-releases
marked for internal devnet testing are not for this testnet.

To update, take the new version number and its root hash from the install step of the
[official guide](https://docs.logos.co/run-a-node). When the guide lags behind the release,
as it did for 0.4.2, see [where else to get the hash](reference.md#the-root-hash-is-not-checked).
Then:

```bash
systemctl stop logos-node
logos daemon start --detach
logos catalog refresh
logos package install blockchain_module --version NEW_VERSION --root-hash NEW_ROOT_HASH --yes
logos package ls --type core
jq -r .hashes.root /var/lib/logos-node/.logosctl/modules/blockchain_module/manifest.json
```

**You should see:** `blockchain_module` with the new version, then the new root hash. **If
the hash is anything else, stop**, and do not start the node
([why](reference.md#the-root-hash-is-not-checked)). Then:

```bash
logos daemon stop
systemctl start logos-node
```

Once it answers again, `logos call blockchain_module version` prints the new version.

**Never run `generate_user_config` again for an update.** The new version reads your
existing files; 0.3.4 even rewrote mine into its new format and kept a `.bak` copy, while
0.4.0, 0.4.2, 0.4.3 and 0.4.4 left mine as they were.

Then check it as in Step 12. If the update tells you to start from an empty state (a new
genesis), see [reference.md](reference.md#updates).

My update from 0.4.0 to 0.4.2 on 7 December followed exactly these lines: the install took
28 seconds, and the node was `Online` and following the chain again **83 seconds after the
stop**, without the hour of bootstrapping. The update to 0.4.3 on 13 December took
**145 seconds**, 87 of them installing, and the one to 0.4.4 on 17 December **233 seconds**,
161 of them installing.

**To update `logosctl` too**, do it in the same stop: after `systemctl stop logos-node`,
repeat [Step 6](#step-6-install-logosctl) with the new version and checksums from the
official guide, then go on with `logos daemon start --detach` as above. Keep the old file
first (`cp /usr/local/bin/logosctl /root/logosctl.old`) so you can put it back. That is how
I moved from 0.3.2 to 0.4.0 in the same 83 seconds.

### Updating from 0.3.x

Since 7 December 2026, 15:10 UTC, a 0.3.x node no longer follows the testnet. This is how I
moved my node to 0.4.0 on 1 December 2026; today install **0.4.4** instead, with the same
steps. Keys, configuration and tokens carry over. The chain data does not: 0.4.x keeps it in
a new folder, `state/db-v2`, and **syncs the whole chain again from the start**. On 0.4.0
that needed a lot of memory for a while; 0.4.2 and later should need far less, but I did it
on 0.4.0, so the memory checks below are what I needed then ([why](reference.md#memory)).

**1.** Back up your two files as in Step 10, then check your keys include a mining key:

```bash
grep -c PoWClaim /var/lib/logos-node/keystore.yaml
```

**You should see:** a number above `0` (mine says `2`). **`0`? Stop:** 0.4.x refuses to
start without one ([issue #4319](https://github.com/logos-blockchain/logos-blockchain/issues/4319)).
The issue says keys made before 0.3.2 can lack it. There is no official fix yet; the issue
has a workaround from the operator who reported it, which I have not needed.

**2.** Check the memory: on 0.4.0 the resync needed **about 8 GB** for the node alone, RAM
plus swap.

```bash
free -g
```

**You should see:** the `available` figure on the `Mem` line plus the `free` figure on the
`Swap` line come to at least **10**. If you capped the node's memory
([as I did](reference.md#sharing-a-server-with-another-node)), only the cap counts on the
`Mem` side: with `MemoryMax=3G` the `Swap` free alone must be at least **7**. Mine had 3, so
I added a temporary swap file. It takes 8 GB of disk next to the old and the new chain data,
so check the room first:

```bash
df -h /
```

**You should see:** at least `10G` under `Avail`. Then:

```bash
fallocate -l 8G /swapfile-logos-tmp && chmod 600 /swapfile-logos-tmp
mkswap /swapfile-logos-tmp && swapon /swapfile-logos-tmp
swapon --show
```

**You should see:** `/swapfile-logos-tmp file 8G` next to your usual swap. It is not in
`/etc/fstab`: after a reboot it is no longer used as swap, but the file stays on disk (run
the `swapon` line again if that happens before the node is `Online`). Point 5 below
removes it.

**3.** Stop the node and install 0.4.4:

```bash
systemctl stop logos-node
logos daemon start --detach
logos catalog refresh
logos package install blockchain_module \
  --version 0.4.4 \
  --root-hash c7f2db8f8ba3e06d4ebb8b48ed0e311663ba94459a4f409c023a89ccc4874241 \
  --yes
logos package ls --type core
jq -r .hashes.root /var/lib/logos-node/.logosctl/modules/blockchain_module/manifest.json
```

**You should see:** a line `blockchain_module   0.4.4   core   user`, then
`c7f2db8f8ba3e06d4ebb8b48ed0e311663ba94459a4f409c023a89ccc4874241`. **If the hash is
anything else, stop.** Otherwise hand the node back to systemd:

```bash
logos daemon stop
systemctl start logos-node
```

**4.** Watch it start:

```bash
journalctl -u logos-node-bootstrap -f
```

**You should see:** `blockchain_module is up: state=Bootstrapping height=0`. Height 0 is
right: it starts again from the first block. Then wait as in Step 12. On my server the
download took **66 minutes**, then the hour of waiting stretched to **2.5 hours**, because a
node held under a memory cap spends it swapping
([why](reference.md#memory)): `Online` 3 hours 37 minutes after the start.

**5.** Once it is `Online`, restart it, so it gives back the memory the sync took (on 0.4.0
this mattered; from 0.4.2 on it is a cheap check that it comes back):

```bash
systemctl restart logos-node
journalctl -u logos-node-bootstrap -f
```

**You should see**, within a couple of minutes: `blockchain_module is up: state=...`. It
replays only its last 1,000 blocks (24 seconds on mine) and memory drops to about 1 GB. Mine
still went through one more hour of `Bootstrapping`, I think because the hours of swapping
had kept it from refreshing its state record every minute, so at the restart that record
was more than 20 minutes old ([details](reference.md#the-hour-in-bootstrapping)). It was `Online` again at 17:18 UTC,
5 hours 19 minutes after the first start.

Then remove the temporary swap file, if you made one:

```bash
swapoff /swapfile-logos-tmp && rm /swapfile-logos-tmp
swapon --show
```

**You should see:** only your usual swap. After the restart mine took under a second. If
`swapoff` says `Invalid argument`, the file was no longer in use (you rebooted): run
`rm /swapfile-logos-tmp` on its own.

The old chain data is now dead weight:

```bash
du -sh /var/lib/logos-node/state/*
```

**You should see:** `db` (the old data, 2.8 GB on mine) and `db-v2` (the new one).

0.4.x never opens `db` again, and the only use of it would be going back to 0.3.x, which no
longer follows the chain. Delete it:

```bash
rm -rf /var/lib/logos-node/state/db
du -sh /var/lib/logos-node/state/*
```

**You should see:** only `db-v2`, 1.2 GB on mine.

---

## Everyday commands

```bash
systemctl status logos-node                          # is the daemon up
logos status                                         # daemon and modules
curl -s 127.0.0.1:8080/cryptarchia/info | jq         # state and height
curl -s 127.0.0.1:8080/network/info | jq .n_peers    # peers
logos call blockchain_module pow_status | jq -r .result.value | jq   # balance, only when Online
journalctl -u logos-node -f                          # live log (full of harmless ERROR lines)
systemctl restart logos-node                         # restart
du -sh /var/lib/logos-node                           # disk space
```

**Is it really keeping up?** `Online` is not enough: a node can say it while it is hours
behind. Compare the slot of your newest block with the network's clock (one slot per
second):

```bash
now=$(logos call blockchain_module get_time_info | jq -r .result.value | jq .current_slot)
tip=$(curl -s 127.0.0.1:8080/cryptarchia/info | jq .cryptarchia_info.slot)
echo "behind by $((now - tip)) seconds"
```

**You should see:** a number under a couple of minutes. Blocks come every 30 to 60 seconds
on average, in uneven bursts. If it is hours and keeps growing, see
[reference.md](reference.md#falling-hours-behind).

---

## Something looks wrong?

Go to **[reference.md](reference.md)**: it has a symptom table and the explanation behind
every warning in this guide.
