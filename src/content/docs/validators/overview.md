---
title: "Validator Overview"
description: "What Mersennet validators do: produce and vote on blocks, earn rewards by stake, and stay in the active set; how to join."
---

Validators are the backbone of Mersennet. They run full nodes, participate in consensus, produce blocks, and earn block rewards in proportion to their stake. This guide explains what validators do, how the Proof-of-Stake consensus works, and what you need to become one.

## What Validators Do

Validators perform three critical functions:

1. **Block Production**: Validators take turns proposing new blocks containing transactions, order submissions, and state updates. The proposer is selected by deterministic round-robin over the sorted active set (minus benched validators, since block 1,569,600): `validators[(height + round) mod count]`, where `round` advances only on leader timeout.

2. **Consensus Participation**: All validators participate in BFT (Byzantine Fault Tolerant) consensus. Each validator re-executes every proposed block and gossips a signed finality vote for its hash; a block is finalized when votes covering more than 2/3 of total stake have been observed.

3. **Network Security**: By staking MRSN tokens, validators have economic skin in the game. Equivocation (signing two blocks at one height) is slashed; downtime is not: a validator that misses its leader slots is benched and then jailed, which keeps the leader rotation live without costing anyone stake.

## Proof-of-Stake (leader-gated BFT)

Mersennet uses stake-weighted BFT consensus with the following characteristics:

| Aspect | Description |
|--------|-------------|
| **Proposer Selection** | Deterministic round-robin over the validator set, with round-based failover if the leader misses its slot. |
| **Voting Power** | Proportional to staked MRSN. One validator with 2M MRSN has twice the voting power of a validator with 1M MRSN. |
| **Finality Threshold** | >2/3 of total stake must sign a finality vote for a block to be finalized. |
| **Block Time** | ~2 seconds per block. |

:::note
Delegated staking is live via the MersennetStaking precompile at
`0x0000000000000000000000000000000000000400`: any MRSN holder can `delegate`
to a validator, earn a share of its rewards (minus commission), and
`undelegate` / `withdrawUnbonded` after the unbonding period. See the
[Staking Guide](/validators/staking/) for details.
:::

## Block Production

Each block is produced by a single **proposer**, the validator selected for that height. The proposer:

1. Collects transactions from the mempool
2. Executes EVM transactions and MersennetOrders operations
3. Applies state transitions
4. Broadcasts the proposed block to other validators

Other validators re-execute the block and gossip signed votes. Once 2/3+ of stake has voted for its hash, the block is **finalized** and irreversible. There are no chain reorganizations for finalized blocks.

## Earning Rewards

Validators earn **block rewards** in MRSN, distributed proportionally to stake:

```
validator_reward = (block_reward × validator_stake) / total_stake
```

- **Initial reward**: ≈2.3 MRSN per block (2⁶¹ − 1 wei)
- **Halving**: Every 33,550,336 blocks (~2.1 years at ~2 s blocks), the reward halves
- **Distribution**: The validator's share is credited directly each block to the **operator wallet** (from block 1,440,000; the node identity before that), with no claiming required; delegator rewards accrue in the staking precompile and are collected via `claimRewards`

The more stake you have (your own + delegations), the larger your share of each block's reward, and the higher your ranking in the active set (top 12 at each epoch of 1,800 blocks, ~1 h; top 50 from block 2,127,600, Sat 3 Oct 2026).

## Slashing, benching and jailing

Only **equivocation** costs stake. Downtime is never slashed; it is handled by benching and jailing:

| Offense | Penalty | Consequence |
|---------|---------|-------------|
| **Equivocation (double-signing: two blocks at one height)** | 5% of stake (base) | **Tombstoned**, permanently banned from the validator set |
| **3 missed leader slots in an epoch** (since block 1,569,600) | none | **Benched**: out of the leader rotation for the rest of the epoch; still voting, stake untouched |
| **Downtime (>20% of leader slots missed in an epoch, or benched)** | none | **Jailed** for the next epoch, then back automatically. From block 1,569,600 consecutive jails escalate: 1, 2, 4, 8, 16, 24 epochs; one clean epoch resets the count |

A tombstoned validator cannot rejoin the network. Downtime costs the epochs out of the set and the rewards not earned; see [Become a Validator](/validators/become-a-validator/#parameters-testnet).

:::caution
Never run the same validator key on multiple nodes. Double-signing occurs when two nodes with the same key sign different blocks at the same height: this will get you tombstoned.
:::

## Requirements Overview

Before running a validator, ensure you meet:

| Category | Requirement |
|----------|-------------|
| **Hardware** | Minimum 2 cores / 4 GB RAM / 200 GB SSD; recommended 4 cores / 8 GB / 300 GB SSD ([why](/validators/run-a-node/#step-1--get-a-server)); 10 Mbps+ with UDP and TCP 30303 open |
| **Software** | 64-bit Linux, glibc 2.34+ (Ubuntu 22.04+ / Debian 12+) for the [release bundle](https://mersennet.com/downloads/); Rust 1.88+ only if building from source (once the repository is published) |
| **Stake** | 1,000 MRSN self-stake to register (open set since block 1,348,200); the top 12 by self + delegated stake are active (50 from block 2,127,600), recomputed every hour; see [Become a Validator](/validators/become-a-validator/) |
| **Operational** | 24/7 uptime, monitoring, key management, backup procedures |

See [Run a Node](/validators/run-a-node/) for the install and [Become a Validator](/validators/become-a-validator/) for registration.
