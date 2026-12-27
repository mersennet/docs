---
title: "Run a Node"
description: "Install a Mersennet testnet full node in one command, check that it is syncing, and understand what it can and cannot do today."
---

Four steps, about 30 minutes, no source code required. You end up with a **full node**: it verifies every block, serves JSON-RPC locally and helps other peers sync.

:::tip[The short version]
On any Ubuntu 22.04+ / Debian 12+ server, with your wallet address in place of `0xYOUR_WALLET`:

```bash
curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --operator 0xYOUR_WALLET
```

Then `mersennet-check`: you want **in sync** and **visible**. That is the whole install: the node is verified automatically within about ten minutes and earns 500 points a day. Everything below is the same thing, step by step.
:::

:::note[What a node is, and is not, today]
A full node follows the chain and serves RPC; a **validator** additionally signs blocks. Since block 1,348,200 the set is open: any full node whose operator bonds 1,000 MRSN can register and join at the next epoch. See [Becoming a validator](#becoming-a-validator).
:::

<span id="step-1--get-a-server"></span>

## Step 1: Get a server

| | Minimum | Recommended |
|---|---|---|
| OS | Ubuntu 22.04+ or Debian 12+ (x86-64 or ARM64) | Ubuntu 24.04 LTS |
| CPU / RAM | 2 cores / 4 GB | 4 cores / 8 GB |
| Disk | 200 GB SSD (a fresh full node holds ~115 GB in Dec 2026, one that has run for months ~170 GB; a validator with `--prune` about 3 GB once installed, but the install first unpacks the full snapshot, see below) | 300 GB+ SSD for a full history node (chain data grows ~1.7 GB/day, ~50 GB a month) |
| Network | 10 Mbps, outbound UDP+TCP 30303 allowed; expect ~10 GB/day of traffic (mostly relayed transactions) | Inbound 30303 open too |

You need `sudo` (root) on the machine. That is the whole list: no Rust, no Git, no build tools (`python3` and `openssl`, present on standard Ubuntu/Debian images, are used for the config merge and the signature check).

:::tip[Using a separate disk or block volume]
Mount it first (e.g. at `/mnt/blockstorage`) and pass `--data-dir` in Step 2. The chain data and your node key go there; nothing else about the install changes.
:::

<span id="step-2--install-one-command"></span>

## Step 2: Install (one command)

Run from **any directory**. It downloads the latest release, verifies its signature and checksum, installs the binary and config, creates a `mersennet` system user, restores the latest **state snapshot** (about 20 GB, SHA-256 verified) so the node only has to sync the last few hours instead of replaying the whole chain, and starts a hardened systemd service:

```bash
curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash
```

Chain data on a mounted volume instead of the OS disk:

```bash
curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --data-dir /mnt/blockstorage/mersennet
```

**Validators: add `--prune`.** The node then keeps only the most recent 100,000 blocks (about 2.3 days): a validator needs no history. The installer rewrites the chain database with just that, so the disk drops from ~115 GB to about 3 GB; afterwards the node deletes older blocks itself as new ones arrive. The database still gathers dead space again, 1 to 2 GB a day: each upgrade with `--prune` gives it back, and so does `sudo mersennet-compact` at any time (the node stops for about a minute; `mersennet-check` says when it is worth it). On a node that already holds the full history (an upgrade) the rewrite takes under a minute (29 s on 8 vCPUs for 4.27M blocks) with the node stopped, like any upgrade restart. A fresh install with `--prune` unpacks the full snapshot first, so it needs that room once. `--prune=N` keeps N blocks (at least 10,000), `--no-prune` keeps everything again, and the setting survives upgrades. Leave it off on nodes that serve history (explorers, indexers, public RPC): below its floor a pruned node answers block and receipt queries with `null` and refuses `eth_getLogs` ranges with "history pruned".

```bash
curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --prune
```

Other option: `--rpc-public` listens for JSON-RPC on `0.0.0.0:8545` instead of localhost (only if you know you want that).

The installer ends with `Done. Your node is running as a systemd service.` If it prints an error instead, copy the last log lines it shows when you ask for help.

<details>
<summary>What the installer puts where</summary>

| Path | Contents |
|------|----------|
| `/usr/local/bin/mersennet` | Node binary: the same build the validators run (its sha256 is listed in the bundle README) |
| `/usr/local/bin/mersennet-check` | Health check command (Step 3) |
| `/etc/mersennet/config.json` | Canonical testnet config. Never edit `genesis`, `engine.chain_id` or `token_economics` |
| `/var/lib/mersennet` (or your `--data-dir`) | `data/` chain state and `keys/node_key.json` (your peer identity: back it up) |
| `/etc/systemd/system/mersennet.service` | The service (auto-restart, sandboxed) |
| `/usr/local/bin/mersennet-heal`, `/etc/systemd/system/mersennet-heal.service` | Self-heal: when the node reports that it is on a branch it can no longer roll back (exit code 6) or that a block write was interrupted (exit code 78, log `INTERRUPTED COMMIT`), restores the latest snapshot and starts it again |
| `/usr/local/bin/mersennet-compact` | Rewrites the chain database with only its live data (run by the installer with `--prune` or `--compact`, and by the self-heal on a pruned node) |

Everything it downloads is listed with checksums at [mersennet.com/downloads](https://mersennet.com/downloads/). To inspect before running, download the tarball from that page, extract it, and run `sudo bash install.sh` yourself: the one-liner does exactly that.
</details>

## Step 3: Check that it is syncing

```bash
mersennet-check
```

```text
Mersennet node check, 2026-09-20 08:40 UTC

Service      running since 2026-09-20 07:58:11
Block height 1592301 / 1592301 network: in sync
Peers        7 (P2P connections: validators, public RPC nodes and other full nodes, not the validator count)
Chain ID     131071 (Mersennet testnet)
Visibility   visible: the network hears this node as 203.0.113.10 · id 3f9a2c (explorer → Network → Network nodes)
Reachable    yes: tcp/30303 answers from the internet (verification and registration work)
Operator     0xYourWallet: verified node runner, earning 500 points/day at https://trade.mersennet.com/points
Validator    0x3f9a…c2e1: not registered; bond 1,000 MRSN at https://trade.mersennet.com/staking to start producing blocks
Binary       dbe97a61d989: up to date (release f67d812)
Data dir     /mnt/blockstorage/mersennet: 16G used, 264G free on /mnt/blockstorage
Node key     /mnt/blockstorage/mersennet/keys/node_key.json (back this up to keep your peer identity)
```

- **syncing → catching up → in sync** is the normal sequence. A fresh install starts from a snapshot taken within the last six hours, so it is usually in sync within a few minutes; the line shows the measured rate and an ETA. Run `mersennet-check` again later.
- **Visibility: visible** means the public RPC node is receiving your gossip. Your node is then listed on the [explorer's Network page](https://explorer.mersennet.com/network) under *Network nodes* as a community node, by network prefix plus the id printed here, so you can recognise it without your full IP being published.
- **Peers 0** for more than a minute means outbound UDP+TCP 30303 is blocked on your host or provider firewall.
- **Binary: update available** means a new release is out: re-run the Step 2 command to upgrade in place.
- **Local RPC not answering** right after install is normal for a few seconds; if it persists, read the logs: `journalctl -u mersennet -n 50 --no-pager`.

When it says **in sync**, you are done. Your node is verifying the same blocks you see on the [explorer](https://explorer.mersennet.com) and can answer JSON-RPC on `http://127.0.0.1:8545`:

```bash
curl -s http://127.0.0.1:8545 -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_blockNumber","params":[]}'
```

<span id="step-4--maintenance"></span>

## Step 4: Maintenance

| Task | Command |
|------|---------|
| Status | `mersennet-check` · `systemctl status mersennet` |
| Logs | `journalctl -u mersennet -f` |
| **Stop** (take the node down) | `sudo systemctl stop mersennet`: graceful, the node finishes its in-flight block. It stays down until you run `sudo systemctl start mersennet` or the server reboots; `sudo systemctl disable --now mersennet` keeps it down across reboots (`sudo systemctl enable --now mersennet` brings it back) |
| Restart | `sudo systemctl restart mersennet` |
| **Upgrade** to a new release | Re-run the Step 2 command: it replaces the binary, restarts the service, keeps data and keys |
| Back up your identity | Copy `keys/node_key.json` from your data dir somewhere safe |
| Move to a new server | [Move the node to a new VPS](#move-the-node-to-a-new-vps) (below) |
| Let others sync from you | Open **UDP+TCP 30303** inbound (`sudo ufw allow 30303`; the installer does this if ufw is active) |
| Uninstall | `sudo systemctl disable --now mersennet && sudo rm -f /etc/systemd/system/mersennet.service /etc/systemd/system/mersennet-heal.service /usr/local/bin/mersennet /usr/local/bin/mersennet.prev /usr/local/bin/mersennet-check /usr/local/bin/mersennet-heal /usr/local/bin/mersennet-compact && sudo rm -rf /etc/mersennet && sudo userdel mersennet`, then delete the data dir if you want the chain data gone |

**Validators:** while the node is down it misses its leader slots. Three misses in an epoch (at least a tenth of the slots it proposed) bench it for the rest of that epoch; missing more than 20% of its slots in two epochs in a row jails it for the next one (longer for repeat jails). No stake is lost either way. While it stays in the active set it keeps its stake share of every block's reward and loses only the fee share of the blocks it misses; a jailed validator earns nothing until the jail ends, so keep stops short.

### Move the node to a new VPS

Your node's identity is one file: `keys/node_key.json` in the data dir (`/var/lib/mersennet` unless you installed with `--data-dir`). It is the node id on the explorer, what your operator badge is attached to and, **for a validator, the validator key**. Moving a node means moving that file; the chain data stays behind, because the new server restores a fresh snapshot.

:::danger[Never run the same key on two servers at once]
Two validators with the same `node_key.json` sign two different blocks at one height. That is equivocation (double-signing), and penalties for it are planned before mainnet. Stop the old node before the key goes live anywhere else. A minute or two of downtime only costs a few leader slots.
:::

1. **New server: install and let it sync.** Use the same flags as your original install (`--operator`, and `--data-dir` if you use a volume). It starts with a temporary key of its own, which is harmless. Wait until `mersennet-check` says **in sync**.

   ```bash
   curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --operator 0xYOUR_WALLET
   ```

2. **Old server: stop the node for good.** `disable` keeps it from starting again if the provider reboots the machine.

   ```bash
   sudo systemctl disable --now mersennet
   ```

3. **Copy the key across, from your own computer:**

   ```bash
   scp root@OLD_SERVER_IP:/var/lib/mersennet/keys/node_key.json ./node_key.json
   scp ./node_key.json root@NEW_SERVER_IP:node_key.json
   ```

   If you installed with `--data-dir`, the key is in `<your data dir>/keys/node_key.json`; use that path here and in step 4. If you log in as a sudo user rather than root, first run `sudo install -m 600 -o $USER /var/lib/mersennet/keys/node_key.json ~/node_key.json` on the old server, then copy with `scp you@OLD_SERVER_IP:node_key.json ./node_key.json` and `scp ./node_key.json you@NEW_SERVER_IP:node_key.json`, and delete the copy on the old server afterwards.

4. **New server: swap in the key and start.**

   ```bash
   sudo systemctl stop mersennet
   sudo install -m 600 -o mersennet -g mersennet ~/node_key.json /var/lib/mersennet/keys/node_key.json
   rm ~/node_key.json
   sudo systemctl start mersennet
   ```

5. **Check:** `mersennet-check` on the new server prints the **same Validator address** as the old server did, then *in sync* and *visible*. A validator's *proposed* count starts climbing again within a few minutes. The verified badge follows the key: the terminal finds the new IP on its own within about 30 minutes.

6. **Clean up:** uninstall on the old server (the Uninstall line in the table above) or delete that VPS, and delete `./node_key.json` from your computer unless that is where you keep your backup.

A full node that is not a validator can skip steps 3 and 4. It gets a new node id, and points keep coming because they follow the operator wallet. Move the key only if you want to keep the same id.

That is the complete guide for running a node. Everything below is background, the validator question, and reference material for operators who want to go deeper.

## Get recognised: verified node runner

Your node can earn **500 points a day** on [trade.mersennet.com/points](https://trade.mersennet.com/points) while it is online. The node proves it is yours: it signs an attestation with its node key that names your wallet as operator, and the terminal checks it against the node directly (port 30303).

1. Tell the node who operates it, either at install time:

   ```bash
   curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --operator 0xYOUR_WALLET
   ```

   or afterwards by adding `"operator_address": "0xyour_wallet"` to the `p2p` section of `/etc/mersennet/config.json` and running `sudo systemctl restart mersennet`.
2. Wait. Within about ten minutes of the network hearing your node, the terminal probes it, sees the operator address it signs, and marks it **verified**: on [trade.mersennet.com/points](https://trade.mersennet.com/points) (connect with that wallet) and on the explorer's Network page next to your node's id. Nothing to click.
3. Optional: on the Points page you can also enter your node's public IP and press **Sign & verify** for an immediate check, or if your node runs behind NAT and is not directly reachable.
4. The terminal re-checks the node every 30 minutes; points are credited once per day while it answers. Several nodes under one wallet earn as one.

If verification fails, the message says why: port 30303/tcp not reachable from the internet, the node still on a build older than this feature (re-run the installer to upgrade), or the node naming a different operator.

## Becoming a validator

The set is open since block 1,348,200. With your node verified (above), open [trade.mersennet.com/staking](https://trade.mersennet.com/staking) with the operator wallet, choose a self-stake of at least **1,000 MRSN** and press **Bond & register**: you produce blocks from the next hourly epoch. Parameters, lifecycle (pending, active, standby, jailed, exiting), raw precompile calls and operating advice are on [Become a Validator](/validators/become-a-validator/).

## Frequently asked

**My node is running but does not appear in the validator list.** A full node is not a validator until you register it. Verified nodes show on the explorer's *Network* page (with your operator badge); validators show on its *Validators* page after you register on [trade.mersennet.com/staking](https://trade.mersennet.com/staking), see [Become a Validator](/validators/become-a-validator/). `mersennet-check` saying *in sync* and *visible* is what success looks like today; the explorer's Network page lists it as a community node.

**`mersennet-check` prints `State … does not match the chain`, or the log shows `RESTORED STATE ROOT MISMATCH`.** Your node ran an older build through a consensus upgrade and its state diverged. Re-run the installer with `--reset-state` (add the same `--data-dir` / `--operator` flags you used before): it keeps your keys and identity, discards the chain state and restores the latest snapshot, and the node is back in sync in 10 to 20 minutes, like a first install.

**…right after a `--reset-state`, or with `imported-block local state-root recompute differs from canonical` every so often.** Expected, and nothing to do; please do not reset again. Both messages compare your state with the state root in a block's header, which is whatever that block's producer computed. A validator whose state has drifted from the network's (for example one still on an older build) makes blocks that disagree with every correct node; when such a block is the snapshot's head, the restore check reports it too. Your node keeps the network's state and follows the chain. One reset is all a node needs.

```bash
curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --reset-state --operator 0xYOUR_WALLET
```

**The log repeats `resuming chain from persisted height persisted_height=N next_block=N+1` and then `FORK DETECTED … height=N+1 … parent hash mismatch`, every few minutes, and `mersennet-check` shows height N−1.** The state on disk was committed at block N but the block record for N was never written (the process was killed between the two writes). The current release repairs this by itself: it fetches the missing block record from a peer (log: `filled the missing head block record from a peer; resuming normal import`), and a node stopped in the middle of a block write refuses to start with `INTERRUPTED COMMIT` (exit code 78), after which `mersennet-heal` restores the latest snapshot. On an older build the node never recovers on its own; the liveness watchdog restarts it every five minutes, which is why the resume line repeats. Fix: upgrade (re-run the installer). If it persists, make sure `engine.storage_backend` is `"sled"` (or absent), then `sudo bash install.sh --reset-state` with the same `--data-dir` / `--operator` flags as your original install: it removes `data/state` (both formats) and restores the current snapshot, and the node is in sync within 10 to 20 minutes. Confirm with `mersennet-check` that *Data dir* is the directory you expected and *Block height* reads *in sync*. If the reset does not change anything, the node is reading a different directory than the installer reset (a manual run from the bundle directory, or an absolute `engine.state_path`): stop it, delete that directory's `data/state`, and start it again.

**My node stopped advancing (the explorer moves, `mersennet-check` shows the same height).** Since the 16 Sep 2026 release the node notices this itself: when its head has not moved for five minutes while the network is at least 60 blocks ahead, it exits and systemd restarts it (log line *"head has not advanced while the network moved on"*). On an older build, `sudo systemctl restart mersennet` does the same by hand. If it happens repeatedly, send us `journalctl -u mersennet -n 300 --no-pager` in the [Telegram chat](https://t.me/Mersennet) or through the terminal's [feedback form](https://trade.mersennet.com/feedback). Such reports are exactly what the testnet is for.

**Do I have to upgrade when a new release comes out?** For a full node: whenever convenient (`mersennet-check` says *update available*). For a **validator: yes, before the next protocol switch height** (listed on [Network Info](/getting-started/network-info/#protocol-upgrades) and announced on [Become a Validator](/validators/become-a-validator/) and the [changelog](/resources/changelog/); the staking page warns when your node is behind the current release). A validator on an old build applies the old rules from the switch height on, disagrees with the network about the next leader or the validator set, and forks off; it then needs `--reset-state`. Upgrading is the same one-line command as installing; it keeps your keys and data and takes under a minute.

**How do I move my node to another VPS?** Install on the new server, stop the old node for good, then copy `keys/node_key.json` across. For a validator, never let both servers run that key at once. Step by step: [Move the node to a new VPS](#move-the-node-to-a-new-vps).

**Do I need to do everything on this page?** No. Steps 1-4 are the whole thing. The sections below are reference material.

**Where do I run the commands? Does `cd ~` matter?** Anywhere. The one-line installer downloads into a temporary directory and cleans up; your current directory is irrelevant. Chain data always goes to `/var/lib/mersennet` unless you pass `--data-dir`.

**How do I keep the chain on my block storage instead of the OS disk?** `--data-dir /mnt/<your-volume>/mersennet` in Step 2. Re-running the installer with a new `--data-dir` moves an existing node's data there. The installer refuses `/tmp`, `/var/tmp` and `/dev/shm` (wiped on reboot and hidden from the service by `PrivateTmp`) and anything under `/home` or `/root` (hidden by `ProtectHome`); use `/var/lib/mersennet`, `/srv/…` or `/mnt/<volume>/…`.

**Where does the 1,000,000 MRSN come from and how do I get it?** It is the genesis stake of the four founding validators, written into the genesis config before the chain started. You do not need it: the minimum self-stake for a new validator is 1,000 MRSN.

**How long does the first sync take?** Usually 10 to 20 minutes on a server with a fast connection: the installer downloads and unpacks the latest published state snapshot (taken every six hours, about 20 GB compressed, SHA-256 verified) and the node then replays only the blocks since. Replaying the whole chain from genesis (`--from-genesis`) takes about six hours on 8 vCPUs. Some blocks from October, made by a validator still on an old build, no longer re-derive their hash from the copy other nodes store; the node checks that stretch of history against a checkpoint built into the release (block 4,264,001) instead. The node verifies every block it imports on top of the snapshot.

**Why is `data/state/blobs` so large, and can I shrink it?** Mostly block history: every block since genesis (over 5 million), which the database keeps as separate files once a record is large. About half of it on a long-running node is dead space: the database (sled) frees an old copy of a record only through bookkeeping it loses when the node restarts at the wrong moment, and the file then stays on disk with nothing pointing at it. So `data/state` is about 170 GB on our longest-running nodes in December 2026 (a fresh install starts at about 115 GB) and grows by about 1.7 GB a day. Do not delete files there yourself: the database would be corrupt and the node would need `--reset-state`. A validator does not need the history: re-run the installer with `--prune` (Step 2) and the node ends at about 3 GB (it gathers dead space again at 1 to 2 GB a day; `sudo mersennet-compact` gives it back). A node that keeps every block (explorer, indexer, RPC) can drop the dead space with `--compact`: 130 GB became 76 GB in our test, with the node stopped for about 75 minutes on 8 vCPUs, and it needs free disk of about three quarters of `data/state`; afterwards the node rebuilds its transaction index in the background, so lookups of old transactions by hash answer again once that finishes (about 45 minutes for the whole chain). Both run `mersennet-compact`, which keeps the old copy until the node has started on the new one and confirmed its state root.

**The log says `FORK beyond recovery` and the service stopped with exit code 6, or `journalctl -u mersennet-heal` shows a heal.** The network finalized a different block than the one your node holds, too far back for it to roll back on its own (shallower forks it now leaves by itself: it asks its peers for the finality evidence and rolls back, and when two blocks compete at a height nobody finalized, every node follows the same one). Rather than restart into the same state forever, the node exits with code 6 and `mersennet-heal` restores the latest snapshot (SHA-256 verified; your keys and identity are kept; on a pruned node it then rewrites the database down to its history) and starts it again. The same heal runs when the node refuses to start with `INTERRUPTED COMMIT` (exit code 78): it was stopped in the middle of writing a block, so its state on disk is inconsistent. Nothing to do unless the heal fails: then run the installer with `--reset-state`.

**Can I run it without systemd, or on another distro / architecture?** Yes: download the bundle from [mersennet.com/downloads](https://mersennet.com/downloads/), extract it and run `./mersennet --config config.json --mode full --rpc` from a directory of your choice (data lands in `./data`, key in `./keys`). Systems other than x86-64 and ARM64 (aarch64), or with glibc < 2.34, need a source build (below).

---

## Advanced: manual install and source build

### Manual install from the bundle

Releases are signed. `SHA256SUMS.sig` is an ed25519 signature over `SHA256SUMS` by the Mersennet release key; the one-line installer pins this key and refuses to install if the signature does not verify (when `openssl` is missing it warns and falls back to the SHA-256 checksums alone; install `openssl` to keep the signature check). To check it yourself:

```bash
curl -fsSLO https://mersennet.com/downloads/SHA256SUMS
curl -fsSLO https://mersennet.com/downloads/SHA256SUMS.sig
printf -- '-----BEGIN PUBLIC KEY-----\n%s\n-----END PUBLIC KEY-----\n' \
  'MCowBQYDK2VwAyEAGhjx5fsplcdLhVLXX9JEQLeajDFpUEmiylFXO0VoLBc=' > mersennet-release.pub
openssl pkeyutl -verify -pubin -inkey mersennet-release.pub -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
#   -> Signature Verified Successfully
ARCH=$(uname -m | sed 's/^amd64$/x86_64/; s/^arm64$/aarch64/')   # x86_64 or aarch64
curl -fsSLO "https://mersennet.com/downloads/$(awk -v a="$ARCH" '$2 ~ ("^mersennet-node-linux-" a "-[0-9a-f]+[.]tar[.]gz$") {print $2; exit}' SHA256SUMS)"
sha256sum -c SHA256SUMS --ignore-missing          # must print: ... OK
tar xzf mersennet-node-linux-$ARCH-*.tar.gz && cd mersennet-node-linux-$ARCH-*/
sha256sum -c SHA256SUMS                            # verifies every file in the bundle
sudo bash install.sh [--data-dir DIR] [--rpc-public] [--from-genesis] [--reset-state] [--operator 0xWALLET] [--prune | --prune=N | --no-prune] [--compact]
```

The bundle's `install.sh` performs the same snapshot bootstrap as the one-liner. The snapshot manifest is `http://46.225.30.187:8088/latest.json` (served from the public node over plain HTTP because Cloudflare limits proxied downloads to 100 MB; the tarball's SHA-256 is in the manifest and is checked before extraction).

The bundle README lists the binary's sha256; it matches `sha256sum /opt/mersennet/bin/mersennet` on the validators, so you can confirm you run the same build as the network.

### Build from source

:::note[Source code]
The node source ([`mersennet/mersennet`](https://github.com/mersennet/mersennet)) is published under the Business Source License 1.1: read it, audit it, build it and run it as a Mersennet node freely; other networks need a commercial license (licensing@mersennet.com). Each release is tagged `build-<sha>`; a release that carries a protocol switch is tagged once its switch has passed, so until then use its signed bundle (x86-64 and ARM64), the same build the fleet runs.
:::

Build a release tag from the public repository (`build-<sha>`; a release with a protocol switch is tagged once the switch has passed). The signed bundles (Linux x86-64 and ARM64, glibc ≥ 2.34) need no build. Requires Rust 1.88+ (edition 2024), `build-essential`, `pkg-config`, `libssl-dev`, Git:

```bash
sudo apt update && sudo apt install -y build-essential pkg-config libssl-dev git
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh && source $HOME/.cargo/env
git clone https://github.com/mersennet/mersennet.git && cd mersennet
cargo build --release --bin mersennet
sudo bash networks/testnet/install.sh              # same installer, repo layout
```

The canonical config, unit file, installer and `mersennet-check` live under `networks/testnet/`; `networks/testnet/package-release.sh` builds the public bundle.

### Bootnodes

The canonical config already lists these seed peers (UDP 30303 gossip, TCP 30303 block sync):

| Bootnode | Address |
|----------|---------|
| Public RPC node | `46.225.30.187:30303` |
| Validator 1 | `46.225.183.192:30303` |
| Validator 2 | `49.13.54.79:30303` |

Outbound-only connectivity is enough to sync and follow the chain. Opening 30303 inbound additionally lets other peers discover and sync from your node.

:::danger[Do not hand-write the genesis section]
A node started with a different `genesis` section computes a different genesis state and will reject (or diverge from) every block it receives. Always start from the canonical `config.json` and only adjust the runtime sections: `rpc`, `ws`, `p2p.listen`, and file paths.
:::


## Configuration

Mersennet uses a JSON configuration file. The canonical testnet file covers everything below; this reference explains each section.

### Runtime sections you may adjust

```json
{
  "engine": {
    "state_path": "data/state"
  },
  "p2p": {
    "node_key_path": "keys/node_key.json",
    "peer_store_path": "data/peers.json",
    "listen": "0.0.0.0:30303",
    "peers": ["46.225.30.187:30303", "46.225.183.192:30303", "49.13.54.79:30303"],
    "block_time_ms": 2000
  },
  "rpc": {
    "enabled": false,
    "addr": "127.0.0.1:8545"
  },
  "ws": {
    "enabled": false,
    "addr": "127.0.0.1:8546"
  }
}
```

Relative paths resolve against the node's working directory. The RPC defaults to loopback: bind `0.0.0.0` only if you intend to serve the endpoint publicly (put a TLS-terminating reverse proxy such as Caddy or nginx in front).

### Full Configuration Reference

#### `engine`: Core Engine

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `chain_id` | `u64` | `131071` | Chain identifier, must match genesis and network |
| `state_path` | `string` | `"state"` | Directory for state database and metadata |
| `gas_limit_per_block` | `u64` | `30000000` | Maximum gas per block (30M) |
| `fee_elasticity_multiplier` | `u64` | `2` | EIP-1559 elasticity (target = limit / multiplier) |
| `fee_max_change_denominator` | `u64` | `8` | Max base fee change per block (1/8 = 12.5%) |
| `storage_backend` | `string` | `"sled"` | **Keep `"sled"` on the public testnet.** The published snapshots are sled-format: a node switched to `"redb"` ignores the restored snapshot and replays the chain from genesis (hours). `"memory"` is for tests. |
| `prune_keep_blocks` | `u64` | `0` | History pruning, node-local: keep only the most recent N blocks (at least 10,000) and delete older ones as new blocks arrive; `0` keeps everything (archive). The installer sets it with `--prune` (100,000), rewrites the database down to that history the first time (`mersennet-compact`), and keeps the setting across upgrades. Below its floor the node answers blocks, transactions and receipts with `null`, refuses `eth_getLogs` ranges with "history pruned", and tells syncing peers it does not hold them so they ask another node. |
| `resume_root_check` | `string` | `"warn"` | At startup the restored state's root is compared with the head block's: `"warn"` logs `RESTORED STATE ROOT MISMATCH` and continues; `"fatal"` exits (code 5) so the node is never run on state that does not match the chain (the fix is `--reset-state`). The canonical testnet config is authoritative (currently `"warn"`; the flip to `"fatal"` is a scheduled ops step); builds up to `e6eb772` ignore the setting and keep warning |

#### `mempool`: Transaction Pool

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_total` | `usize` | `10000` | Maximum transactions in the mempool |
| `max_per_sender` | `usize` | `1000` | Max pending txs per sender address |
| `bump_bps` | `u64` | `1000` | Min gas price bump for replacement (10%) |

#### `p2p`: Peer-to-Peer Networking

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `node_key_path` | `string` | `"state/node_key.json"` | Path to node identity keypair |
| `peer_store_path` | `string` | `"state/peers.json"` | Path to persistent peer list |
| `listen` | `string` | `"0.0.0.0:30303"` | P2P listen address |
| `peers` | `string[]` | `[]` | Seed peers for bootstrap |
| `block_time_ms` | `u64` | `1000` | Block production interval (ms). Code default is 1000; the public testnet runs 2000 (~2s blocks): match the network you join |
| `operator_address` | `string` | none | Your wallet; the node signs it into its identity attestation (verified node runner, validator registration). Set by `--operator` |
| `compact_wire_height` | `u64` | `0` (testnet config: `1440000`) | Height from which gossip payloads are sent base64-encoded (~2.8× fewer bytes). Every build since 2026-09-15 decodes both forms |
| `noise_enabled` | `bool` | `false` | Reserved: the Noise transport is not wired into UDP gossip yet, so this only changes a startup log line. Blocks, transactions and votes are authenticated by signature, not encrypted in transit. |
| `fast_failover_height` | `u64` | `0` | Testnet: `1400550`. From this height a leader failover round is 3 block-times + 2 s (8 s) instead of 8 block-times + 3 s (19 s). |

#### `rpc`: JSON-RPC Server

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | `bool` | `false` | Enable the HTTP JSON-RPC server |
| `addr` | `string` | `"127.0.0.1:8545"` | RPC listen address |

#### `ws`: WebSocket Server

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | `bool` | `false` | Enable the WebSocket server |
| `addr` | `string` | `"127.0.0.1:9945"` | WebSocket listen address |

#### `watchdog`: Liveness Watchdog

Node-local (not consensus). A node whose head stops advancing while the network moves on is wedged; the node exits and systemd restarts it (`Restart=always` in the installed unit). It never fires on a network-wide halt, because nothing is ahead to compare against.

| Parameter | Type | Testnet value | Description |
|-----------|------|---------------|-------------|
| `enabled` | `bool` | `true` | Run the watchdog thread |
| `stall_secs` | `u64` | `300` | Seconds the head may stay unchanged, with the network known to be ahead, before the node exits (code 3) |
| `min_gap_blocks` | `u64` | `60` | How far ahead the network must be for the stall to count |
| `lock_secs` | `u64` | `90` | Seconds the engine lock may be unobtainable before the node exits (code 4) |
| `reference_rpc` | `string` | `"https://rpc.mersennet.com"` | Second opinion on the network head besides gossip (gossip cannot report a height when the listener itself died); empty = gossip only |

#### `slashing`: Slashing Parameters

Reserved for the double-signing penalties planned before mainnet; keep the values of the canonical config. Downtime is never slashed: it is handled by benching and jailing (`validator_set` below).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `double_sign_bps` | `u64` | `500` | Reserved: double-sign penalty (5%) |
| `timeout_bps` | `u64` | `100` | Reserved (1%); downtime is handled by epoch jailing, never by slashing |
| `escalation_step_bps` | `u64` | `25` | Reserved: penalty increase per offense (0.25%) |
| `escalation_max_bps` | `u64` | `1000` | Reserved: maximum penalty cap (10%) |
| `round_timeout_ms` | `u64` | `500` | Consensus round timeout (ms) |
| `unbonding_period` | `u64` | `2` | Legacy consensus-level unbonding delay (code default). Staking unbonding on the testnet is governed by `validator_set.unbonding_blocks` (7,200 blocks, ~4 h) for both delegations and validator self-stake |

#### `validator_set`: Open Validator Set

Consensus-critical: identical on every node; the installer refreshes it from the canonical config on upgrade. Details on [Become a Validator](/validators/become-a-validator/).

| Parameter | Type | Testnet value | Description |
|-----------|------|---------------|-------------|
| `activation_height` | `u64` | `1348200` | Height from which registrations and epoch transitions apply (`0` = closed set) |
| `epoch_blocks` | `u64` | `1800` | Epoch length; the active set is recomputed at multiples of it |
| `min_self_stake_mrsn` | `u64` | `1000` | Minimum self-stake to be eligible, in whole MRSN |
| `max_validators` | `usize` | `12` | Size of the active set (top by self + delegated stake) |
| `max_validators_height` | `u64` | `2127600` | From this height (at the next epoch boundary) the active set holds up to `max_validators_after` (`0` = off) |
| `max_validators_after` | `usize` | `50` | Size of the active set from `max_validators_height` |
| `unbonding_blocks` | `u64` | `7200` | Blocks before an exiting validator's self-stake is withdrawable |
| `jail_miss_bps` | `u64` | `2000` | Missed-slot share (basis points) above which an epoch counts as bad for a validator; from `restart_grace_height` it is jailed on its second bad epoch in a row (before that, on one) |
| `jail_min_slots` | `u64` | `5` | Minimum leader slots in the epoch before the miss share is judged |
| `rewards_to_operator_height` | `u64` | `1440000` | Height from which a validator's block reward is credited to its operator wallet instead of the node identity (`0` = never) |
| `jail_escalation_height` | `u64` | `1569600` | Height from which consecutive jails last 1, 2, 4, 8, 16, 24 epochs instead of always one (`0` = never) |
| `bench_height` | `u64` | `1569600` | Height from which a validator that missed 3 leader slots in an epoch (misses ≥ a tenth of its proposals) leaves the leader rotation until the epoch boundary (`0` = never) |
| `restart_grace_height` | `u64` | `3720600` | Height from which a validator is jailed only on its second bad epoch in a row; epochs without leader slots do not break the run. Absent from the canonical file: `0` there means the chain's built-in height, 3,720,600 on chain 131071 |
| `delegator_share_height` | `u64` | `3720600` | Height from which delegators earn `D / (S + D)` of their validator's block reward minus commission (S self-stake, D delegations). Absent from the canonical file: `0` there means the chain's built-in height, 3,720,600 on chain 131071 |

#### `token_economics`: Rewards & Supply

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_supply` | `string` | `"618970019642690137449562111"` | Supply cap, 2⁸⁹ − 1 wei ≈ 618.97M MRSN (Mersenne prime; hard ceiling) |
| `initial_reward_per_block` | `string` | `"2305843009213693951"` | Block reward, 2⁶¹ − 1 wei ≈ 2.3 MRSN (Mersenne prime) |
| `halving_interval` | `u64` | `33550336` | Blocks between reward halvings (5th perfect number, 2¹² × (2¹³ − 1)) |

#### `mersennet_orders`: MersennetOrders Precompile

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `initial_margin_bps` | `u64` | `0` | Initial margin requirement (bps) before the settlement switch |
| `maintenance_margin_bps` | `u64` | `0` | Maintenance margin (bps) before the settlement switch |
| `agent_delegation_height` | `u64` | `0` | Testnet: `1569600`. Agent keys (`setAgent` / `revokeAgent`) from this height |
| `price_scale_height` / `price_rescales` | `u64` / `[[market, scale]]` | `0` / `[]` | Testnet: `1569600`, `[[1,100],[4,100],[5,100]]`: MRSN, SOL and ARB rescaled to `priceScale` 100 ($0.01 ticks) in place |
| `frame_caller_height` | `u64` | `0` | Testnet: `1605600`. Precompiles authorise the calling frame (`msg.sender`) from this height |
| `settlement_height` | `u64` | `0` | Testnet: `1605600`. One collateral unit = one MRSN, PnL settlement, margin enforcement and keeper liquidations from this height |
| `settlement_initial_margin_bps` / `settlement_maintenance_margin_bps` | `u64` | `0` / `0` | Testnet: `1000` / `500`. Margins that apply from `settlement_height` (10% / 5% on the testnet) |
| `allow_unsigned_orders_rpc` | `bool` | `false` | Accept unsigned order mutations over RPC (devnets only; the public testnet requires signed transactions) |

#### `bridge`: Cross-Domain Bridge

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_queue_len` | `usize` | `10000` | Max pending bridge messages |

#### `zk`: Zero-Knowledge Proofs

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | `bool` | `false` | Enable ZK proof generation |
| `checkpoint_interval` | `u64` | `100` | Blocks between ZK checkpoints |

:::tip
Check the [Network Information](/getting-started/network-info/) page for current seed peer addresses.
:::

## Genesis Setup

Genesis is not a separate file: it is the `genesis` section of your `config.json`, defining initial accounts, validators, CLOB markets, and collateral assets. Every node derives the identical genesis state from it, which is why the section must be byte-for-byte compatible across the network.

- **Testnet (chain ID 131071)**: use the `config.json` from the [release bundle](https://mersennet.com/downloads/) (or `networks/testnet/config.json` in the repository); never edit its `genesis`, `engine.chain_id`, or `token_economics` sections.
- **Mainnet (chain ID 8191)**: `mainnet/genesis.json` in the repository holds the canonical parameters (published with the source; not yet launched).

## Node Modes

The `--mode` flag accepts `full`, `validator`, or `devnet`:

| Mode | Behavior |
|------|----------|
| `full` | Follows the chain, serves RPC/WS, relays transactions, and proposes and votes whenever this node's identity is in the active validator set. **Use this for the public testnet**, as the installer does. |
| `validator` | Identical to `full` (kept for the fleet's service units): there is no separate validator mode since the open validator set: registering your identity is what turns a node into a validator. |
| `devnet` | Local single-node demo chain. This is the default when `--mode` is omitted or misspelt: always pass `--mode full` explicitly for real deployments. |

```bash
# Full node (RPC enabled)
./target/release/mersennet --config config.json --mode full --rpc

# Validator
./target/release/mersennet --config config.json --mode validator
```

## Systemd Service (Production)

For production deployments, run the node as a systemd service with proper resource limits and security hardening. This is exactly what `sudo bash networks/testnet/install.sh` sets up; the steps below are the manual equivalent.

### Create a Dedicated User

```bash
sudo useradd --system --home-dir /var/lib/mersennet --shell /usr/sbin/nologin mersennet
sudo mkdir -p /var/lib/mersennet/{data,keys}
sudo chown -R mersennet:mersennet /var/lib/mersennet
```

### Service File

Create `/etc/systemd/system/mersennet.service`:

```ini
[Unit]
Description=Mersennet Full Node (testnet, chain 131071)
Documentation=https://docs.mersennet.com
After=network-online.target
Wants=network-online.target
# Wait for the data volume (install.sh --data-dir on a mounted disk) so the
# node never starts against an empty mountpoint on the root filesystem.
RequiresMountsFor=/var/lib/mersennet

[Service]
Type=simple
User=mersennet
Group=mersennet
WorkingDirectory=/var/lib/mersennet

ExecStart=/usr/local/bin/mersennet \
    --config /etc/mersennet/config.json \
    --mode full \
    --rpc

Restart=always
RestartSec=5
StartLimitInterval=200
StartLimitBurst=5

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=mersennet

# Security hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/mersennet
PrivateTmp=yes

# Resource limits
LimitNOFILE=65535
LimitNPROC=4096

# Environment
Environment="RUST_LOG=info"
Environment="RUST_BACKTRACE=1"

[Install]
WantedBy=multi-user.target
```

### Install and Start

```bash
# Copy binary
sudo cp target/release/mersennet /usr/local/bin/
sudo chmod +x /usr/local/bin/mersennet

# Copy config
sudo mkdir -p /etc/mersennet
sudo cp config.json /etc/mersennet/

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable mersennet
sudo systemctl start mersennet

# Check status
sudo systemctl status mersennet
sudo journalctl -u mersennet -f
```

### Log Levels

Control verbosity via the `RUST_LOG` environment variable:

```bash
# Default: info level
Environment="RUST_LOG=info"

# Debug networking issues
Environment="RUST_LOG=info,mersennet_network=debug"

# Trace EVM execution (very verbose)
Environment="RUST_LOG=info,mersennet::engine=trace"

# Quiet mode: warnings and errors only
Environment="RUST_LOG=warn"
```

## Log Interpretation Guide

Understanding node log messages helps diagnose issues quickly.

### Normal Operation

| Log Message | Meaning |
|------------|---------|
| `node identity loaded address=0x...` | Node keypair loaded successfully |
| `registered genesis validator address=0x...` | Validator registered from genesis config |
| `RPC listening on http://127.0.0.1:8545` | JSON-RPC server started |
| `gossip listener started` / `tcp snapshot listener started addr=…` | Peer-to-peer networking active (UDP gossip, TCP sync) |
| `block produced height=N txs=M gas=G` | This node proposed a block |
| `block finalized by 2/3 stake quorum height=N block_hash=0x…` | Block reached 2/3+ stake finality |

### Warning Signs

| Log Message | Meaning | Action |
|------------|---------|--------|
| `RESTORED STATE ROOT MISMATCH` | The restored state does not match the head block | Re-run the installer with `--reset-state`, unless you just did: then the head block's producer computed a different state root (see *Frequently asked*), nothing to do |
| `imported-block local state-root recompute differs from canonical` | A block's producer computed a different state root than your node | Nothing: your node keeps the network's state and follows the chain |
| `head not advancing, but no evidence the network is ahead` | Either the whole network is paused or this node has no peers and no reference RPC | Check `Peers` in `mersennet-check` and the explorer |
| `head has not advanced while the network moved on` | Head unchanged for 5 min while the network is ≥ 60 blocks ahead: the watchdog restarted the node (`systemctl show mersennet -p NRestarts`) | Nothing, unless it repeats; then send `journalctl -u mersennet -n 300` through the feedback form |

### Error Messages

| Log Message | Meaning | Action |
|------------|---------|--------|
| `failed to read config file` | Config path invalid or unreadable | Verify `--config` path and file permissions |
| `invalid address hex` | Malformed address in genesis config | Fix the hex address in config.json |
| `signing failed` | Node key corrupted or missing | Restore from backup or regenerate identity |
| `state lock poisoned` | Internal state corruption (panic recovery) | Restart the node; report if persistent |
| `INTERRUPTED COMMIT: the last block commit did not complete` | The node was stopped in the middle of a block write (an out-of-memory kill, a crash or a hard restart) and exits with code 78 | Nothing on an installed node: `mersennet-heal` restores the latest snapshot and starts it again. Otherwise re-run the installer with `--reset-state` |

## Monitoring Setup

Mersennet exposes Prometheus-compatible metrics at the `/metrics` endpoint on the RPC port.

### Available Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `mersennet_up` | Gauge | Node liveness (always 1 while running) |
| `mersennet_height` | Gauge | Latest committed block height |
| `mersennet_bft_finalized_total` | Counter | Blocks this node has seen finalized by a 2/3 stake quorum (the network's finality) |
| `mersennet_blocks_produced_total` | Counter | Blocks this node produced (producer only) |
| `mersennet_block_gas_used` | Gauge | Gas consumed in this node's latest produced block (producer only) |
| `mersennet_block_tx_count` | Gauge | Transaction count in this node's latest produced block (producer only) |
| `mersennet_block_execution_seconds` | Histogram | Block production duration (producer only) |
| `mersennet_base_fee_wei` | Gauge | EIP-1559 base fee at this node's latest produced block (producer only) |
| `mersennet_validators_active` | Gauge | Active validator count (producer only) |
| `mersennet_total_stake` | Gauge | Total stake of the active set, in MRSN (producer only) |
| `mersennet_mempool_size` | Gauge | Current mempool transaction count |
| `mersennet_mempool_rejected` | Counter | Rejected transactions by reason |
| `mersennet_rpc_requests` | Counter | RPC requests by method |
| `mersennet_rpc_errors` | Counter | RPC errors by method and code |
| `mersennet_rpc_duration_seconds` | Histogram | RPC request duration |
| `mersennet_orders_submitted` | Counter | Orders submitted to order book |
| `mersennet_orders_filled` | Counter | Orders fully filled |
| `mersennet_trades_executed` | Counter | Trade fills executed |
| `mersennet_markets_active` | Gauge | Active markets count |

Metrics marked *producer only* appear only on a node that produces blocks (a validator in the active set), from its first block after a start; a full node does not export them. A producing node also exports `mersennet_consensus_*` and `mersennet_slashing_events` counters from an internal check of its own block: they do not measure the network's finality, use `mersennet_bft_finalized_total`.

### Prometheus Configuration

Add the following scrape target to your `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'mersennet'
    scrape_interval: 15s
    metrics_path: '/metrics'
    static_configs:
      - targets: ['localhost:8545']
        labels:
          chain: 'mersennet-testnet'
          node: 'validator-01'
```

### Grafana Dashboard

Connect Grafana to your Prometheus instance and create dashboards for:

- **Block Production**: Height over time, block execution duration, gas usage trends
- **Consensus Health**: Finalization rate (`mersennet_bft_finalized_total`), and on a validator its produced blocks and the active validator count
- **Mempool**: Pool size, rejection rate, gas price distribution
- **Network**: Peer count, P2P message rates
- **MersennetOrders**: Order submission rate, fill rate, active markets

Network health is also observable without running your own stack: the [explorer's Network page](https://explorer.mersennet.com/network) shows live validator status, block cadence, and peer counts.

### Alerting Rules

Recommended Prometheus alert rules:

```yaml
groups:
  - name: mersennet
    rules:
      - alert: NodeDown
        expr: up{job="mersennet"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Mersennet node is down"

      - alert: BlockProductionStalled
        expr: increase(mersennet_height[5m]) == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "No blocks produced in 5 minutes"

      - alert: HighMempoolSize
        expr: mersennet_mempool_size > 8000
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Mempool approaching capacity"

```

## Backup and Restore

### What to Back Up

Paths below follow the canonical config (relative to the node's working directory, `/var/lib/mersennet` under systemd):

| Path | Contents | Critical? |
|------|----------|-----------|
| `keys/node_key.json` | Node identity keypair (validator signing key) | **Yes**, loss means new identity |
| `data/peers.json` | Known peer addresses | No, peers rediscovered on restart |
| `data/state/` | Full chain state (accounts, storage, blocks) | Yes; loss is fixed by re-running the installer with `--reset-state` (snapshot restore, 10 to 20 minutes) |
| `config.json` | Node configuration | Yes, keep in version control |

### Backup Procedure

```bash
# Stop the node first to ensure consistent state
sudo systemctl stop mersennet

# Create timestamped backup
BACKUP_DIR="/backups/mersennet/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"
cp -r /var/lib/mersennet/keys /var/lib/mersennet/data "$BACKUP_DIR/"
cp /etc/mersennet/config.json "$BACKUP_DIR/"

# Restart the node
sudo systemctl start mersennet
```

### Restore Procedure

```bash
# Stop the node
sudo systemctl stop mersennet

# Restore from backup
BACKUP_DIR="/backups/mersennet/20260101-120000"
rm -rf /var/lib/mersennet/data /var/lib/mersennet/keys
cp -r "$BACKUP_DIR/data" "$BACKUP_DIR/keys" /var/lib/mersennet/
chown -R mersennet:mersennet /var/lib/mersennet

# Start the node: it will catch up from the restored height
sudo systemctl start mersennet
```

:::caution
Never run two nodes with the same `node_key.json` simultaneously: both would sign blocks as the same validator (double-signing, for which penalties are planned before mainnet).
:::

## Troubleshooting

### Common Issues

#### Node won't start

| Symptom | Cause | Solution |
|---------|-------|----------|
| `failed to read config file` | Config path wrong or missing | Check `--config` path; ensure file exists and is valid JSON |
| `address already in use` | Port conflict (8545, 8546, or 30303) | Stop conflicting process or change port in config |
| `permission denied` | File/directory permissions | `chown -R mersennet:mersennet /var/lib/mersennet` |
| `failed to install Prometheus metrics exporter` | Duplicate recorder initialization | Ensure only one node instance is running |

#### Node not producing blocks

| Symptom | Cause | Solution |
|---------|-------|----------|
| No `block produced` logs | Not registered as validator | Stake MRSN and verify your node key matches |
| Only importing blocks | Node is syncing | Wait for sync to complete to chain tip |

#### Peer connection issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| 0 connected peers | Firewall blocking port 30303 | Open TCP/UDP 30303 in firewall |
| Peers connect then disconnect | Chain ID mismatch | Verify `engine.chain_id` matches network (131071) |
| Slow block propagation | High network latency | Use peers geographically closer; check bandwidth |

#### High resource usage

| Symptom | Cause | Solution |
|---------|-------|----------|
| Memory well above the 8 GB recommendation and growing | State growth or a leak | Restart the service (`systemctl restart mersennet`) and report it via the feedback form with `journalctl -u mersennet -n 300` |
| CPU constantly at 100% | EVM execution or block production | Check for spam transactions; consider `gas_limit_per_block` adjustment |
| Disk filling up | Block history grows ~1.7 GB/day; most of it is `data/state/blobs` (see the FAQ) | Move the data dir to a larger volume: re-run the installer with `--data-dir /mnt/<volume>/mersennet` |

### Useful Commands

```bash
# Check node status
sudo systemctl status mersennet

# Follow logs in real time
sudo journalctl -u mersennet -f

# Check block height via RPC
curl -s http://localhost:8545 -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq

# Check connected peer count
curl -s http://localhost:8545 -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}' | jq

# Compare your height with the network (eth_syncing always returns false on Mersennet)
curl -s http://localhost:8545 -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq -r .result
curl -s https://rpc.mersennet.com -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq -r .result
# or simply: mersennet-check

# View Prometheus metrics
curl -s http://localhost:8545/metrics | grep mersennet_height

# Check disk usage
du -sh /var/lib/mersennet/data/state/
```

## Next Steps

- [Staking Guide](/validators/staking/): Stake MRSN and manage delegations
- [Monitoring & Alerts](/validators/monitoring/): Set up Prometheus and Grafana
- [Node Architecture](/architecture/node-architecture/): Understand the node internals
- [Consensus Mechanism](/architecture/consensus/): Deep dive into the BFT proof-of-stake consensus
