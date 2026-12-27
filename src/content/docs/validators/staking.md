---
title: "Staking Guide"
description: "Staking on Mersennet: self-stake and delegation, reward split and commission, unbonding, benching and jailing (downtime is never slashed)."
---

Staking is how you participate in Mersennet consensus and earn rewards. This guide covers how staking works, rewards, unbonding, and slashing conditions.

## How Staking Works

In Mersennet's Proof-of-Stake model (leader-gated BFT):

1. **Validators** stake MRSN to join the validator set and produce blocks.
2. **Voting power** is proportional to stake.
3. **Block rewards** are distributed to all active validators proportionally to their stake.

## Delegated Staking (Live)

Delegation (staking MRSN with an existing validator without running a node) is **live on the testnet** via the `MersennetStaking` precompile at `0x0000000000000000000000000000000000000400`:

| Function | Effect |
|----------|--------|
| `delegate(address validator, uint256 amount)` | Bond `amount` wei of MRSN to a validator's pool |
| `undelegate(address validator, uint256 amount)` | Start unbonding; principal stops earning immediately |
| `claimRewards(address validator)` | Claim accrued rewards to your balance |
| `withdrawUnbonded()` | Withdraw principal whose unbonding period has elapsed |
| `registerValidator(address identity, uint256 selfStakeWei, uint256 commissionBps, bytes proof)` | Register your node as a validator (open set) |
| `addSelfStake(address identity, uint256 amountWei)` | Top up a validator's self-stake |
| `unregisterValidator(address identity)` | Leave the set at the next epoch; self-stake unbonds |
| `rotateValidatorKey(address identity, address newIdentity, bytes proof)` | Switch the block-signing key at the next epoch |

Delegators earn a share of the validator's block rewards (minus validator commission) under an F1-style accounting model. The [explorer's Validators page](https://explorer.mersennet.com/validators) shows each validator's delegated total and commission, and any address page shows its delegations, pending rewards, and unbonding entries. Read methods: `mersennet_staking_getValidators`, `mersennet_staking_getDelegation`, `mersennet_staking_getUnbonding` (see the [RPC reference](/developers/rpc/methods/)).

:::tip[The validator set is open]
Since block 1,348,200 anyone can register a node as a validator. Delegated stake counts toward a validator's ranking: up to 50 validators, ranked by self-stake + delegations, form the active set at each epoch (1,800 blocks, ~1 h; 12 before block 2,127,600, 3 Oct 2026). See [Become a Validator](/validators/become-a-validator/).
:::

## Minimum Stake

A validator's minimum **self-stake** is **1,000 MRSN** on the testnet (`validator_set.min_self_stake_mrsn`). Delegations have no minimum beyond a non-zero amount. Mainnet values will be published with the mainnet parameters.

## Rewards

Block rewards are distributed **proportionally to stake**:

```
validator_reward = (block_reward × validator_stake) / total_stake
```

- **Initial block reward**: ≈2.3 MRSN per block (2⁶¹ − 1 wei)
- **Halving**: Every 33,550,336 blocks (~2.1 years at ~2 s blocks)
- **Crediting**: the validator's share is credited to its operator wallet every block; the delegators' share accrues in the staking precompile and is collected with `claimRewards` (one click on the staking page)

Illustration with four validators of 1M MRSN each (the live set, on the [explorer](https://explorer.mersennet.com/validators), adds community validators with smaller self-stakes, which earn in the same proportion):
- Total stake = 4M MRSN
- Block reward ≈ 2.3058 MRSN
- Each validator receives 2.3058 × (1M / 4M) = **≈0.5765 MRSN per block**

Block rewards are credited to the validator's **operator wallet** since block 1,440,000 (Wed 16 Sep 2026, 15:45 UTC; before that to the node identity); delegators receive their share minus the validator's commission.

## Unbonding Period

When you **unbond** (withdraw) staked MRSN:

1. A delegation stops earning and counting immediately; a validator's own self-stake keeps voting until the next epoch boundary after `unregisterValidator`.
2. Tokens enter an **unbonding queue** for a fixed number of blocks.
3. After the unbonding period, tokens are returned to your balance.

| Network | Unbonding Period |
|---------|------------------|
| **Testnet** | **7,200 blocks (~4 hours)**, the same for delegations and for a validator's self-stake after `unregisterValidator` |
| **Mainnet** | To be published with the mainnet parameters (expected weeks, not hours) |

:::note
Unbonding entries are not slashed on the current testnet; the period exists so that stake cannot leave the moment a validator misbehaves. Tokens are withdrawable once it completes.
:::

## Slashing Conditions

Downtime is never slashed: it is handled by benching and jailing (below). Penalties for double-signing are planned before mainnet.

### Double-Signing

| Aspect | Detail |
|--------|--------|
| **What** | Signing two different blocks at the same height |
| **Penalty** | Planned before mainnet |
| **Cause** | Running the same validator key on multiple nodes |

:::danger
Never duplicate your validator key across nodes: two nodes with one key sign different blocks at the same height.
:::

### Downtime (Missed Leader Slots)

| Aspect | Detail |
|--------|--------|
| **What** | Missing more than **20%** of your leader slots in **two epochs in a row** (an epoch is judged only if you had at least 5 slots, or were benched; since block 3,720,600, before that one such epoch was enough) |
| **Penalty** | **None on stake.** The first bad epoch is a warning (`lastEpochBad` in `mersennet_validatorSet`); after the second the validator is **jailed** for the following epoch and returns automatically; consecutive jails last 1, 2, 4, 8, 16 then 24 epochs (since block 1,569,600). Epochs without leader slots (jailed, standby) do not break the run, so a bad first epoch back from a jail jails again. Within an epoch, three missed leader slots that are at least a tenth of the slots it proposed **bench** it: out of the leader rotation until the boundary, still voting and still earning |
| **Cause** | Node offline, network issues, slow hardware |

Downtime is never slashed. While in the active set a validator earns its stake share of every block, whether or not it proposed it; downtime costs the proposer fee share of the blocks it misses and, once jailed, all rewards for the jailed epochs (~1 h each, escalating for repeat offences). Keep the node online and upgraded; `mersennet-check` and the staking page show your proposed/missed slots for the current epoch.

## Summary

| Topic | Summary |
|-------|---------|
| **Minimum stake** | 1,000 MRSN self-stake to register as a validator; any amount to delegate |
| **Delegation** | Stake with validators to earn rewards without running a node; counts toward their ranking |
| **Rewards** | Proportional to stake; credited automatically to the validator's operator wallet (from block 1,440,000) |
| **Unbonding** | 7,200 blocks (~4 h) on testnet; tokens locked until the period ends |
| **Slashing** | Downtime is never slashed: benched after 3 missed slots (at least a tenth of those proposed), jailed after a second bad epoch in a row (1, 2, 4, 8, 16, 24 epochs for repeats), no stake penalty. Penalties for double-signing (equivocation) are planned before mainnet |

For operational details, see [Validator Overview](/validators/overview/) and [Monitoring & Alerts](/validators/monitoring/).
