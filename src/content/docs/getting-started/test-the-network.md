---
title: "Test the Network"
description: "The one-page guide to the Mersennet public testnet: get MRSN, trade on the native order book, run a node, become a validator, delegate, build, and earn points: every part is open to test."
---

Everything on the Mersennet testnet is open to anyone: trading, staking, the validator set, node running, points. This page is the map. Each step takes minutes, links go to the detailed guide, and nothing here has monetary value: it is a test network that may be reset.

| I want to… | Time | Needs | Go |
|---|---|---|---|
| Get testnet MRSN | 1 min | a wallet | [1. Faucet](#1-get-testnet-mrsn) |
| Trade perpetuals on the on-chain order book | 5 min | MRSN | [2. Trade](#2-trade) |
| Run a full node | about 30 min | a Linux server | [3. Run a node](#3-run-a-node) |
| Produce blocks as a validator | 5 min after step 3 | 1,000 MRSN | [4. Become a validator](#4-become-a-validator) |
| Earn a share of block rewards without a server | 2 min | MRSN | [5. Delegate](#5-delegate) |
| Deploy a contract | 10 min | Hardhat or Foundry | [6. Build](#6-build) |
| See what my participation earned | - | - | [7. Points](#7-points) |

## 1. Get testnet MRSN

Add the network to your wallet ([Wallet Setup](/getting-started/wallet-setup/): chain ID `131071`, RPC `https://rpc.mersennet.com`) and claim **1,000 MRSN per hour** (+1 for gas, so one claim covers a validator bond) at [faucet.mersennet.com](https://faucet.mersennet.com). Mock stablecoins for contract testing are on the same page. Details: [Get Testnet MRSN](/getting-started/faucet/).

## 2. Trade

[trade.mersennet.com](https://trade.mersennet.com) is a perpetuals terminal on the **native order book** (precompile `0x…0100`): deposit MRSN as collateral (test USDC stopped counting as margin at block 2,670,700 on 16 Oct 2026), place limit or market orders, long or short with leverage. Matching and settlement are atomic on-chain: no sequencer, no off-chain matcher. Market makers quote live prices, so books are usually two-sided. Guide: [Mersennet Trade](/ecosystem/trade/).

## 3. Run a node

One command on any Ubuntu 22.04+ / Debian 12+ server (4 vCPU, 8 GB RAM and a 300 GB SSD recommended, 200 GB at least: [hardware](/validators/run-a-node/#step-1--get-a-server)):

```bash
curl -fsSL https://mersennet.com/downloads/install.sh | sudo bash -s -- --operator 0xYOUR_WALLET
```

The installer verifies the signed release, restores the latest state snapshot and starts a hardened systemd service; the node is in sync in minutes. `--operator` is your wallet: the node signs a statement naming it, the network verifies your node automatically within about ten minutes, and it appears on the [explorer's Network page](https://explorer.mersennet.com/network) with your badge. Check it any time with `mersennet-check`. Guide: [Run a Node](/validators/run-a-node/).

## 4. Become a validator

The validator set is **permissionless** since block 1,348,200 (Mon 14 Sep 2026, 09:32 UTC). With your node verified, open [trade.mersennet.com/staking](https://trade.mersennet.com/staking) with the operator wallet, choose a self-stake of at least **1,000 MRSN** (one faucet claim) and press **Bond & register**. From the next hourly epoch your node signs blocks and earns block rewards.

- Up to **50** validators are active, ranked by self-stake + delegations (the limit was 12 until block 2,127,600, Sat 3 Oct 2026); the rest are on standby.
- Miss more than **20%** of your leader slots in two epochs in a row and you sit out the next one: since block 3,720,600 a single bad epoch (a restart, an upgrade) does not jail you, and an epoch is judged only when you had at least 5 leader slots in it or were benched. Since block 1,569,600, three or more missed slots that are also at least a tenth of the slots you proposed bench you for the rest of the epoch, and consecutive jails escalate 1, 2, 4, 8, 16, 24 epochs. Downtime is never slashed (a validator that misses too many slots is jailed); penalties for double-signing are planned before mainnet.
- Leave with one click; self-stake unbonds in **7,200 blocks (~4 h)**.
- **Keep the node on the current release.** Consensus rules change at announced heights ([schedule](/getting-started/network-info/#protocol-upgrades)); the staking page shows *upgrade required* next to your node when it is behind, and the upgrade is the install command again.

Full parameters, lifecycle and the raw precompile calls: [Become a Validator](/validators/become-a-validator/).

## 5. Delegate

No server? Delegate MRSN to any validator on the [staking page](https://trade.mersennet.com/staking): you earn its block rewards minus commission, claim any time, and your stake counts toward its ranking. Undelegating unbonds in ~4 hours. Guide: [Staking](/validators/staking/).

## 6. Build

The EVM runs Prague rules and Solidity tools work unchanged: Hardhat, Foundry, ethers and viem. On this testnet `block.timestamp`, `blockhash` and `block.coinbase` do not yet return what Ethereum returns, so contracts that depend on time or block hashes do not behave as on Ethereum yet; a coming release changes this ([details](/resources/faq/#does-the-evm-behave-exactly-like-ethereum)). Deploy in ten minutes with the [Hardhat](/developers/quick-start/hardhat/) or [Foundry](/developers/quick-start/foundry/) quick start, call the order book from Solidity ([DeFi integration](/developers/contracts/defi-integration/)), or use the [JSON-RPC](/developers/rpc/methods/) and [SDKs](/developers/sdks/javascript/).

## 7. Points

Season 1 points on [trade.mersennet.com/points](https://trade.mersennet.com/points) track participation:

- **Trading**: 1 point per $1 traded: the taker and the resting maker of every fill each earn its notional (bots excluded), up to 100,000 USD of volume per wallet per UTC day.
- **Node running**: 500 points a day per operator wallet while its verified node is online (one node counts per operator).
- **Liquidity**: 0.1 LP point per MRSN per day deposited in the [maker vault](https://trade.mersennet.com/vault); see [Maker Vault](/ecosystem/maker-vault/).
- **Referrals**: the referrer earns 10% of each referee's trading points; nothing is deducted from the referee.
- **Weekly sprint**: the top 3 traders by volume (both sides of each fill) each week earn 3,000 / 2,000 / 1,000 bonus points.

The [leaderboard](https://trade.mersennet.com/leaderboard) ranks traders and shows the sprint standings. Rates, tiers, fair-play rules and the bug bounty: [Points: Season 1](/getting-started/points/).

## Is it up?

[status.mersennet.com](https://status.mersennet.com/status/mersennet) shows live uptime of the RPC (several origins with automatic failover), explorer, faucet, terminal and the snapshot server, and any incident in progress. Something wrong or confusing? Ask in the official Telegram chat [t.me/Mersennet](https://t.me/Mersennet), or use the terminal's [feedback form](https://trade.mersennet.com/feedback): both go straight to the team.
