---
title: "Changelog"
description: "Notable Mersennet releases, protocol switches and ecosystem updates, newest first."
---

Notable milestones and updates for the Mersennet ecosystem.

---

## December 2026

### Terminal and Explorer

- **17 Dec 2026, terminal**: the market bar shows each asset's outside market price (Index); the [portfolio](https://trade.mersennet.com/portfolio) marks deposits and withdrawals on the result chart and shows the result of each day; referral links come with a QR code; the Telegram alerts bot also writes when a limit order fills. New API route: `/markets/index-prices`.
- **17 Dec 2026, one menu** on the terminal and the explorer: Trading, Earn, Protocol and Resources.
- **17 Dec 2026, explorer**: transaction lists show the real amount of an order, deposit or delegation, and [addresses](https://explorer.mersennet.com/accounts) can be sorted by activity or balance.
- **10 Dec 2026, terminal**: a new layout for the trade screen, sizes in USD, an order sheet for phones, and a leaderboard by real result (equity plus withdrawals minus deposits).

---

## November 2026

### The Network Heals Itself After a Split

- **30 Nov 2026, release `4550b8b`** (no protocol switch, no deadline; recommended for every validator and node operator; [install command](/validators/run-a-node/#step-2--install-one-command), x86-64 and ARM64). If part of the network loses contact with the rest for a while, the two parts keep producing blocks without finality. Until now, getting back to one chain after contact returned needed operators to reset their nodes; with this release the nodes agree on one chain by themselves within about a minute, and finality comes back. Nodes on older builds keep working alongside it. **For developers**: [`eth_getBlockByNumber`](/developers/rpc/methods/#eth_getblockbynumber) accepts `"finalized"` and `"safe"` (the latest block a 2/3 quorum finalized, never undone), plus `"earliest"` and `"pending"`.

### Precompile Calls from Contracts

- **24 Nov 2026, release `0b3596d`**, required before block 4,567,200 (Mon 30 Nov 2026, ~11:50 UTC; live estimate on the [upgrades page](https://explorer.mersennet.com/upgrades)). A consensus fix for how the order-book and staking precompiles handle calls made from contracts. Validators upgrade with the [install command](/validators/run-a-node/#step-2--install-one-command) (keys, identity and state are kept); a node still on an older build at that block falls out of step and is jailed. Wallets, traders and apps need to do nothing.

### Smaller Disks, Nodes That Heal Themselves

- **23 Nov 2026, release `e138c31`** (no protocol switch, no deadline; [install command](/validators/run-a-node/#step-2--install-one-command)). **Pruned mode**: with `--prune` a validator keeps the most recent 100,000 blocks; the installer rewrites the chain database down to that, from ~130 GB to about 3 GB in under a minute. The database (sled) leaves dead space behind as it runs, about half of a long-running node's disk; `mersennet-compact` rewrites it with only its live data, `--compact` does it for a node that keeps every block, and `mersennet-check` says when a pruned node is worth compacting again. **Forks heal on their own**: a node on a wrong branch asks its peers for the finality certificate and rolls back; two blocks competing at an unfinalized height resolve to the lower hash on every node; a node too far gone to roll back exits with code 6 and `mersennet-heal` restores the latest snapshot. **Syncing from genesis** (`--from-genesis`) works again past block 2,670,941: blocks of that era are checked against a built-in history checkpoint at block 4,264,001. **`eth_call` / `eth_estimateGas`** report a revert as JSON-RPC error 3 with the reason and the revert data (`mersennet_call` unchanged). Also: a stopping node waits up to 20 s for its head block to be finalized, so a restart no longer leaves it on an orphaned head.

### Restart Grace, Delegators' Full Share

- **6 Nov 2026, release `93cd5c1`**, required before block 3,720,600 (Tue 10 Nov 2026, ~12:00 UTC; live estimate on the [upgrades page](https://explorer.mersennet.com/upgrades)). At that block: one bad epoch (a restart, an upgrade, a short outage) no longer jails a validator, only a second bad epoch in a row does; delegators earn D / (S + D) of their validator's block reward before commission instead of D / (S + 2D), and what they were underpaid since 27 Oct 2026 is paid from the treasury; a block stamped earlier than its parent is invalid. Upgrading is the [install command](/validators/run-a-node/#step-2--install-one-command) again.
- **5 Nov 2026, network fees in MRSN and dollars** on the explorer, docs, faucet and order ticket, and the [Account summary](https://trade.mersennet.com/account) page: what a wallet made on trading, the maker vault, staking, its node and referrals.

---

## October 2026

### Bounded Mark Price, USDC Switch, Security Fork, MRSN/USD Repair

- **26 Oct 2026, bounded mark price and circuit breaker at block 3,102,100 (14:39 UTC)**, from release `9486125`. The mark moves at most 2% a block toward the median of the last trade, best bid and best ask; a mark at 3x (or a third of) the epoch's opening halts the market until a repair. Liquidations fill only within 5% of the mark, ARB/USD was relisted at its real price on $0.0001 ticks, and anyone can add MRSN to the insurance fund.

- **16 Oct 2026, test USDC stopped counting as margin at block 2,670,700 (11:13 UTC)**, from release `8db0944`. The test USDC is free to mint, so from that block it counts 0 toward margin and new deposits of it are refused; USDC already deposited can be withdrawn any time. One account whose margin was test USDC fell below maintenance at that block and was liquidated on the order book.
- **14-16 Oct 2026, faucet and WebSocket RPC down**, from 14 Oct 2026 20:11 UTC to 16 Oct 2026 06:20 UTC. The public RPC node's disk filled while it unpacked a state snapshot, and its node stopped; HTTP RPC and trading kept running on the second origin. The node now keeps the published snapshot packed, and a watchdog restarts any node whose RPC stays silent for three minutes.
- **15 Oct 2026, security fork at block 2,623,500**, from release `beaaba3`. From that block every node checks the signature on every transaction in a block and that the block's hash matches its contents; a resting order whose owner cannot cover the fill is cancelled instead of blocking the book; orders priced more than 10× from the last trade are refused.
- **13 Oct 2026, release `8db0944`**, required before block 2,670,700: a liquidation closes positions with a market order; after the 8 Oct 2026 repair, liquidations applied in a different order on some nodes left their accounting 26 units apart, and a one-off correction in blocks 2,554,100-2,850,900 brings every node back to one value; and the USDC switch above.
- **8 Oct 2026, MRSN/USD repaired at block 2,324,700**, from release `fedfe99`. On 6 Oct 2026 a sweep through the thin MRSN/USD book left its last trade, and so the mark of every MRSN/USD position, at about 143× the market price. At the repair block every node cancelled the MRSN/USD orders outside \$34.50-\$345, re-entered the positions opened on the broken book at \$115 and reset the mark to \$115. The Maker Vault reopened deposits at 10:20 UTC.
- **Faucet, 14 Oct 2026**: up to three claims per address every 24 hours, whatever the connection; the page shows which claims are used and when the next one opens.
- **Community, 14 Oct 2026**: the Discord server is open at [discord.gg/mersennet](https://discord.gg/mersennet).
- **Docs, 14 Oct 2026**: search works; [Run a Node](/validators/run-a-node/) has a Maintenance step and moving a node to a new VPS.
- **Telegram alerts bot, 14 Oct 2026**: confirms a validator's upgrade once its node answers on the current release, and reports an upgrade that goes wrong (another build, behind, silent).

---

## September 2026

### Open Validator Set, Snapshot Sync, Verified Node Runners

- **30 Sep 2026 release: up to 50 validators from block 2,127,600 (Sat 3 Oct 2026, ~16:00 UTC; live estimate on the [upgrades page](https://explorer.mersennet.com/upgrades))**. Validators must be on it before then. The active set grows from 12 to 50 at that epoch boundary, so every registered validator with the minimum self-stake produces blocks; ranking by stake still decides if more than 50 register. **Memory**: the state database's page cache is bounded (`engine.state_cache_bytes`, 512 MiB by default, instead of the storage library's default). **Fee-share fix**: since block 1,969,200 a producing node credited the proposer's 25% share of its own blocks' base fees to the wrong operator, so each validator's local state drifted slightly from the network's; the chain and its blocks were never affected. Fixed on the producing side; validators re-run the installer with `--reset-state` once after upgrading. **Relay fix**: a node kept re-sending a pending transaction without its signed envelope once an internal cache had cleared itself, so peers dropped it; on 29 Sep 2026 this stranded the market maker and stopped fills from 17:03 to 17:52 UTC. The envelopes of transactions still waiting are now kept. `mersennet_validatorSet` adds `params.maxValidatorsHeight` / `params.maxValidatorsAfter`.
- **27 Sep 2026, the terminal is open source.** [`mersennet/trade`](https://github.com/mersennet/trade) (terminal, API, indexer, market-making bots) is public under the Business Source License 1.1, like the node: run your own terminal, API or indexer against a Mersennet network freely; other networks need a commercial license; Apache-2.0 from 2030-09-30. Contributions need the CLA in the repository. Same day, from community feedback: exact point totals with progress measured against the next tier's threshold, uniform two-decimal delegation columns, a copy button on the node upgrade command, a bolder upgrade notice, "Sep" everywhere. State snapshots are now taken on an app host and mirrored to the public RPC node, which no longer restarts four times a day.
- **29 Sep 2026, two consensus switches live at block 1,969,200 (16:40 UTC)**, from release `9be4f83`. **Order-book errors as reverts**: a refused order-book or staking call returns its reason (`Error(string)`) and charges 20k gas instead of the whole limit; `eth_call` returns the reason too. **Gas-price floor and fee split**: the base fee never falls below 1 gwei; of what each block collects 50% goes to the protocol treasury, 25% to the block proposer, 25% is burned ([details](/architecture/tokenomics/#transaction-fees)). Also in this release: rewards and fee shares are credited so that an account first seen through an RPC balance query still exists on every node (a latent state-root divergence).
- **26 Sep 2026 release `b7c75ff`** (operational, no consensus change): a graceful restart can no longer orphan a block: the node stops producing the moment shutdown is requested and waits for an in-flight block to reach its peers. `mersennet --help` prints the options; unknown arguments are rejected; the binary no longer starts the developer devnet demo when run without a configuration. The market maker now sizes its quotes to the Maker Vault's collateral and backs off when its orders revert on chain; the vault manager pushes deposits in whole MRSN (a rounding bug had left them idle since the settlement switch). New public health check `GET /api/v1/health/exchange` (fills, order-book revert ratio, maker quoting, vault collateral, indexer lag) on the [status page](https://status.mersennet.com); the explorer's Network page shows the 24 h transaction success rate.
- **Exchange pause, 20-25 Sep 2026**: from the settlement switch (Sun 20 Sep 2026 16:29 UTC) until Fri 25 Sep 2026 19:00 UTC no trade printed. The market maker quotes for the Maker Vault, whose collateral was 450 MRSN, with sizes designed for a far larger account; under the new 10% initial margin every one of its orders was refused, and the refused orders (about 530,000 a day) made up 91% of the chain's transactions. Chain, wallets and user orders were unaffected; the vault's depositors kept their MRSN. Fixed by the changes above plus a 1,000,000 MRSN seed deposit from the market-making treasury (shown on the vault page; it earns no LP points).
- **25 Sep 2026 release `1185154`**: a node whose block record at its persisted height is missing (field report on `f67d812`: `persisted_height=487`, `FORK DETECTED height=488` forever, surviving `--reset-state`) now announces it at startup and fills the record from block-sync instead of refusing every block at the next height. redb backend: interrupted-commit marker, state directory created on first start, a warning when redb is configured over a restored sled snapshot. `mersennet_validatorSet` reports `selfStake` as the self-bonded amount and adds `votingStake`.
- **Permissionless validator registration** from block 1,348,200: `registerValidator` on the staking precompile with 1,000 MRSN self-stake and a node-key proof; the top 12 by self + delegated stake form the active set at every hourly epoch; jailing for missed slots (no slashing), exits with ~4 h unbonding, key rotation. One-click registration on the terminal's staking page. New RPCs `mersennet_validatorSet`, `mersennet_nodeIdentity`.
- **Fork choice by finality**: a node that applied a block finality later overruled rolls back and follows the canonical chain automatically. Large blocks are delivered over TCP (UDP gossip could not carry blocks above ~25 transactions), and block-sync rotates peers.
- **Snapshot bootstrap**: fresh installs restore a signed, SHA-256-verified state snapshot and are in sync in about a minute instead of replaying the chain. Signed release bundles (ed25519) and the `mersennet-check` health tool.
- **Verified node runners**: a node signs its operator's wallet; verification is automatic within ~10 minutes; 500 points a day; verified nodes appear on the explorer's Network page.
- Second public RPC node with automatic failover; state snapshots every 6 hours with snapshot-based auto-heal on the fleet.
- **First outside validator** registered and produced its first epochs on 15 Sep 2026; the incident it exposed (a restarted node forgot the open set until the next boundary) is fixed: the active set is restored on startup. **Every block is also pushed over TCP** (UDP fragments can be dropped by some providers). **Leader failover round 8 s** (was 19 s). **Escalating jail** for consecutive offences from block 1,569,600 (Sat 19 Sep 2026 19:23 UTC): 1, 2, 4, 8, 16, 24 epochs.
- **Rewards to the operator wallet** from block 1,440,000 (16 Sep 2026): a validator's block reward is credited to the wallet that registered it instead of the node key. **Large transactions over TCP**: transactions that do not fit a UDP datagram (contract deployments near the 24 KB code limit) are delivered peer-to-peer like large blocks. Node builds report their git sha in `web3_clientVersion` (`Mersennet/0.7.0-f67d812` on the current release). **Every node proposes and votes while it is in the active set**: a registered community node joins at the epoch boundary without a restart or mode switch. **Compact gossip encoding** from block 1,440,000 (base64 payloads, ~2.8× less bandwidth; nodes older than release `9e3a508` cannot follow past that height; re-run the installer).
- **Trade terminal, 17 Sep 2026**: Stop, Stop-limit, Trailing stop and TWAP orders (armed in the browser, executed as signed orders when triggered), Scale ladders; referral points (10% of referee trading points, wallet-signed attribution) and a weekly sprint (top 3 by volume, 3,000 / 2,000 / 1,000 bonus points); leaderboard Points board; truthful fee display (no trading fees on the testnet); self-hosted fonts, static announcement line, AA-contrast labels, phone-sized touch targets and a full-height mobile order sheet; `/api/v1/stats` aggregates cached (was 0.9-1.9 s per call). Market-maker and taker bots tuned so candles no longer span three ticks; automated test markets hidden from the market list.
- **Planned, not yet released: full-history RPC**. `eth_getBlockByNumber`/`ByHash`, `eth_getTransactionByHash`, `eth_getTransactionReceipt` and `eth_getLogs` will answer for every block a node holds on disk (today: only the most recent ~2,000 blocks, so a wallet asking for a receipt an hour later gets `null`); a persisted hash index will be built in the background after upgrade (whole chain in ~5 minutes); `eth_getLogs` will span up to 2,000 blocks per call.
- **18 Sep 2026 release, active from block 1,605,600 (Sun 20 Sep 2026, ~16:30 UTC; live estimate on the [upgrades page](https://explorer.mersennet.com/upgrades))**: **Settlement.** One collateral unit becomes **one MRSN** (`depositCollateral(100)` escrows 100 MRSN; balances from before the switch are divided by 10¹⁸ once; they were wei-backed units), **realized PnL is settled into collateral at every fill** (previously it was tracked per position but never paid: a profitable close left collateral unchanged), **10% initial margin** (10× max) and **5% maintenance with keeper liquidations**: anyone can call `liquidate(address)`; the account's positions are closed on the book, its PnL settles, a 1% fee on the closed notional is split between the keeper and the insurance fund, and the fund covers what the collateral could not (`mersennet_orders_getLiquidatable` feeds keepers; the network runs one). Reducing a position is always allowed, however deep under water. **Self-trade prevention** (your own resting order is cancelled rather than filled: no printing volume against yourself), and a `badDebt` counter for losses that exceed an account's collateral. New RPC `mersennet_orders_getProtocol` reports every CLOB switch and parameter. The maker vault was redeployed for the new units at `0xe77F94c4Bf7D6d2E2371aFdE440a0b9b8a567725` (the first deployment was retired before it held a deposit). Also: the CLOB and staking precompiles authorise on the **call frame's caller** (`msg.sender`) instead of the transaction origin. Found while wiring the maker vault: a contract calling the precompile acted as whoever sent the transaction, so contracts could not own order-book accounts, and any contract a user interacted with could have placed orders (or, after 19 Sep 2026, granted an agent) on that user's account. From the switch, contracts hold their own collateral and positions and the vault's deposits open. `mersennet_orders_getAgents` reports `frameCallerHeight`. Same-day app work: order-book grouping follows the market tick, price inputs step by the tick, "Place your first order" prefills a 1-unit market buy, LP points on the Points page and leaderboard, vault position on the portfolio, explorer depth refreshes live, validator tables show node builds, client-side errors are reported to ops.
- **17 Sep 2026 release, active since block 1,569,600 (Sat 19 Sep 2026 19:23 UTC; announced for ~19:00, 24 min late against the announcement, 2 s against the live estimate)**: **Agent delegation** on the CLOB precompile: `setAgent(agent, expiresAtBlock)` lets a second key place and cancel orders *as* the granting account (never deposit or withdraw); the terminal's one-click trading now runs on it, so orders, positions and history stay on your main wallet while a browser key signs silently (`mersennet_orders_getAgents`). **Finer ticks**: MRSN, SOL and ARB move to `priceScale` 100 ($0.01 ticks); resting orders, positions and last prices are rescaled in place at the switch and `mersennet_orders_getMarkets` exposes `priceScale`. **Maker vault** (`0xe77F94c4Bf7D6d2E2371aFdE440a0b9b8a567725`; deposits open at block 1,605,600): pool MRSN behind the market maker, shares at NAV, LP points (0.1 per MRSN-day), withdraw any time from the free reserve. **Launch dashboard** endpoint `/api/v1/stats/launch` (humans vs bots per day). Release notes and switch reminders are posted to Telegram automatically.
- **Benching (16 Sep 2026 build, active since block 1,569,600)**: a validator that misses 3 leader slots in an epoch leaves the leader rotation until the boundary, so the network spends three failover rounds on a dead leader instead of an hour of them; it keeps voting and its stake, and the boundary jails it as before. **Self-healing nodes**: a node whose head has not moved for five minutes while the network is 60+ blocks ahead exits and is restarted by systemd (`watchdog` config section; never fires on a network-wide halt). The redb storage backend now persists the validator registry like sled. The staking page and `mersennet-check` flag a node that is behind the current release, with the next protocol switch height.

## August 2026

### Fresh Genesis + Feature Release (testnet reset)

A coordinated testnet re-genesis shipping the largest feature batch since the consensus overhaul:

- **Delegated staking live** via the native staking precompile (`0x…0400`): `delegate`, `undelegate`, `claimRewards`, `withdrawUnbonded`, with per-validator commission and F1 reward accounting
- **Permissionless market listing**: anyone can call `createMarket(symbol, tickSize, lotSize)` on the CLOB precompile for a 100 MRSN listing fee
- **New order flags**: post-only and good-till-date (on-chain expiry) time-in-force, alongside GTC/IOC/FOK
- **Multi-collateral margin**: registered tokens (MockUSDC, the test USDC, live) accepted as margin collateral alongside native MRSN, with per-asset collateral weights
- **New RPC read methods**: `mersennet_orders_getMarkets`, `mersennet_orders_getAccount`, `mersennet_orders_getCollateralAssets`, `mersennet_orders_getTokenCollateral`, and the `mersennet_staking_*` family
- **Node hosting release**: canonical `networks/testnet` artifacts (genesis config, one-command install script, systemd unit), public bootnodes, and a full [Run a Node](/validators/run-a-node/) guide
- **Sync performance fix**: initial block sync improved from ~3 to ~450 blocks/s
- Foundation contracts redeployed at the **same addresses** (same deployer nonces)

## July 2026

### Consensus & Correctness Overhaul (testnet reset)

The largest protocol upgrade to date, requiring a coordinated testnet re-genesis:

- **Real networked BFT**: leader-gated block production (one elected validator per height, timeout failover), signed finality votes gossiped between nodes, 2/3-stake quorum finality
- **Content-committing block hashes**: every block hash binds `parent_hash`, `timestamp`, transaction root, state root, and receipts root; imports verify the hash-link
- **Standard Ethereum transactions**: EIP-155 / typed-envelope RLP is canonical: MetaMask and ethers.js work out of the box, and the wallet-computed hash is the on-chain hash
- **Consensus-routed CLOB**: every order, cancel, and collateral deposit is a mined precompile transaction, so the order book is identical on every node and fills are on-chain events
- **SP1 proofs on every block** (development prover), gossiped and verified across the network, labeled honestly in the explorer

### Trading Goes Live End-to-End

- [trade.mersennet.com](https://trade.mersennet.com): live order books on 5 perp markets (MRSN, BTC, ETH, SOL, ARB), real trade tape, candles built from on-chain fills, realistic 8-hour funding
- Wallet flow verified end-to-end: faucet → signed transfer → collateral deposit → order resting on-chain
- Foundation contracts redeployed on the fresh chain: Multicall3, WMRSN, MockUSDC/USDT/DAI (see [Deployed Contracts](/resources/contracts/))

### Explorer & Docs

- Explorer serves pruned history from its indexer, labels development proofs, and decodes CLOB trade events in every block
- Docs updated for consensus-routed orders, current contract addresses, and the live network parameters

---

## March 2026

### DeFi Experiments (retired)

Uniswap V2- and V3-style AMM deployments were trialed on the previous testnet chain. They were retired in the July 2026 reset. Trading now happens on the native [MersennetOrders CLOB](/architecture/order-book/).

### Block Explorer Upgraded

- Token balance display for addresses
- ABI decoding for verified contract interactions
- Improved contract verification UI

---

## February 2026

### Testnet Launch

Mersennet testnet launched with BFT proof-of-stake consensus.

- 4-validator network plus a public RPC full node
- Chain ID 131071, EVM Shanghai compatibility
- JSON-RPC and WebSocket endpoints live
- Testnet faucet deployed at [https://faucet.mersennet.com](https://faucet.mersennet.com)
- Foundation contracts deployed: Multicall3, WMRSN, MockUSDC, MockUSDT, MockDAI

---

## January 2026

### Documentation Site Launched

- Getting Started guides (network info, wallet setup, faucet, first transaction)
- Developer documentation (Hardhat, Foundry, ERC-20, contract integration)
- Validator guides (run a node, staking, monitoring)
- Architecture deep-dives (consensus, node architecture, EVM compatibility, MersennetOrders)
- Live at [https://docs.mersennet.com](https://docs.mersennet.com)
