# Logos Node Guide

Step-by-step guide to running a Logos blockchain node on the public testnet, written from a
real install: on a Windows PC first, then moved to a rented server where it runs under
systemd, writing down everything that went wrong.

Copy, paste, check the expected output, move to the next step.

Node software: <https://github.com/logos-blockchain/logos-blockchain>, run through `logosctl`
(<https://github.com/logos-co/logos-logoscore-cli>). Official docs:
<https://docs.logos.co/run-a-node>. This is unofficial community documentation, written from
a real install, and it covers the blockchain node only.

**Testnet tokens have no value, and there is no reward programme for running a node.** You
do it to learn the stack and to help test it.

---

## Which guide?

**Will this machine stay on, and can its SSD take a lot of writing?**

- **A rented server** → **[vps.md](vps.md)** ← start here, this is the setup I keep running
- **A home PC on Windows** → **[local-wsl.md](local-wsl.md)** ← fine for trying it for a few
  days; read its Step 0 first

You do not need an open port at home: behind my router, with nothing forwarded, the node
found 140 peers within a minute.

---

## Requirements

- A 64-bit CPU with **2+ cores**. On Intel or AMD it must have **ADX** (any AMD Zen, Intel
  Broadwell or newer), and some cheap servers hide it
- **4+ GB RAM** plus 8 GB of swap. The official minimum of 1 GB is not enough: mine used up
  to about 4 GB once synced on 0.3.x, and its first sync on 0.4.0 needed about **8 GB**.
  0.4.2 and later should need far less; I keep the swap as a margin
  ([why](reference.md#memory)). A Windows PC needs 16+ GB, since WSL gets only half of it
- **25+ GB on an SSD**. The data is small (a few GB) and the swap takes 8. Up to 0.3.x the
  node also wrote about **1.4 TB a day** to the disk; 0.4.0 writes far less
  ([why](reference.md#disk-writes))
- **Ubuntu 24.04** or newer. Ubuntu 22.04 is too old
- About two and a half hours for the install and the first sync. On 0.4.0, with only 4 GB of
  RAM, it took longer: mine, held to 3 GB, took five hours with the restart
- Then most of a day of mining for test tokens (on 0.3.4; since 7 December each claim pays
  about ten times more)

---

## Five rules

1. **Never open port 8080.** It is the node's API and has no password. It listens on
   `127.0.0.1` only; keep it that way.
2. **Never share `keystore.yaml`.** It holds your secret keys. Nobody needs it from you.
3. **Never run two nodes with the same keys.** The docs ask for a fresh set per node. When
   you move a node, stop the old one before you start the new one.
4. **Back up `keystore.yaml` before you mine.** Your test tokens live on those keys.
5. **Never ask for mining status before the node is `Online`.** `pow_status` hangs while the
   node bootstraps, and every call after it fails until a restart.
   ([why](reference.md#pow_status-hangs-and-everything-after-fails))

---

## Files

| | |
|---|---|
| **[vps.md](vps.md)** | 15 steps, rented server, under systemd |
| **[local-wsl.md](local-wsl.md)** | Windows PC via WSL2, for a trial run |
| **[reference.md](reference.md)** | Troubleshooting, explanations, numbers I measured, and how this differs from the official guide |

---

## License

[MIT](LICENSE). Use it, adapt it, translate it, and keep the copyright notice with it.
