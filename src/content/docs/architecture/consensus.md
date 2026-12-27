---
title: "Consensus Mechanism"
description: "Leader-gated BFT proof-of-stake on Mersennet: one leader per height, every validator re-executes and votes, finality above 2/3 of stake, open set by epoch."
---

Mersennet uses **leader-gated BFT proof-of-stake**: one elected validator produces each block, every validator re-executes it, and signed finality votes gossip across the network until votes from more than 2/3 of the active stake finalize the height. A two-phase **HotStuff-2** pipeline is implemented in the node and benchmarked as the roadmap upgrade path; it is not live on the testnet. This document is a deep dive into how the live consensus works, from leader election to finalization and penalties.

## Overview

| Parameter | Value |
|-----------|-------|
| **Consensus** | Leader-gated BFT proof-of-stake, single elected leader per height (HotStuff-2 pipeline: roadmap, not live) |
| **Block Time** | ~2 seconds on the current testnet (configurable per network) |
| **Finality** | More than 2/3 of active stake (threshold ⌊2S/3⌋ + 1), signed votes gossiped per block |
| **Failover** | Timeout-based round rotation to the next leader (8 s per round since block 1,400,550; 19 s before); since block 1,569,600 a leader that missed 3 slots (at least a tenth of what it proposed) in an epoch is benched until the epoch boundary |
| **Implementation** | Rust |

## Validator Selection

Validators are nodes registered in the **open validator set** (permissionless since block 1,348,200) plus the four genesis validators. Voting power is proportional to stake:

```text
voting_power(validator) ∝ self_stake + delegated_stake
```

Token holders can **delegate** MRSN to any validator via the staking precompile (`0x…0400`), increasing its voting power and its ranking. Registration (`registerValidator`, minimum self-stake 1,000 MRSN on the testnet), exits and key rotations go through the same precompile; see [Become a Validator](/validators/become-a-validator/).

## Leader Election

Exactly one validator is elected to produce each block. Election is deterministic round-robin over the active set sorted by address, skipping validators benched for the rest of the epoch:

```text
leader(height, round) = validators[(height + round) mod validator_count]
```

- `round` starts at 0 for every height. If the elected leader fails to produce a block within the round timeout, every node independently advances to `round + 1`, which rotates leadership to the next validator: no coordinator required.
- Because the formula is pure, every node computes the same leader for the same `(height, round)`: non-leaders simply wait, import, and vote.

This gives:

- **Liveness under failure**: A crashed leader delays its height by one timeout, then the next validator takes over.
- **Fair rotation**: Each validator leads an equal share of heights.
- **Determinism**: No leader ambiguity, so no competing blocks under normal operation.

## Block Production Cycle

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                     BLOCK PRODUCTION CYCLE                              │
└─────────────────────────────────────────────────────────────────────────┘

  Height N
    │
    │  1. LEADER ELECTION
    │     └─ leader = validators[(N + round) mod count]
    │
    │  2. PROPOSAL
    │     └─ Leader pulls txs from its mempool, executes the block,
    │        computes the content-committing block hash, and gossips it
    │
    │  3. IMPORT & RE-EXECUTION
    │     └─ Every other node re-executes the block's transactions
    │        against its own state and verifies the parent-hash link
    │
    │  4. VOTE
    │     └─ Each validator signs a finality vote over (height, block_hash)
    │        and gossips it on the "vote" topic
    │
    │  5. FINALIZATION
    │     └─ When votes covering more than 2/3 of active stake accumulate,
    │        the height is finalized: rewards and state are committed
    │
    ▼
  Height N+1
```

### Content-Committing Block Hash

The block hash commits to the block's actual content (`parent_hash`, `timestamp`, `transactions_root`, `state_root`, `receipts_root`, gas usage, and transaction count), so a vote for a hash is a vote for the exact state transition, and every block is hash-linked to its parent. Imports reject any block whose `parent_hash` does not match the local head.

## Block Finalization

A block is **finalized** when signed votes from validators representing more than 2/3 of the active stake have been observed for its hash:

```text
T = ⌊2 × total_stake / 3⌋ + 1      (total_stake = stake of the active set)
finalized ⟺ Σ stake(voters for block_hash) ≥ T
```

Votes are ECDSA signatures over a domain-separated digest of `(height, block_hash)`; each receiving node recovers the signer, checks it against the validator set, and accumulates stake until quorum. Finalized blocks are **final**: they never roll back. A block that is not yet finalized can roll back after a network split (up to 256 blocks back) when the network settles on one branch. Applications that need final data can read the `finalized` and `safe` block tags over JSON-RPC.

## Validator-Set Updates

The active set is recomputed at every **epoch boundary** (heights divisible by `validator_set.epoch_blocks`, 1,800 blocks ≈ 1 hour on the testnet), identically on every node from committed chain state:

1. Judge the ending epoch: the epoch is **bad** for a validator that missed more than `jail_miss_bps` (20%) of its leader slots, judged when it had at least `jail_min_slots` (5) slots or was benched. Since block 3,720,600 only a second bad epoch in a row **jails** (before it, one bad epoch did); being benched alone does not jail. A jailed validator sits out the next epoch (since block 1,569,600 consecutive jails escalate 1, 2, 4, 8, 16, 24 epochs); exits requested during the epoch are applied and the self-stake starts unbonding (`unbonding_blocks`, 7,200 ≈ 4 h); pending key rotations take effect. Within an epoch, since block 1,569,600, a leader that misses 3 slots (at least a tenth of what it proposed) is **benched**: out of the leader rotation until the boundary, still voting. No stake is lost for downtime.
2. Rank eligible validators (registered in an earlier epoch, not jailed, self-stake ≥ minimum) by self-stake + delegations.
3. The top `max_validators` (12; from block 2,127,600 `max_validators_after`, 50) become the consensus set for the epoch; the leader schedule and the finality threshold use exactly this set.

Genesis validators are seeded into the registry at activation and are never jailed. Missed slots are counted deterministically from each block: the proposer took the height at the smallest round where it leads, so every leader of an earlier round for that height missed its slot. Unbonded stake becomes withdrawable `validator_set.unbonding_blocks` (7,200 blocks, about 4 hours) after the unbond.

## Penalties

### Downtime: benching and jailing

Downtime is **never slashed**. Missed leader slots lead to benching within the epoch and, judged at the epoch boundary, to jailing (see Validator-Set Updates). No stake is lost for downtime.

### Double-signing

Penalties for double-signing are planned before mainnet. The node configuration carries a `slashing` section for that design (see the [Configuration Reference](#slashing-penalty-parameters)); its values may change before mainnet.

### Jail

- **Jailed**: Excluded for 1, 2, 4, 8, 16 then 24 epochs (consecutive offences); eligible again automatically at the epoch boundary when the jail ends: there is no `unjail` call.

## Block Structure

Every finalized block contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `number` | `u64` | Sequential block height starting from 0 (genesis) |
| `hash` | `B256` | Content-committing Keccak-256 hash (binds parent, roots, timestamp) |
| `parent_hash` | `B256` | Hash of the previous block; imports reject broken links |
| `chain_id` | `u64` | Network identifier (131071 for testnet) |
| `state_root` | `B256` | Merkle root of the post-execution state tree |
| `transactions` | `Vec<Transaction>` | Ordered list of transactions included in the block |
| `receipts` | `Vec<Receipt>` | Execution receipts corresponding 1:1 with transactions |
| `proposer` | `Address` | Validator address that proposed this block |
| `coinbase` | `Address` | The proposer's address. Block rewards are not paid to it alone: they are split pro-rata across the active set every block and credited to operator wallets (see [Tokenomics](/architecture/tokenomics/)) |
| `gas_limit` | `u64` | Maximum gas allowed in this block (default 30,000,000) |
| `gas_used` | `u64` | Total gas consumed by all transactions |
| `base_fee` | `U256` | EIP-1559 base fee for this block (adjusts per block) |
| `finalized` | `bool` | Whether more than 2/3 of active stake voted for this block |
| `consensus` | `Finalization` | BFT finalization data (vote summary, round info) |
| `rewards` | `Vec<Reward>` | Per-validator block reward distributions |
| `total_reward` | `U256` | Sum of all rewards paid this block |
| `burned_reward` | `U256` | Scheduled reward left undistributed by the pro-rata rounding (never minted) |
| `slashes` | `Vec<Slashing>` | Slashing events applied in this block |
| `unbonded` | `Vec<Unbonding>` | Completed unbonding operations |
| `domain_events` | `Vec<DomainEvent>` | MersennetOrders and bridge events emitted during execution |

### Receipt Format

Each transaction produces a `Receipt`:

| Field | Type | Description |
|-------|------|-------------|
| `success` | `bool` | Whether the transaction executed without revert |
| `gas_used` | `u64` | Gas consumed by this transaction |
| `output` | `Bytes` | Return data (ABI-encoded for contract calls) |
| `created_address` | `Option<Address>` | Contract address if this was a deployment |
| `error` | `Option<String>` | Human-readable error message on failure |
| `logs` | `Vec<LogEntry>` | Emitted EVM logs (events) |

## Transaction Lifecycle

A transaction moves through the following stages from submission to finalization:

```text
┌─────────────────────────────────────────────────────────────────────┐
│                     TRANSACTION LIFECYCLE                            │
└─────────────────────────────────────────────────────────────────────┘

  1. SUBMISSION
     │  Client sends signed transaction via JSON-RPC
     │  (eth_sendRawTransaction)
     │
  2. VALIDATION
     │  ├─ Verify ECDSA signature (recover signer from r, s, v)
     │  ├─ Check chain_id matches (131071 for testnet)
     │  ├─ Verify nonce == account.nonce (no gaps, no replays)
     │  ├─ Verify sender balance ≥ value + gas_limit × gas_price
     │  └─ Check gas_price ≥ base_fee (EIP-1559)
     │
  3. MEMPOOL
     │  ├─ Insert into pending pool (max 10,000 total txs)
     │  ├─ Per-sender limit: 1,000 pending txs
     │  ├─ Replacement: new tx must bump gas_price by ≥10% (1000 bps)
     │  └─ Gossip the raw signed transaction to connected peers
     │
  4. BLOCK INCLUSION
     │  ├─ Proposer gathers txs from mempool ordered by gas_price
     │  ├─ Txs included up to block gas_limit (30M gas)
     │  └─ Proposer builds candidate block
     │
  5. EVM EXECUTION
     │  ├─ Execute each tx sequentially in revm
     │  ├─ Apply state transitions (balance changes, storage writes)
     │  ├─ Process MersennetOrders precompile calls (if any)
     │  ├─ Generate receipt with logs, gas_used, status
     │  └─ Compute post-execution state_root
     │
  6. CONSENSUS & FINALIZATION
     │  ├─ Leader gossips the block; every node re-executes it
     │  ├─ Each validator signs a vote over (height, block_hash)
     │  └─ On more than 2/3 of active stake voting for the hash, the block is final
     │
  7. RECEIPT
     └─ Client queries receipt via eth_getTransactionReceipt
        Receipt includes: status, gas_used, logs, created_address
```

### Nonce Management

Nonces enforce strict transaction ordering per account:

- Each account has a monotonically increasing nonce starting at 0
- Transaction with nonce `N` can only execute when the account's current nonce is `N`
- If nonce `N+1` arrives before `N`, it stays in the mempool queue until `N` executes
- Sending a new transaction with the same nonce replaces the pending one (if gas price is bumped by ≥10%)

## State Management

Mersennet keeps EVM-compatible world state (accounts, balances, code, storage) together with the order book, the validator registry and the bridge queues, and commits all of it under one state root.

### State Tree

The state root is **one binary Merkle tree** over the key/value pairs of six trees:

```text
State Root (B256)
    │
    └── one binary Merkle tree over every (key, value) pair, sorted by key, from:
        ├── accounts              address → account record (nonce, balance, code_hash, code)
        ├── storage               address || slot → value (each slot is its own leaf)
        ├── mersennet_orders      order-book state (markets, orders, positions, collateral)
        ├── validator_registry    open validator set
        ├── bridge_orders_to_evm  bridge queue
        └── bridge_evm_to_orders  bridge queue
```

There is no per-account storage trie: a contract's storage slots are leaves of the same tree as its account record.

Each block produces a new `state_root`, the Merkle root computed over the whole state after executing every transaction. This provides:

- **Integrity verification**: Any node can verify state correctness by recomputing the root
- **Proofs**: a Merkle proof can show a single key/value pair (an account record, a storage slot) against the root without the full state
- **Determinism**: Same transactions on same pre-state always produce the same state root

### Storage Model

Account storage follows the EVM model: each contract has a 256-bit key → 256-bit value mapping. Storage slots are accessed via `SLOAD` and `SSTORE` opcodes.

The current storage backend options are:

| Backend | Description | Use Case |
|---------|-------------|----------|
| `sled` | Embedded key-value store (default) | Production nodes |
| `redb` | Rust-native embedded database | Alternative production backend |
| `memory` | In-memory (volatile) | Testing and development |

### State Root Computation

After each block, the state root is computed using a sorted Merkle tree:

1. Collect every `(key, value)` pair from the six trees (records are bincode-encoded; a storage value is its 32-byte word)
2. Sort by key (deterministic ordering)
3. Hash each pair: `keccak256(key || value)`
4. Build a binary Merkle tree from the leaf hashes (`keccak256(left || right)`; an unpaired node moves up unchanged)
5. The root hash becomes the block's `state_root`

## Network Protocol

Mersennet nodes communicate using a custom peer-to-peer protocol built on TCP and UDP.

### Message Types

Nodes exchange three categories of messages:

| Message | Transport | Purpose |
|---------|-----------|---------|
| `Tx` | UDP gossip | Propagate new transactions (wallet txs carry their raw signed envelope so peers re-verify the true EIP-155 signature) |
| `Block` | UDP gossip + TCP sync | Broadcast produced blocks; TCP backfills gaps for catching-up nodes |
| `Vote` | UDP gossip | Signed finality votes over `(height, block_hash)` |

### Peer Discovery

Nodes discover peers through:

1. **Seed nodes**: Configured in `p2p.peers` (bootstrap addresses)
2. **Peer exchange**: Connected nodes share their known peer lists
3. **Persistent peer store**: Known peers are saved to `peers.json` for reconnection on restart

### Block Propagation

```text
   Leader Node                    Validator Node A              Validator Node B
       │                                │                              │
       │  1. Produce block              │                              │
       │  2. Gossip block ──────────────┤──────────────────────────────┤
       │                                │                              │
       │                                │  3. Re-execute & verify      │  Re-execute & verify
       │                                │                              │
       │  4. Signed votes  ◄────────────┤◄─────────────────────────────┤
       │     gossip everywhere          │  (every node counts stake)   │
       │                                │                              │
       │  5. >2/3 stake → FINAL         │  >2/3 stake → FINAL          │  >2/3 stake → FINAL
       ▼                                ▼                              ▼
```

### Transport Layers

| Layer | Protocol | Purpose |
|-------|----------|---------|
| **TCP Sync** | TCP | Reliable block and state synchronization |
| **UDP Gossip** | UDP | Low-latency transaction and vote propagation |
| **Noise Protocol** | Reserved | The `noise_enabled` flag is reserved and does not encrypt anything today: P2P messages are signed, not encrypted |

### Gossip Configuration

Transaction and vote gossip uses configurable parameters:

- The originating node sends a message to all its peers; each relay forwards it to a fanout of 3 peers
- Duplicate message detection prevents re-broadcasting
- Connection health is monitored with periodic pings

## Configuration Reference

Core configuration parameters with their default values (the canonical testnet config also carries `genesis`, `privacy` and `watchdog` sections).

### `engine`: Core Engine Settings

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `chain_id` | `u64` | `131071` | Chain identifier (must match genesis) |
| `state_path` | `string` | `"state"` | Directory for state storage |
| `gas_limit_per_block` | `u64` | `30000000` | Maximum gas per block (30M) |
| `fee_elasticity_multiplier` | `u64` | `2` | EIP-1559 elasticity multiplier |
| `fee_max_change_denominator` | `u64` | `8` | Max base fee change per block (12.5%) |
| `storage_backend` | `string` | `"sled"` | Storage backend: `"sled"` (the public testnet and its snapshots), `"redb"`, or `"memory"` (tests). See the note in [Run a Node](/validators/run-a-node/) before changing it. |
| `resume_root_check` | `string` | `"warn"` | Startup check of the restored state root against the head block: `"warn"` logs a mismatch, `"fatal"` exits (code 5) |


### `mempool`: Transaction Pool

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_total` | `usize` | `10000` | Maximum transactions in the mempool |
| `max_per_sender` | `usize` | `1000` | Maximum pending txs per sender address |
| `bump_bps` | `u64` | `1000` | Minimum gas price bump for tx replacement (10%) |

### `p2p`: Peer-to-Peer Networking

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `node_key_path` | `string` | `"state/node_key.json"` | Path to the node identity key |
| `peer_store_path` | `string` | `"state/peers.json"` | Path to persistent peer list |
| `listen` | `string` | `"0.0.0.0:30303"` | P2P listen address |
| `peers` | `string[]` | `[]` | Seed peer addresses for bootstrap |
| `block_time_ms` | `u64` | `1000` | Target block production interval in ms (the public testnet runs `2000`) |
| `noise_enabled` | `bool` | `false` | Reserved: does not encrypt anything today |
| `compact_wire_height` | `u64` | `0` | Testnet: `1440000`. Compact (base64) gossip encoding from this height |
| `fast_failover_height` | `u64` | `0` | Testnet: `1400550`. Leader failover rounds of 3 block-times + 2 s (8 s) from this height, 8 block-times + 3 s (19 s) before |


### `validator_set`: Open Validator Set

| Parameter | Type | Testnet | Description |
|-----------|------|---------|-------------|
| `activation_height` | `u64` | `1348200` | Permissionless registration and epoch transitions start here |
| `epoch_blocks` | `u64` | `1800` | Epoch length (~1 h) |
| `min_self_stake_mrsn` | `u64` | `1000` | Minimum self-stake to register |
| `max_validators` | `u64` | `12` | Active set size (top by self + delegated stake) |
| `max_validators_height` / `max_validators_after` | `u64` / `usize` | `2127600` / `50` | From this height (at the next epoch boundary) the active set holds up to `max_validators_after` validators |
| `unbonding_blocks` | `u64` | `7200` | Unbonding for self-stake and delegations (~4 h) |
| `jail_miss_bps` / `jail_min_slots` | `u64` | `2000` / `5` | An epoch is bad after missing >20% of leader slots, judged with ≥5 slots (or when benched); since block 3,720,600 a second bad epoch in a row jails |
| `rewards_to_operator_height` | `u64` | `1440000` | Block rewards credited to the operator wallet from this height |
| `bench_height` / `jail_escalation_height` | `u64` | `1569600` | Benching after 3 missed slots; escalating jail 1, 2, 4, 8, 16, 24 epochs |

### `rpc`: JSON-RPC Server

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | `bool` | `false` | Enable the HTTP JSON-RPC server |
| `addr` | `string` | `"127.0.0.1:8545"` | RPC listen address and port |

### `ws`: WebSocket Server

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | `bool` | `false` | Enable the WebSocket server (the canonical testnet config leaves it off: `ws.enabled: false`, address `127.0.0.1:8546`; the code default address is `127.0.0.1:9945`) |
| `addr` | `string` | `"127.0.0.1:9945"` | WebSocket listen address and port |

### `slashing`: Penalty Parameters

Parameters of the planned double-sign penalty design (see [Penalties](#penalties)). Downtime is never slashed.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `double_sign_bps` | `u64` | `500` | Planned base penalty for double-signing (5%) |
| `timeout_bps` | `u64` | `100` | Reserved: downtime is benched and jailed, never slashed |
| `escalation_step_bps` | `u64` | `25` | Planned penalty increase per repeated offense (0.25%) |
| `escalation_max_bps` | `u64` | `1000` | Planned maximum escalated penalty (10%) |
| `round_timeout_ms` | `u64` | `500` | Not used by live block production: the live leader failover timer is about 8 s (3 block times + 2 s, from `p2p.fast_failover_height`) |
| `unbonding_period` | `u64` | `2` | Consensus-engine unbonding in blocks (code default; the canonical testnet config also sets 2). The open validator set's staking unbonding is separate: `validator_set.unbonding_blocks` = 7,200 (~4 h). |

### `token_economics`: Reward & Supply

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_supply` | `string` | `"618970019642690137449562111"` | Supply cap, 2⁸⁹ − 1 wei ≈ 618.97M MRSN (Mersenne prime; hard ceiling) |
| `initial_reward_per_block` | `string` | `"2305843009213693951"` | Block reward, 2⁶¹ − 1 wei ≈ 2.3 MRSN (Mersenne prime) |
| `halving_interval` | `u64` | `33550336` | Blocks between reward halvings (5th perfect number, 2¹² × (2¹³ − 1)) |

### `mersennet_orders`: MersennetOrders Precompile

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `initial_margin_bps` | `u64` | `0` | Initial margin requirement (basis points) before `settlement_height` |
| `maintenance_margin_bps` | `u64` | `0` | Maintenance margin requirement (basis points) before `settlement_height` |
| `settlement_initial_margin_bps` / `settlement_maintenance_margin_bps` | `u64` | `1000` / `500` | Margins that apply from `settlement_height` (testnet: 10% / 5%) |
| `agent_delegation_height`, `price_scale_height`, `price_rescales`, `frame_caller_height`, `settlement_height` | heights | `0` | Consensus switches (testnet: 1,569,600 / 1,569,600 with `[[1,100],[4,100],[5,100]]` / 1,605,600 / 1,605,600) |
| `allow_unsigned_orders_rpc` | `bool` | `false` | Accept unsigned order mutations over RPC (devnets only) |

### `bridge`: Cross-Domain Bridge

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_queue_len` | `usize` | `10000` | Maximum pending bridge messages |

### `zk`: Zero-Knowledge Proofs

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | `bool` | `false` | Enable ZK proof generation |
| `checkpoint_interval` | `u64` | `100` | Blocks between ZK checkpoints |

### Example Full Configuration

The example below is illustrative: it mixes code defaults with testnet values. The real settings of chain 131071 are in [`networks/testnet/config.json`](https://github.com/mersennet/mersennet/blob/main/networks/testnet/config.json) in the node repository.

```json
{
  "engine": {
    "chain_id": 131071,
    "state_path": "state",
    "gas_limit_per_block": 30000000,
    "fee_elasticity_multiplier": 2,
    "fee_max_change_denominator": 8,
    "storage_backend": "sled"
  },
  "mempool": {
    "max_total": 10000,
    "max_per_sender": 1000,
    "bump_bps": 1000
  },
  "p2p": {
    "node_key_path": "state/node_key.json",
    "peer_store_path": "state/peers.json",
    "listen": "0.0.0.0:30303",
    "peers": [
      "46.225.30.187:30303",
      "46.225.183.192:30303",
      "49.13.54.79:30303"
    ],
    "block_time_ms": 2000,
    "noise_enabled": false
  },
  "rpc": {
    "enabled": true,
    "addr": "0.0.0.0:8545"
  },
  "ws": {
    "enabled": true,
    "addr": "0.0.0.0:9945"
  },
  "slashing": {
    "double_sign_bps": 500,
    "timeout_bps": 100,
    "escalation_step_bps": 25,
    "escalation_max_bps": 1000,
    "round_timeout_ms": 500,
    "unbonding_period": 2
  },
  "token_economics": {
    "max_supply": "618970019642690137449562111",
    "initial_reward_per_block": "2305843009213693951",
    "halving_interval": 33550336
  },
  "mersennet_orders": {
    "initial_margin_bps": 0,
    "maintenance_margin_bps": 0
  },
  "bridge": {
    "max_queue_len": 10000
  },
  "zk": {
    "enabled": false,
    "checkpoint_interval": 100
  }
}
```

## Summary

Mersennet's PoS consensus provides:

- **Fast finality** (~2s blocks, one vote round to quorum)
- **Fair leader rotation** (deterministic round-robin with timeout failover)
- **BFT security** (more than 2/3 of active stake must sign every finalized block)
- **Accountability** (downtime is benched and jailed, never slashed; penalties for double-signing are planned before mainnet)
- **Final means final** (finalized blocks never roll back; every block hash-links to its parent)
