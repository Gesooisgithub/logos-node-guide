# Reference

Everything that would have cluttered the step-by-step guides: what to do when something
looks wrong, why each warning exists, and where this guide deliberately differs from the
official docs.

You do not need to read this. Come here when something surprises you.

Versions: `blockchain_module` 0.4.4 (node release 0.4.4), `logosctl` 0.4.0, checked on
17 December 2026. Measurements dated before 30 November were taken on 0.3.2 or 0.3.4, those
from 30 November to 7 December on 0.4.0, and later ones on 0.4.2, 0.4.3 or 0.4.4.

---

## Symptom table

| What you see | What it means |
|---|---|
| `Bootstrapping` for an hour with the height already at the tip | Normal. [Details below](#the-hour-in-bootstrapping). |
| Back in `Bootstrapping` for an hour after a restart | It was off for more than 20 minutes. Shorter stops usually skip it; mine once did not, after hours of heavy swapping. [Details below](#the-hour-in-bootstrapping). |
| `RPC call failed` just after a start | Normal for a short while: the node replays its last 1,000 blocks first. The docs say it can take 10 minutes or more; on my server the replay took under 30 seconds, and the API answered again about a minute after the restart. |
| `pow_status` never returns, then every call fails | It was called before `Online`. [Details below](#pow_status-hangs-and-everything-after-fails). |
| The node dies at once with `signal 4` | The CPU has no ADX, or the server hides it. [Details below](#adx-and-signal-4). |
| `No suitable fusermount binary found` | FUSE is missing: `apt-get install -y fuse3`. |
| The node stops itself and the log says `Initial Block Download failed: AllPeersFailed` | None of the four starting peers answered. Check that outgoing UDP is allowed. If the latest release notes list other peers, replace the list under `network: backend: initial_peers:` in `user_config.yaml` (and under `cryptarchia: network: bootstrap: ibd: peers:` if that exists too), then restart it (`systemctl restart logos-node`; on WSL, stop and start it as in local-wsl.md Step 5). Editing `peers.json` changes nothing after vps.md Step 9. |
| `AllPeersFailed` after `Packing error: Serialization` from every starting peer | What my 0.3.4 and 0.3.7 starts got on 30 November, after the network moved to 0.4.0. [Update to 0.4.x](vps.md#updating-from-03x). |
| `AllPeersFailed` after `Failed to request tip: unknown error` from every starting peer | The starting peers could not serve the chain. It happened to me on 30 November, hours after they moved to 0.4.0, and I do not know exactly why; the next day the same start worked. Try again later. |
| `advertises the fork digests {ForkDigest(ea159c69...)}, which no era of this node's schedule has` | Harmless: that peer still runs a 0.4.0 release candidate, which had a different schedule. Your node ignores it. Still a few an hour on 7 December. |
| `Entered era 1: ...` and `Completed the transition into era 1` | Normal: the switch to the new rules at slot 5,100,000, 7 December 2026 at 15:10 UTC. Mine logged them at 15:10:00 and 15:10:30 and kept following the chain. |
| `The state at ./state/./db was written by an earlier release and is not used` | Normal on the first start of 0.4.x after 0.3.x: it syncs again into `state/db-v2`. [Details](vps.md#updating-from-03x). |
| Memory climbs steadily during the first sync | Normal on 0.4.0: mine reached about 8 GB by the end of its resync, most of it in swap. 0.4.2 and later keep it bounded. [Details below](#memory). |
| Thousands of `ERROR` lines in the log | Mostly harmless. [Details below](#the-log-is-full-of-errors). |
| The tip falls hours behind, and the log shows `BatchDeferredProofVerification(InvalidZkSignatures)` | A problem of 0.3.4 in November, made much shorter from 0.3.7. [Details below](#falling-hours-behind). |
| `proposed block` in the log, but no reward | The block lost a fork. [Details below](#blocks-that-never-make-it). |
| Mining stopped by itself | It reached its target: `Every PoW auto-claim target reached its threshold; stopping mining`. |
| `"is_mining": false` after a restart | Mining stops at every restart unless `start_on_boot` is set ([vps.md Step 13](vps.md#step-13-get-test-tokens-by-mining)). Start it again once `Online`. |
| `wallet_get_claimable_vouchers` stays empty for days | Normal: your stake needs up to two epochs, about a week, to count. [Details below](#epochs-and-your-first-block). |
| `leader_claim` gives a transaction hash, but the balance does not grow | After the 0.4.0 resync, `wallet_get_claimable_vouchers` can also list vouchers you already claimed on 0.3.x ([issue #4308](https://github.com/logos-blockchain/logos-blockchain/issues/4308)). Those claims never land. Only vouchers you have not claimed yet pay. |
| `leader_claim` says `Wallet does not have enough funds, available=0` | The claim's fee comes from your `LeaderFunding` key, which starts empty: put a little on it first ([vps.md Step 14](vps.md#step-14-wait-for-your-first-block)). Right after a successful claim it can also mean the key's note is still tied up in that claim: wait a minute. |
| `Process did not terminate gracefully, killing: blockchain_module` when stopping | It happened every time I checked on my server under `logosctl` 0.3.2: 9 and 14 November, 1 and 7 December. It came back fine each time. `logosctl` 0.3.2 gives the module 5 seconds to stop before it kills it; `logosctl` 0.4.0 gives it 12 ([PR #196](https://github.com/logos-co/logos-logoscore-cli/pull/196)). I have not stopped a running node under 0.4.0 yet. |
| `NTP resync moved backwards ... pausing until NTP catches up` | Harmless: the node's slot clock got one second ahead and waits. |
| The node restarted by itself one morning, with no error | Ubuntu's automatic updates restarted it after a system library update (mine on 14 November). It comes back by itself. |
| The disk is busy all the time | 0.3.x wrote about 16 MB/s around the clock; 0.4.0 writes far less. [Details below](#disk-writes). |
| Memory far above the official 1 GB | Normal. [Details below](#memory). |
| On WSL, the daemon crashed during a cold start | [Details below](#cold-start-crash-on-wsl). |
| "File not found" for a file that exists (Windows) | [PowerShell quoting](#windows-powershell-quoting). |

---

## The hour in `Bootstrapping`

A start goes through named phases, and the log prints each one:

1. **Replay.** The node reads back its last 1,000 stored blocks
   (`found 1000 stored blocks to replay`). Seconds on a new node; 24 to 29 seconds on mine.
2. **Initial Block Download** (`entering InitialBlockDownload phase`). It downloads what it
   missed from peers. On a first sync this is the long part.
3. **Prolonged bootstrap period** (`entering ProlongedBootstrapPeriod phase`). The height is
   at the tip, blocks arrive one at a time, and the state still says `Bootstrapping`. This
   lasts **one hour**: it is a setting
   (`cryptarchia.service.bootstrap.prolonged_bootstrap_period: 1h`), not a problem. On my
   0.4.0 resync it stretched to 2.5 hours, because the node was short of memory
   ([below](#memory)).
4. **Following** (`entering Following phase`, then `Chain is online. Starting block
   proposals.`). The state is now `Online`.

**Phase 3 is skipped after a short stop.** A node that was off for less than 20 minutes
(`offline_grace_period.grace_period: 20m`) logs `chain is already not in bootstrapping
state` and goes straight to `Online`: from under a minute to about one and a half minutes on
my server, on 0.3.4, 0.4.0, 0.4.2, 0.4.3 and 0.4.4 (the update to 0.4.2 on 7 December:
`Following` 30 seconds after the start; to 0.4.3 on 13 December: 34 seconds; to 0.4.4 on
17 December: 45 seconds). After 45 minutes off,
mine went back into it; after two hours off, and after five days, it sat through the full
hour again.

It goes by a record the node keeps of its own state and rewrites every minute: on 0.4.x, if
that record is more than 20 minutes old at the start, or says `Bootstrapping`, the node
bootstraps again. How far behind the chain it is plays no part. Once, on 1 December, mine
was off for one minute and still sat through the hour again, I think because hours of heavy
swapping had kept it from updating that record, so it was more than 20 minutes old.

My first sync, in October at 43,000 blocks: download in 11 minutes, `Online` 71 minutes after
the start. After five days off: 16,700 blocks in 12 minutes, `Online` after 72 minutes. The
0.4.0 resync on 1 December, 124,630 blocks: download in 66 minutes, `Online` after 3 hours 37
minutes ([why so long](#memory)).

**Avoid restarting during the very first sync.** The docs say it starts over; a test in the
release work for 0.3.6 shows a 0.3.4 node with no final block yet replaying every block it
has with full checks, with the API down: about 22 minutes at mid-November's height. Either
way, leave it alone until it has been `Online` once. (The start script waits up to 40
minutes for the API for this reason.)

---

## `pow_status` hangs and everything after fails

While the node bootstraps, `pow_status` and `pow_claimable_rewards` never return. Worse, every
`logosctl call` after that fails too, until the daemon is stopped. The docs warn about it,
and I hit a similar lockup from repeated calls during a slow start
([below](#cold-start-crash-on-wsl)).

**Fix:** `systemctl restart logos-node` (on WSL: `logos daemon stop`, then start it again).
Then wait for `Online` before asking about mining. The start script in
[vps.md Step 11](vps.md#step-11-run-it-under-systemd) never calls them.

The node's HTTP API is safe at any time, which is why this guide checks the state with
`curl 127.0.0.1:8080/cryptarchia/info` instead of a `logosctl call`. The two give the same
numbers; the call names the field `mode`, the API names it `state`.

---

## ADX and `signal 4`

On Intel and AMD, the node needs the CPU's ADX instructions. Every AMD Zen and every Intel
chip since Broadwell has them. A virtual server can still hide them: some providers present a
generic CPU model (`kvm64`, `qemu64`) to the machine, and then the node crashes at once with
`signal 4`.

```bash
grep -o adx /proc/cpuinfo | head -1
```

No `adx` means no node on that machine as it is. On Proxmox or QEMU you set the CPU type to
`host`; on a rented server you ask the provider, or move.

---

## The log is full of errors

The node logs at `ERROR` level for things that are routine on a busy peer-to-peer network.
On my server, the last 24 hours before writing this held about 16,000 `ERROR` lines and zero
panics. These kinds are harmless:

| Line | What it is |
|---|---|
| `Failed to create a block stream: requested target block is unavailable` | A peer asked for a block this node does not keep. |
| `failed to send a block download request ... failed to open stream` | A peer went away. |
| `Sending response failed ... sending stopped by peer` | A peer closed the stream first. |
| `Failed to send blocks to peer` | Same. |
| `Failed to reconstruct block from proposal: UnresolvedReference` | A proposal refers to a transaction this node has not seen yet. The block arrives anyway. |
| `Could not reinsert a reorged tx into mempool` | After a small reorganisation. |
| `Failed to process block: AlreadyApplied` | The same block came from sync and from gossip. |
| `Failed to process block: ParentMissing` | A block arrived before its parent. A few are normal; a steady stream means the node is behind ([below](#falling-hours-behind)). |

The level names (`ERROR`, `INFO`) carry colour codes in the log and the journal. To count by
level, strip the codes first:

```bash
journalctl -u logos-node --since -1h | sed 's/\x1b\[[0-9;]*m//g' | grep -c ' ERROR '
```

The node also writes hourly files in `/var/lib/logos-node`, keeping the last 10 hours, and the
daemon keeps its own log in `/var/lib/logos-node/.logosctl/logs/daemon.log`.

---

## Falling hours behind

`Online` does not prove the node is keeping up. From 17 November mine, on 0.3.4, fell behind
for hours at a time, then caught up by itself. **From 0.3.7 the main cause is much milder**
(see the end of this section); I keep the section because the check is still worth doing.

The pattern: the node rejects a valid block of the main chain with

```
Failed to process block: BatchDeferredProofVerification(InvalidZkSignatures)
```

puts it in its cache of rejected blocks, and then every block built on it fails with
`ParentMissing` or `orphan block (or its parent) is in the rejected cache`. The worst episode
kept it about 7 hours behind. On my node there were 0 to 14 such rejections a day between 13
and 23 November, most of them from 18 to 21 November; about half of the rejected blocks were
on the main chain.

Check the lag with the command in
[vps.md, Everyday commands](vps.md#everyday-commands), and count the rejections with:

```bash
journalctl -u logos-node --since -1d | grep -c 'Failed to process block: BatchDeferredProofVerification'
```

What happened next. I reported it
([issue #4253](https://github.com/logos-blockchain/logos-blockchain/issues/4253)). On a
developer's suggestion I turned the cache of rejected blocks off on 23 November, by adding
this to `user_config.yaml` and restarting:

```yaml
cryptarchia:
  network:
    sync:
      orphan:
        max_rejected_cache_size: 0
```

The rejections went on, but the rejected blocks came back about 15 times faster: a median of
90 seconds over the next six days, against 23 minutes before. 0.3.7 and later do the same by
themselves: a block that fails this check no longer goes into the cache
([#4238](https://github.com/logos-blockchain/logos-blockchain/pull/4238) in 0.3.7, though
GitHub still shows it as open, and
[#4239](https://github.com/logos-blockchain/logos-blockchain/pull/4239) in 0.4.0). So on
0.4.0 the setting should not matter any more. I left it in my file, and 0.4.0 starts fine with it.

---

## Epochs and your first block

**An epoch on this testnet is 300,000 slots of one second: 83 hours, about 3.5 days.** The
sources disagree:

| Source | Says |
|---|---|
| Release notes 0.3.4 to 0.4.0 | "Approximately 3.5h (two epochs) after you receive funds" |
| CLI guide | Tokens become eligible "after 3.5 hours" |
| Docs glossary | An epoch is "about 7.5 days long" |
| The testnet's own settings and the code | `security_param: 1000`, `slot_activation_coeff: 1/30`, epoch = 10 × 1000 × 30 = 300,000 slots |

The node agrees with the last one: `logos call blockchain_module get_time_info` gives the
current epoch and slot, and 300,000 slots per epoch fits.

**When your stake counts.** A token counts for block production once it has existed since the
start of the previous epoch. So tokens mined today count from the start of the epoch after
next: **3.5 to 7 days**. On my node, the tokens mined on 28 October counted from 2 November,
and its first proposal came on 5 November; most of the 2 billion, mined on 2 and 3 November,
counted from 9 November.

**How often you win.** About 10,000 blocks per epoch by design (one every 30 seconds; I
measured fewer, 60 to 110 an hour), shared by stake. The testnet started with about 25.2
trillion units of stake. With 2 billion, the expected count is about 0.8 blocks per epoch: one
every four or five days. Mine proposed six in two weeks, so luck swings it a lot.

**What a block pays.** Each proposed block gives a voucher that you claim with `leader_claim`.
On 0.3.4, `wallet_get_claimable_vouchers` showed a `reward_amount` of about 15,000 on my node.
The [API reference](https://docs.logos.co/blockchain/reference/blockchain-api-reference)
says that is what one voucher pays at the current tip, and that the reward pool is split
evenly over all unclaimed vouchers, so the figure moves as others claim. Next to mining it
was tiny. The era that started on 7 December 2026 raises block rewards on purpose, "so
that staking and running a Blend node pay more than mining"
([PR #4309](https://github.com/logos-blockchain/logos-blockchain/pull/4309)). On 0.4.0 my
node's four proposals from 3 to 7 December all stayed on the chain, and on 7 December, an
hour after the era change, `wallet_get_claimable_vouchers` listed four vouchers with a
`reward_amount` of 15,007 (`total_claimable` 60,028). Claimed the same day, they paid
53,787 in all: 15,007 three times and 8,766 once, since the amount moves as vouchers are
claimed. The four claims cost about 18,700 in fees, 3,000 to 6,000 each, paid from the
`LeaderFunding` key ([how](vps.md#step-14-wait-for-your-first-block)). So a block now
nets about 9,000 to 12,000, next to 19.2 million for one mining claim. On 0.4.x nothing
claims vouchers automatically. The 0.5.0 release candidate puts the leader's reward in the
block itself and pays it with the block; it has not reached this testnet.

---

## Blocks that never make it

My node proposed six blocks between 5 and 19 November. **None of them is on the main
chain.** What I could see of each:

| Proposal | What happened |
|---|---|
| 5 and 10 November | Another node built a block on the same parent some slots later, and the network kept that one |
| 18 November | My node had just rejected a valid block ([above](#falling-hours-behind)) and built on a stale branch |
| 19 November | Another block on the same parent, one slot earlier, arrived 2 seconds before mine |
| 12 and 14 November | Not recorded |

Two upstream bugs may explain some of these, both fixed after 0.3.4:

- **Issue #3964:** nodes that are not Blend core nodes (most nodes are not; check with
  `curl -s 127.0.0.1:8080/blend/info`, `"core_info": null`) sent their proposals late, more
  so the longer the node had run and the more notes it held. Mining leaves about a thousand
  small notes. Fixed by PR #3986.
- **Issue #4119:** some proposals were dropped without ever being sent, but only in epochs
  where newly mined notes start to count. For a node that stopped mining, that is the first
  two epochs after. Fixed by PR #4121.

Both fixes are in **0.3.6** (24 November) and later, so in 0.4.x too. The 18 November loss
came from a wrongly rejected block, which since 0.3.7 no longer stays rejected for hours
([above](#falling-hours-behind)). **On 0.4.0 it looks fixed:** my node proposed four blocks
from 3 to 7 December, and walking the chain back from the tip on 7 December found all four
on it.

To see your proposals: `journalctl -u logos-node --since -7d | grep 'proposed block'`.

---

## Disk writes

**On 0.3.4 the node wrote about 1.4 TB a day to the disk, while its data stayed around 2 GB.**

Measured on my server over five days in November: 16 MB/s on average, 8 MB/s in a quiet
minute. On my Windows PC under WSL it was 8.6 MB/s, about 0.75 TB a day. Almost all of it was
one value: the whole ledger state, 169 MB, rewritten after every block, plus the database's
housekeeping (compaction) on top. It was the node's write pattern, not the machine.

I reported it ([issue #4243](https://github.com/logos-blockchain/logos-blockchain/issues/4243)),
and 0.4.0 carries the fix ([PR #4261](https://github.com/logos-blockchain/logos-blockchain/pull/4261)):
it saves the full ledger once every 120 finalised blocks and only a small record in between.
My first measurement on 0.4.0, four minutes on 1 December, was **25 KB/s, about 2 GB a day**:
hundreds of times less. The node was still in `Bootstrapping`, so no full copy fell in that
window; those come on top, and I have not measured a whole day yet.

On a rented server that is the provider's disk. On your own PC it is not: a typical 1 TB
consumer SSD is rated for about 600 TB written. At the 0.3.4 rate I measured on my PC, a year
uses almost half of that; at my server's rate, most of it.
**That is why I moved my node off my PC after about a week,** and why the WSL guide is for a trial
run. If the 0.4.0 figure holds over a whole day, this stops being a reason.

Space itself is not a problem: `/var/lib/logos-node` was 2.2 GB on 19 November. About half a
gigabyte of that was the database's text logs (`LOG*` in the database folder, which is
`state/db-v2` since 0.4.0). They grew about 30 MB a day, a new file starts at every restart,
and the database never deletes the old ones. They are plain text: with the node stopped,
`rm /var/lib/logos-node/state/db-v2/LOG.old.*` frees the space. After the move to 0.4.0 the
whole old `state/db` is dead weight too ([vps.md](vps.md#updating-from-03x)).

---

## Memory

The docs say 1 GB. That holds for nothing I have seen.

**On 0.4.0 the first sync needs about 8 GB.** While the node is in `Bootstrapping` its final
block (the LIB) stays put, and 0.4.0 keeps one copy of the ledger state in memory for every
block since then. On a first sync that is every block since genesis, so the 8 GB I measured
at block 124,630 on 1 December grows by about 60 KB with every new block: roughly half a
gigabyte to a gigabyte a week. **Going `Online` does not give it back; a restart does**,
because the node then rebuilds only its last 1,000 blocks.

Upstream knew ([issue #4113](https://github.com/logos-blockchain/logos-blockchain/issues/4113)),
and **0.4.2 (4 December) has the fix**: it keeps only recent ledger states in memory, and
bounds them on restart and across forks too
([#4284, #4318, #4326, #4333, #4352](https://github.com/logos-blockchain/logos-blockchain/releases/tag/0.4.2)).
An earlier pull request with the same fixes for the 0.4 line,
[#4327](https://github.com/logos-blockchain/logos-blockchain/pull/4327), said the same sync
then stays under about 1.7 GB. I updated an already synced node, so I have not seen a first sync on 0.4.2; that is
why vps.md still adds 8 GB of swap, as a margin. Still on 0.4.0? Update to 0.4.4 before
anything makes it sync from scratch.

**0.4.2 and 0.4.3 also leak memory once synced, and 0.4.4 (17 December) has the fix**
([#4428](https://github.com/logos-blockchain/logos-blockchain/pull/4428)). A clock in Blend,
the part that mixes messages between nodes, kept a list that grew a little every time it was
checked and was never emptied. How fast depends on how often that happens, and the pull
request ties it to how many notes the node's keys hold: one of the team's testnet nodes,
with about 15,000, reached about 27 GB in ten days, and the release notice speaks of nodes
killed for lack of memory above 10 GB. Mine, with about 1,000 notes and the 3 GB cap, went
from 1.4 GB (RAM plus swap) just after the update to 0.4.3 to about 1.85 GB 3.7 days later,
most of it in the first two days. Still on 0.4.2 or 0.4.3? Update to 0.4.4; a restart gives
the memory back in the meantime.

My 0.4.0 resync on 1 December: memory grew by about 60 KB per block, steadily, from 0.2 GB
at the start to about **7.9 GB** at block 124,630. My node is capped at 3 GB of RAM
([below](#sharing-a-server-with-another-node)), so 5.2 GB of that went to swap; with less
swap than that, it would have been killed near the end and replayed everything on restart.
The download ran at 2,300 to 3,100 blocks a minute until about 1 GB had gone to swap, and
1,100 to 2,100 a minute after that.

The hour in `Bootstrapping` that follows ([above](#the-hour-in-bootstrapping)) went badly
under the cap. The node kept all that memory and swapped constantly: about 15% of the time
it was stalled waiting for memory, the API stopped answering most calls from 10 minutes in,
and the hour stretched to 2.5 hours. It went `Online` at 15:36 UTC and forty minutes later
still held 8.2 GB (2.7 GB in RAM, 5.5 GB in swap), about 80 minutes behind the chain. A
restart at 16:16
replayed 1,000 blocks in 24 seconds, the API answered after 65 seconds, and memory was down
to **1.1 GB with nothing in swap**. It still had to sit through the hour once more, I
think because the swapping had kept it from refreshing its state record
([why](#the-hour-in-bootstrapping)).

So, on 0.4.0: once your node says `Online` for the first time, restart it. A reboot does the
same, which is why [vps.md Step 12](vps.md#step-12-wait-for-online) ends with one. After that
restart mine held 1.1 to 1.3 GB for the hour I watched it, and about 1.8 GB (1.3 GB in RAM,
0.4 GB in swap) six days later, on 7 December, just before the update to 0.4.2.

The same happens after a long stop: a node that goes back to `Bootstrapping` grows by the
same amount per block it has to catch up.

Before 0.4.0, once synced:

- **On WSL, no limit:** about 0.8 GB in the first minute, 3.7 to 3.8 GB once synced, about
  4 GB after two hours, back to about 1 GB after a restart, then slowly up again.
- **On my server, held at 2.8 GB with a hard limit of 3 GB:** about 1.1 GB resident plus
  0.5 GB in swap, and never killed in two weeks.

To check whether the system ever killed it, across all boots:

```bash
journalctl -k -b all | grep -i 'out of memory'
```

---

## Sharing a server with another node

Mine runs next to an Octra validator. Two changes made that work:

**1. Move the API off port 8080**, which the other node already used. Add this at the end of
`/var/lib/logos-node/user_config.yaml`, then restart:

```yaml
api:
  backend:
    listen_address: 127.0.0.1:8081
```

Then use `8081` instead of `8080` everywhere in this guide, including the `API=` line of the
start script in [vps.md Step 11](vps.md#step-11-run-it-under-systemd).

**2. Cap the node's memory** so the other node always wins. Add under `[Service]` in
`/etc/systemd/system/logos-node.service`, then `systemctl daemon-reload` and restart:

```ini
MemoryHigh=2800M
MemoryMax=3G
OOMScoreAdjust=500
```

Above `MemoryHigh` the kernel drops the node's file cache and moves some of its memory to
swap; `MemoryMax` is the hard limit. In two weeks mine sat at the 2.8 GB mark many times and
never reached the hard limit. During the 0.4.0 resync it sat there for the last 50 minutes
of the download and pushed 5.2 GB into swap, while the other node kept about 4.4 GB of RAM
free and never noticed. **Make sure the swap can take that**: I added a temporary 8 GB swap file for the
resync ([how](vps.md#updating-from-03x)), because the swap the two nodes already
shared had only 3.6 GB free.

---

## Updates

`blockchain_module` updates are installed with `logosctl`, by version number and root hash
([vps.md Step 15](vps.md#step-15-keep-it-updated)). The root hash identifies the exact
package, like a checksum, but you have to check it yourself
([below](#the-root-hash-is-not-checked)). The official guide lists the current pair.

Things to know:

- **Your files carry over.** When I went from 0.3.2 to 0.3.4, the new version rewrote
  `user_config.yaml` in its new, shorter format (8.6 KB down to 805 bytes, only the settings
  that differ from the defaults) and kept the old one as `user_config.yaml.0.3.2.bak`.
  `keystore.yaml` was untouched. 0.4.0 changed neither file on my node.
- **A new genesis means an empty state.** 0.3.1 started a new chain; 0.3.2 and 0.3.4 continue
  it. When a release starts a new chain, stop the node, move `/var/lib/logos-node/state`
  aside, and start again. Your keys stay. The testnet can be reset at any time.
- **0.3.6 and 0.3.7** (24 and 25 November) were in-place updates of 0.3.4: same chain,
  same configuration and database. 0.3.5 was a separate network for internal testing.
- **0.4.0 is a hard fork** of the same chain: a new set of rules (an "era") started at epoch
  17, slot 5,100,000, on **7 December 2026 at 15:10 UTC**, and 0.3.x nodes stopped following
  there. It keeps the chain's history, so it is not a new genesis, but it stores it in a
  new folder (`state/db-v2`) and syncs it all again on its first start. Keys, configuration
  and tokens carry over; the old `state/db` is never read again and never deleted.
  ([steps](vps.md#updating-from-03x)) My node crossed the era change on 0.4.0 without a
  restart.
- **0.4.2** (4 December) is an in-place update of 0.4.0: same chain, same eras, same
  database, and 0.4.0 nodes keep following the same chain next to it. It brings the memory
  fix for the first sync ([above](#memory)) and fixes from an audit. There is no 0.4.1 on
  the releases page. I updated on 7 December, 83 seconds offline
  ([how](vps.md#step-15-keep-it-updated)). Pre-releases marked for internal devnet testing,
  such as 0.5.0-rc.1 (7 December), run a separate network with other starting peers.
- **0.4.3** (11 December) is 0.4.2 again: the same node release, with only the module's
  version number changed
  ([module #162](https://github.com/logos-blockchain/logos-blockchain-module/pull/162)).
  It was rebuilt and published signed with the Logos key, because Basecamp 0.4.2 installs
  only official modules signed with that key; 0.4.2 was unsigned. There is no node release
  0.4.3. The official guide moved to it the same day. I updated on 13 December, 145 seconds
  offline.
- **0.4.4** (17 December) is 0.4.2 plus one fix, for the Blend memory leak
  ([above](#memory)): same chain, same database, same configuration. The official guide moved
  to it the same day. I updated on 17 December, 233 seconds offline, 161 of them installing.
- **`logosctl` 0.4.0** came out on 1 December, and the official guide moved to it the same
  evening. I moved on 7 December, in the same stop as the 0.4.2 update. For this guide it
  changes little: the commands, the file names and the session folder are the same, the
  module gets 12 seconds to stop instead of 5, and `--root-hash` is still not checked. The
  start script in [vps.md Step 11](vps.md#step-11-run-it-under-systemd) works with it as it
  is.

### The root hash is not checked

`logos package install` takes `--root-hash`, but `logosctl` does not use it, neither 0.3.2
nor 0.4.0 ([issue #194](https://github.com/logos-co/logos-logoscore-cli/issues/194), still
open): it installs
whatever package the catalogue lists for that version, after checking the download against
the catalogue. That is why [vps.md Step 8](vps.md#step-8-install-the-blockchain-module) reads
the hash of what actually got installed from its `manifest.json` and compares it with the
one in the official guide.

**When the official guide lags behind a release**, as it still pinned 0.4.0 after 0.4.2 came
out, the official module catalogue lists each version's `sha256` (the package file) and
`rootHash`:

```bash
curl -sL https://github.com/logos-co/logos-modules-release/releases/download/index/index.json |
  jq -r '.packages[] | select(.name == "blockchain_module") | .versions[] |
    select(.publisherRef == "blockchain_module-v0.4.2") | .sha256, .rootHash'
```

That alone is the same source `logosctl` already trusts, so check the `sha256` against one
posted by a person: for 0.4.2 the release manager posted
`46a3300e4ffa0ef069b372f0137fe92c883a7d834dcbab11e6d1039589d61c65` in the
[release checklist](https://github.com/logos-blockchain/logos-blockchain/issues/4377), and
the catalogue has the same, with root hash
`47725aa0782f093cce4b6736aa630f1178e228d39af776efca4ed5b19ac91539`.

---

## Moving a node to another machine

I moved mine from WSL to a server on 5 November, same keys and same chain data, with about a
quarter of an hour of downtime.

1. **Prepare the new machine** with [vps.md Steps 1 to 8](vps.md#step-1-rent-the-server),
   then `logos daemon stop`. **Skip Step 9**: it makes new keys. Check the versions match on
   both machines.
2. **Stop the old node, and check it is stopped** (`logos status` says the daemon is not
   running, and no `logos_host` process is left). Make sure nothing starts it again.
3. **Copy `keystore.yaml`, `user_config.yaml` and `state/`** into `/var/lib/logos-node` on
   the new machine. I piped them through `ssh` with `tar`, so no copy landed on a third disk:

   ```bash
   tar -C /var/lib/logos-node -cf - keystore.yaml user_config.yaml state | \
     ssh root@NEW_SERVER 'tar -C /var/lib/logos-node -xf -'
   ```

4. **On the new machine:** `chown -R logos:logos /var/lib/logos-node`, then
   `chmod 600` on the two YAML files, then [vps.md Step 11](vps.md#step-11-run-it-under-systemd),
   which starts it.

Back within 20 minutes, it skips the hour of bootstrapping. Mine was `Online` 92 seconds after
the start, with the same peer ID and balance. Copying `state/` is optional: without it the
new node simply syncs from scratch.

---

## Cold start crash on WSL

Once, after the PC was switched off without stopping the node, the first start crashed the
daemon. WSL's network was not ready, so the node could not reach its time server and hung in
`Starting`; every `logosctl call` then waited exactly 20 seconds and failed, and after the
third one the daemon died with a segmentation fault (`logosctl` 0.3.2). Upstream knows
([issue #186](https://github.com/logos-co/logos-logoscore-cli/issues/186)).

Two habits avoid it: wait until the network works before starting the module
(`getent hosts pool.ntp.org` answers), and check the state through the HTTP API rather than
with repeated `logosctl call`. The start script in
[vps.md Step 11](vps.md#step-11-run-it-under-systemd) does both. On 0.3.4 my starts no longer
timed out, but the docs say a long replay can still make calls fail for a while, which is
why the script does not depend on the start call.

---

## SSH hardening does nothing

In SSH configuration, **the first setting wins**, not the last. Files in
`/etc/ssh/sshd_config.d/` are read in alphabetical order, so `50-something.conf` beats
`60-something.conf`.

Stock Ubuntu cloud images usually ship a `50-cloud-init.conf` containing
`PasswordAuthentication yes`. Put your hardening in a file numbered *above* 50 and it is
silently ignored: the config looks right and does nothing.

That is why [vps.md Step 3](vps.md#step-3-lock-down-ssh) writes `10-hardening.conf`, and
why it checks with `sshd -T` (which shows the **effective** result) instead of trusting the
file.

Still saying `yes`? Find what is winning:

```bash
grep -rn PasswordAuthentication /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

---

## Windows PowerShell quoting

PowerShell strips double quotes when passing arguments to a program like `ssh`, so nested
double quotes arrive on the server mangled, and you get errors that make no sense.

**Always: double quotes outside, single quotes inside.**

```powershell
ssh root@SERVER "curl -s 127.0.0.1:8080/cryptarchia/info | jq '.cryptarchia_info.state'"
```

The `logos` shortcut from [vps.md Step 7](vps.md#step-7-create-the-logos-user-and-the-logos-shortcut)
needs no quotes at all:

```powershell
ssh root@SERVER "logos status"
```

---

## Numbers I measured

If your machine is wildly different from these, something is off.

| | |
|---|---|
| `logosctl` download | 4 seconds, 106 MB (0.3.2); 114 MB (0.4.0) |
| `package install blockchain_module` | 2 to 3 minutes, silent; updates took 77 seconds (0.3.4), 15 seconds (0.4.0), 28 seconds (0.4.2), 87 seconds (0.4.3) and 161 seconds (0.4.4) |
| First sync (October, 43,000 blocks, 0.3.2) | Download 11 minutes, `Online` after 71 minutes |
| Resync from genesis (1 December, 124,630 blocks, 0.4.0) | Download 66 minutes, `Online` after 3 hours 37 minutes under a 3 GB memory cap |
| Restart after that first `Online` | 1,000 blocks replayed in 24 seconds, API back in 65 seconds, memory from 8.2 GB to 1.1 GB |
| Memory during that resync | About 60 KB per block, 7.9 GB at the end (2.7 GB RAM plus 5.2 GB swap under a 3 GB cap) |
| Catch-up after five days off | 16,700 blocks in 12 minutes, `Online` after 72 minutes |
| Restart after less than 20 minutes off | `Online` in 53 to 95 seconds, except the restart after the 0.4.0 resync's first `Online` (row above), which went through the hour again |
| Update 0.4.0 to 0.4.2, with `logosctl` 0.3.2 to 0.4.0 (7 December) | 83 seconds from the stop to `Following`: 1,000 blocks replayed in 9 seconds, no hour of bootstrapping |
| Update 0.4.2 to 0.4.3 (13 December) | 145 seconds from the stop to `Following`, 87 of them installing: 1,000 blocks replayed in 5 seconds, no hour of bootstrapping |
| Update 0.4.3 to 0.4.4 (17 December) | 233 seconds from the stop to `Following`, 161 of them installing: 1,000 blocks replayed in 7 seconds, no hour of bootstrapping |
| Reboot of the server to `Online` | About 50 seconds from the reboot command (0.4.0, 1 December); 89 seconds on 0.3.4 |
| Peers | 140 within a minute behind a home router with nothing forwarded; 150 to 200 on a server in November, 110 to 150 in December |
| Memory once synced (0.3.x) | 3.7 to 4 GB with no limit; 1.1 GB plus 0.5 GB swap when held at 2.8 GB |
| Memory once synced (0.4.0) | 1.1 to 1.3 GB in the first hour after the restart (1 December); 1.3 GB plus 0.4 GB swap six days later; under a 3 GB cap |
| Memory once synced (0.4.3) | 1.4 GB just after the update, about 1.85 GB (RAM plus swap) 3.7 days later, under a 3 GB cap; the Blend leak fixed in 0.4.4 |
| CPU, not mining | 0.3 to 0.45 of one core on average; up to about 1.5 cores for hours after some of its own proposals (cause unknown) |
| CPU, mining with the default one thread | 1.5 to 1.8 cores |
| Mining | One claim every minute or so, 1.87 million each; 2 billion in about 16 hours (0.3.4; from 7 December each claim pays about 19.2 million) |
| Blocks on the chain | 60 to 110 per hour (about 85 in mid November); 120 by design |
| Epoch | 300,000 slots, about 3.5 days |
| First own proposal | 5 November, 8 days after the first tokens were mined |
| Own proposals that stayed on the chain | 0 of 6 (5 to 19 November, 0.3.4); 4 of 4 (3 to 7 December, 0.4.0) |
| Claiming 4 vouchers (7 December) | 53,787 received, about 18,700 in claim fees (3,000 to 6,000 each), plus 3,626 for the transfer to `LeaderFunding`; one claim at a time, three minutes for the four |
| Disk space | 0.5 GB just synced (October), 2.2 GB in all on 19 November; `state/db-v2` 1.2 GB right after the 0.4.0 resync (1 December) |
| Disk writes | 0.75 TB/day on my PC, 1.4 TB/day on my server (0.3.4); about 2 GB/day in a first 4-minute sample on 0.4.0 |
| Node log | 10 hourly files kept, about 3 MB; daemon log about 85 MB |

---

## Where this guide differs from the official docs

The official server guide (<https://docs.logos.co/run-a-node>) installs all three modules
(blockchain, storage, messaging) and is a correct list of commands. Everything below is
something I added or changed, with the reason.

| # | What I do differently | Why |
|---|---|---|
| 1 | Run the blockchain module only | It is the part with a chain to follow and test tokens to mine. The messaging module needs three more open ports. |
| 2 | Open only `3000/udp`, and never 8080 | The other ports belong to the modules I skip. The API has no password. |
| 3 | Harden SSH, and verify with `sshd -T` | Ubuntu's default config silently overrides hardening put in the wrong file. |
| 4 | Check ADX and the system library before installing | The failure otherwise shows up at the very end, as a crash with `signal 4`. |
| 5 | Ask for 4 GB of RAM plus 8 GB of swap, not 1 GB | Mine used up to about 4 GB once synced, and about 8 GB during its first sync on 0.4.0. 0.4.2 and later should need less; the swap stays as a margin. |
| 6 | Add the `logos` shortcut command | Every command must run as the `logos` user from `/var/lib/logos-node`, or the chain data lands in the wrong folder. |
| 7 | Explicit key backup step before mining | The command line guides say to keep the files private, not to back them up. Only the Basecamp guide has a backup step. |
| 8 | Provide the start script and run under systemd from the start | The docs describe the script but do not provide one. Without it, the module is not started again after a restart. |
| 9 | Check the state with the HTTP API, not repeated `logosctl call` | Calls made while the node is busy time out, and on my first install a few in a row crashed the daemon. |
| 10 | Update with the node stopped | That is how I updated, including to 0.4.0, 0.4.2, 0.4.3 and 0.4.4; the docs update with the daemon running. |
| 11 | Say that an epoch is about 3.5 days, so new stake counts after up to a week | The release notes say about 3.5 hours, the glossary 7.5 days. A node that proposes nothing for days looks broken when it is not. |
| 12 | Warn about the disk writes | About 1.4 TB a day up to 0.3.x, mentioned on no official page, enough to wear out a home SSD. 0.4.0 writes far less. |
| 13 | Explain the orphaned proposals and the hours of lag | Both happen to a healthy node on 0.3.4 and look like your fault. |
| 14 | Compare the newest block's slot with the clock | `Online` is reported by a node that is hours behind. |
| 15 | No faucet | It is not in the docs any more, an open issue (#4118) reports it failing, and mining is the intended way since testnet v0.3. |
| 16 | Show how to share a server with another node | Port 8080 is a common default, and a node with no memory limit can push the other one out. |
| 17 | Check the installed package's root hash in its `manifest.json` | `logosctl` ignores `--root-hash`, 0.3.2 and 0.4.0 alike ([why](#the-root-hash-is-not-checked)). |
| 18 | Change the starting peers in `user_config.yaml`, not in `peers.json` | For `AllPeersFailed` the docs say to check `peers.json` and restart, but only `generate_user_config` reads that file. The node reads its peers from `user_config.yaml`. |
| 19 | Install `fuse3`, not the docs' `fuse libfuse2t64` | `fuse3` is enough on Ubuntu 24.04, which vps.md Step 5 requires anyway. It is what I run `logosctl` with, and what the official guide installed until 23 November. |
| 20 | Fund the `LeaderFunding` key before claiming block rewards | The claim pays its fee from that key, which starts empty, and the docs do not say so: the claim just fails with `available=0`. |

---

*Written from a real deployment. If something here is out of date, please open an issue.*
