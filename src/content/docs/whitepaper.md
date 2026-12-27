---
title: "Whitepaper"
description: "The Mersennet whitepaper: a Layer 1 that combines EVM execution with deterministic, native order matching, and how the testnet differs today."
---

**Mersennet: A Hybrid Blockchain Architecture Combining EVM Execution with Deterministic Order Matching**

**Version 7.1**  
**Date: June 2026**  
**Authors: Mersennet Development Team**

---

## Preface

:::note[Design versus deployment (updated 27 Dec 2026)]
This paper describes the protocol design. Where the public testnet differs today, the live behaviour is: **leader-gated BFT PoS** with a deterministic, stake-agnostic round-robin leader per height, one signed finality vote per validator and finality at >2/3 of stake (the two-round prevote/precommit pipeline, stake-weighted proposer election and HotStuff-2 are the roadmap path, not what runs); an **open validator set** through the staking precompile at `0x…0400` since block 1,348,200 (1,000 MRSN minimum self-stake, up to 50 active validators by stake since block 2,127,600 (12 before), 1,800-block epochs, 7,200-block unbonding; the live set is on the [explorer](https://explorer.mersennet.com/validators)); **downtime is never slashed** (missed slots lead to benching and jailing) and penalties for double-signing are planned before mainnet; P2P messages are signed but **not encrypted** (Noise is planned); the public testnet runs the `sled` storage backend. Features that are implemented in the codebase but not active on the testnet are marked as such below; sections 13.7 and 18.5 list known limitations, and the [changelog](/resources/changelog/) keeps the implementation record current.
:::

This document is a technical whitepaper describing the Mersennet protocol, a Layer 1 blockchain that unifies EVM execution with native order matching. It is intended as a specification of the system's design, architecture, and rationale. It is not a formal specification in the sense of the Ethereum Yellow Paper; parameters and mechanisms may evolve based on implementation experience and community feedback. Non-core aspects such as API bindings, client libraries, and operator tooling are documented elsewhere. This whitepaper draws structural inspiration from foundational works including the [Bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf) [1], [Ethereum whitepaper](https://ethereum.org/whitepaper/) [2], [Solana](https://solana.com/solana-whitepaper.pdf) [3], and [Polkadot](https://assets.polkadot.network/Polkadot-whitepaper.pdf) [4].

**Version History:** v1.0 (initial draft), v2.0 (comprehensive technical), v3.0 (Ethereum-style expansion), v4.0 (incorporates patterns from top blockchain whitepapers), v5.0 (formula fixes, technical depth), v6.0 (parallel EVM execution, HotStuff-2 consensus, CLOB precompile, Frequent Batch Auctions, MEV protection, comprehensive benchmarks), v7.0 (production storage engine, WebSocket subscriptions, block pipeline, Noise P2P encryption, ZK state proofs, Account Abstraction, cross-chain bridges, TypeScript SDK, block explorer), v7.1 (Mersenne-prime tokenomics finalized: 2^89−1 supply cap, 2^61−1 block reward, 33,550,336-block halving; CLOB collateral backed 1:1 by escrowed native MRSN).

---

## Abstract

We propose Mersennet, a novel Layer 1 blockchain that **decouples the consensus layer from a multi-domain execution model**. Unlike single-domain chains (Bitcoin, Ethereum) or multi-chain frameworks (Polkadot, Cosmos), Mersennet embeds a deterministic order matching engine (MersennetOrders) alongside the EVM within a **single canonical state**, enabling atomic cross-domain workflows that are infeasible on separate chains. The system finalizes blocks via **leader-gated BFT proof-of-stake** consensus (a round-robin leader over the address-sorted active set and one signed finality vote per validator; a block is final once votes from more than 2/3 of the active stake arrive), implements EIP-1559 fee markets, and provides a cross-domain bridge for ordered message passing. A two-phase **HotStuff-2** pipeline is implemented in the codebase as a design option; it is not active on the testnet.

**v7.0 builds on v6.0's five capabilities (their status on the testnet is noted):**

1. **Parallel EVM Execution**: Optimistic concurrency control (Block-STM / Grevm pattern) with static dependency analysis, multi-version memory, and conflict detection, designed for multi-core transaction processing while maintaining sequential semantics. *Implemented in the codebase, not active on the testnet: blocks execute sequentially.*
2. **CLOB Precompile** (`0x0100`): A native order book precompile in the EVM that gives Solidity smart contracts direct, atomic access to the order book, enabling composable DeFi strategies (vault → order → fill → callback) in a single transaction. *Live on the testnet.*
3. **BFT Proof-of-Stake Consensus**: Single-round finality votes over a leader-gated proposal (final at more than 2/3 of active stake). Two-round prevote/precommit finality with stake-weighted proposer rotation, and a two-phase **HotStuff-2** pipeline (linear message complexity, optimistic responsiveness), are design options; HotStuff-2 is implemented in the codebase, not active on the testnet.
4. **Frequent Batch Auctions (FBA)**: Uniform-price discrete auctions designed to remove front-running and MEV extraction from order matching. Transactions within a batch window are indistinguishable by arrival time. *Implemented in the codebase, not active on the testnet: markets match continuously.*
5. **Commit-Reveal MEV Protection**: Two-phase transaction submission for EVM where users commit a hash before revealing the transaction, designed against sandwich attacks and information leakage. *Implemented in the codebase, not active on the testnet.*

**v7.0 additions:**

6. **Optional Storage Engine (redb)**: ACID-compliant, pure-Rust MVCC storage, selectable through the pluggable `StateBackend` trait. `sled` is the default and the production backend of the testnet.
7. **Account Abstraction (ERC-4337)**: UserOperation bundling, EntryPoint validation, paymaster support, and smart contract wallet infrastructure for institutional UX. *Implemented in the codebase, not active on the testnet.*
8. **Cross-Chain Bridge Infrastructure**: Multi-chain deposit/withdrawal with relayer verification, supporting Ethereum, Arbitrum, Optimism, Base, and custom chains. *Implemented in the codebase, not active on the testnet.*
9. **WebSocket Subscriptions**: Real-time event streaming for blocks, transactions, logs, MersennetOrders trades, order book updates, and batch auction results.
10. **Noise Protocol Encryption**: Authenticated, encrypted P2P communication using Noise_XX_25519_ChaChaPoly_BLAKE2s. *Reserved, not active: P2P messages are signed but not encrypted.*
11. **ZK State Proofs**: SP1 state-transition proofs with batch aggregation and checkpoints. On the testnet the per-block proof is a development-prover proof of the shielded pool's transition (empty until the privacy hard fork), not of the whole state; ZK checkpoints are implemented in the codebase, not active on the testnet.
12. **Block Pipeline**: Overlapping execution and consensus (Monad-style pipelining). *Implemented in the codebase, not active on the testnet.*
13. **TypeScript SDK**: Full client library for JSON-RPC, WebSocket subscriptions, and ABI-encoded CLOB precompile interaction.
14. **Block Explorer**: Standalone web UI for visualizing blocks, transactions, order books, and validator status.

By unifying general-purpose smart contracts with a native order book in one state, Mersennet enables new applications in real-world asset tokenization, institutional credit, and decentralized derivatives trading.

**Keywords:** Blockchain, EVM, Order Matching, Proof-of-Stake, Cross-Domain Bridge, Deterministic Execution, Fee Markets, RWA, Institutional Credit, Parallel Execution, HotStuff-2, CLOB Precompile, Frequent Batch Auctions, MEV Protection

---

## Related Work

| System | Consensus | Execution Model | Order Matching | Parallel Exec | EVM ↔ CLOB | Key Limitation |
|--------|-----------|-----------------|----------------|---------------|------------|----------------|
| **Bitcoin** [1] | PoW | UTXO | None | No | N/A | No programmability |
| **Ethereum** [2] | PoW/PoS | EVM (account) | Contract-based | No (sequential) | N/A | Gas cost, latency for CLOB |
| **Solana** [3] | PoH + PoS | Account, BPF (Sealevel) | None native | Yes (declared access) | N/A | No native order book |
| **Monad** [8] | MonadBFT | EVM-compatible | None | Yes (optimistic) | N/A | No native order book |
| **Sei v2** [9] | Cosmos/Tendermint | Parallel EVM | None native | Yes (optimistic) | N/A | No native order book |
| **Aptos** [10] | Jolteon BFT | Move VM (Block-STM) | None | Yes (Block-STM) | N/A | Non-EVM, no order book |
| **Sui** [11] | Narwhal/Bullshark | Move VM | None | Yes (per-object) | N/A | Non-EVM, no order book |
| **Polkadot** [4] | Nominated PoS | Parachain-specific | Per parachain | Per parachain | N/A | Order books on separate chains |
| **dYdX v4** | Cosmos/Tendermint | EVM-like + CLOB | Native (separate) | No | Bridge | Order book isolated from EVM |
| **Vertex** | Arbitrum L2 | EVM + hybrid | Hybrid (off-chain) | No | Limited | Centralization in matching |
| **Hyperliquid** | HyperBFT | HyperCore (CLOB) + HyperEVM (Cancun, alpha) | Native (200K ops/s) | Custom | **Async only** (CoreWriter: next-block, seconds delay) | EVM reads stale state; writes delayed intentionally |
| **BASE** | Optimistic Rollup | EVM (L2) | Contract-based | No | N/A | L2 finality depends on L1 |
| **XDC Network** | XDPoS | EVM-compatible | Contract-based | No | N/A | Limited DeFi ecosystem |
| **TRON** | DPoS | TVM (EVM-like) | Contract-based | No | N/A | Centralization concerns |
| **Mersennet** | **Leader-gated BFT PoS (HotStuff-2 designed)** | **EVM + MersennetOrders + Bridge** | **Native, same state** (FBA designed) | Designed (Block-STM), not active | **Precompile (atomic)** | New architecture, unproven at scale |

**Decoupling insight (Polkadot):** Polkadot separates *canonicality* (which history is valid) from *validity* (whether state transitions are correct). Mersennet adopts a related insight: *execution domains* (EVM, MersennetOrders) can be distinct while sharing a single canonicality layer and state root.

**Mersennet's contribution:** An L1 that embeds the EVM and a native CLOB in **one block, one state, one finality**, with a native order book precompile in the EVM enabling **atomic** EVM ↔ CLOB interaction in a **single transaction**. This avoids the composability gap of separate chains (dYdX), the async latency of dual-execution designs (Hyperliquid's HyperEVM reads previous-block state and CoreWriter actions are delayed by seconds), the performance gap of EVM-only CLOBs, and the centralization of off-chain matching (Vertex). Parallel execution and MEV-resistant batch auctions are designed on top of this base (implemented in the codebase, not active on the testnet).

---

## Introduction to Blockchain and Existing Concepts

### Blockchain as a State Transition System

From a technical standpoint, the ledger of a blockchain can be thought of as a **state transition system**. There is a "state" consisting of the current snapshot of all accounts, balances, and program state, and a "state transition function" that takes a state and a set of transactions (or operations) and outputs a new state. In a standard banking system, for example, the state is a balance sheet, a transaction is a request to move $X$ from $A$ to $B$, and the state transition function reduces the value in $A$'s account by $X$ and increases the value in $B$'s account by $X$. If $A$'s account has less than $X$, the state transition function returns an error. Formally:

$$\text{APPLY}(S, \text{TX}) \rightarrow S' \text{ or ERROR}$$

In the banking system:

$$\text{APPLY}(\{ \text{Alice}: \$50, \text{Bob}: \$50 \}, \text{"send \$20 from Alice to Bob"}) = \{ \text{Alice}: \$30, \text{Bob}: \$70 \}$$

But:

$$\text{APPLY}(\{ \text{Alice}: \$50, \text{Bob}: \$50 \}, \text{"send \$70 from Alice to Bob"}) = \text{ERROR}$$

In **Bitcoin**, the state is the collection of unspent transaction outputs (UTXOs), each with a denomination and an owner. Transactions consume UTXOs and create new ones. In **Ethereum**, the state comprises accounts (each with a balance, nonce, code, and storage), and state transitions execute arbitrary contract code. **Mersennet** extends this paradigm by introducing a **multi-domain state**: in addition to EVM accounts (balance, nonce, code, storage), Mersennet maintains **MersennetOrders state** (markets, order books, positions, collateral) and **Bridge state** (cross-domain message queues). The state transition function $\mathcal{T}$ of Mersennet therefore operates over a tuple:

$$S = (S_{evm}, S_{orders}, S_{bridge})$$

and applies transitions from multiple domains (EVM transactions, order submissions, and bridge messages) atomically within a single block.

### The Problem: General Programmability vs. Specialized Performance

Satoshi Nakamoto's Bitcoin demonstrated that decentralized consensus over a shared ledger could replace trusted intermediaries for value transfer. Ethereum generalized this further by embedding a Turing-complete virtual machine, enabling arbitrary "smart contracts," programs that execute on the blockchain and control value. However, Ethereum's design prioritizes generality over latency. Order matching, the core of exchanges and trading venues, requires:

- **Determinism**: Identical inputs must produce identical outputs across all nodes
- **Low latency**: Trades must execute and finalize quickly
- **Provable correctness**: Matching logic must be verifiable and auditable
- **Risk management**: Margins, liquidations, and position tracking must be first-class

Implementing a full-featured order matching engine purely in EVM bytecode is possible but inefficient: gas costs, block times, and lack of specialized data structures (e.g., price-time priority order books) make it impractical for high-throughput trading. Conversely, specialized chains built only for order matching lack the composability of smart contracts: they cannot easily integrate with DeFi protocols, token standards, or cross-chain bridges.

### Mersennet's Solution: Unified Multi-Domain Architecture

Mersennet addresses this tension by architecting a **single blockchain** with **multiple execution domains**:

1. **MersennetEVM**: Full EVM compatibility (Prague spec) for general computation
2. **MersennetOrders**: A native, deterministic order matching engine with price-time priority
3. **Bridge**: Ordered message queues enabling MersennetOrders and MersennetEVM to interoperate atomically

All three domains share one consensus layer, one canonical state, and one block structure. A block may contain EVM transactions, order submissions, and bridge messages; the state transition applies all of them in a defined order, producing a single new state and state root. This design preserves:

- **Composability**: Smart contracts can read order books, trigger liquidations, and settle trades
- **Performance**: MersennetOrders executes natively with O(log n) order book operations
- **Determinism**: Both EVM and MersennetOrders are fully deterministic
- **Atomicity**: Cross-domain operations commit or revert together

### History and Precedents

The idea of combining blockchain consensus with specialized execution layers has precedents. **Colored coins** (2012) assigned metadata to Bitcoin UTXOs to represent custom assets. **Mastercoin** (2013) layered a protocol on top of Bitcoin for tokens and simple contracts. **Ethereum** (2015) introduced a general-purpose VM. **Cosmos** (2017) and **Polkadot** (2020) pioneered multi-chain architectures with shared security. **dYdX** and **Vertex** built order matching into Layer 2 rollups. Mersennet adopts a different approach: instead of a separate chain or rollup, it embeds the order matching engine directly into the Layer 1 state and consensus, ensuring that EVM and MersennetOrders share the same block, the same finality, and the same state root.

---

## Table of Contents

**Part I: Foundations**
1. [Introduction](#1-introduction)
2. [System Architecture](#2-system-architecture)
3. [State Model and Persistence](#3-state-model-and-persistence)
4. [Consensus Mechanism](#4-consensus-mechanism)

**Part II: Execution**
5. [Execution Engine](#5-execution-engine)
6. [MersennetOrders Matching Engine](#6-mersennetorders-matching-engine)
7. [Cross-Domain Bridge](#7-cross-domain-bridge)
8. [Fee Market and Token Economics](#8-fee-market-and-token-economics)

**Part III: Governance and Infrastructure**
9. [Governance System](#9-governance-system)
10. [Network Layer and P2P Protocol](#10-network-layer-and-p2p-protocol)
11. [State Synchronization](#11-state-synchronization)
12. [Domain Events and Indexing](#12-domain-events-and-indexing)

**Part IV: Analysis**
13. [Security Analysis](#13-security-analysis)
14. [Performance Characteristics](#14-performance-characteristics)
15. [Implementation Details](#15-implementation-details)
16. [Future Roadmap](#16-future-roadmap)

**Part V: Applications and Discussion**
17. [Applications](#17-applications)
18. [Miscellanea and Concerns](#18-miscellanea-and-concerns)
19. [Conclusion](#19-conclusion)
20. [References](#20-references)

**Appendices**
- [Appendix A: Mathematical Notation](#appendix-a-mathematical-notation)
- [Appendix B: Glossary](#appendix-b-glossary)
- [Appendix C: Version History](#appendix-c-version-history)
- [Appendix D: Complexity Analysis](#appendix-d-complexity-analysis)
- [Appendix E: Formulae Reference](#appendix-e-formulae-reference)
- [Appendix F: RPC Method Quick Reference](#appendix-f-rpc-method-quick-reference)

---

## 1. Introduction

### 1.1 Motivation

The blockchain industry has evolved from Bitcoin's simple UTXO model to Ethereum's account-based model with Turing-complete smart contracts. This evolution enabled decentralized applications (dApps), token standards (ERC-20, ERC-721), decentralized exchanges (DEXs), lending protocols, and more. However, certain application classes, notably **order-driven trading**, remain challenging. Automated Market Makers (AMMs) like Uniswap provide constant-product or similar pricing; they are simple and composable but suffer from impermanent loss, slippage, and poor execution for large orders. Central limit order books (CLOBs) offer price-time priority and better execution, but implementing them purely in EVM is gas-intensive and constrained by block times. Hybrid approaches (e.g., dYdX v3's off-chain order book with on-chain settlement) introduce centralization and custody concerns.

Traditional blockchain architectures therefore face a fundamental tension: **general-purpose programmability vs. specialized high-performance execution**. Ethereum's EVM provides universal computation but struggles with latency-sensitive applications like order matching. Specialized chains optimized for trading (e.g., dYdX v4 on Cosmos) lack the composability and ecosystem of general-purpose blockchains. They cannot easily interoperate with DeFi protocols, NFT marketplaces, or cross-chain bridges without additional infrastructure.

Mersennet addresses this by architecting a **unified system** that maintains full EVM compatibility while embedding a deterministic, high-throughput order matching engine. This dual-domain approach enables:

- **Composability**: Smart contracts can interact with order books, positions, and market data
- **Performance**: Deterministic matching with ~2-second finality suitable for trading
- **Security**: Unified consensus and state model ensures atomicity across domains
- **Flexibility**: Cross-domain bridge enables complex workflows spanning both execution environments

### 1.2 Design Principles

1. **Determinism**: All state transitions must be fully deterministic and verifiable
2. **Atomicity**: Cross-domain operations must be atomic within a single block
3. **Composability**: EVM contracts and MersennetOrders must seamlessly interoperate
4. **Security**: Economic security through staking and validator penalties
5. **Performance**: Optimized for both general computation and high-frequency operations
6. **Transparency**: All state transitions and events are publicly verifiable

### 1.3 Key Innovations

- **Unified State Model**: Single canonical state tree encompassing EVM accounts, order books, positions, and bridge queues
- **Deterministic Matching**: Price-time priority matching engine with provable correctness
- **Cross-Domain Bridge**: Ordered message queues with nonce-based replay protection
- **Adaptive Fee Market**: EIP-1559-style base fee with elasticity parameters
- **Benching and Jailing**: downtime is never slashed; missed slots lead to benching and escalating jails, and penalties for double-signing are planned before mainnet
- **Hot Configuration**: Runtime parameter updates without node restarts
- **Parallel EVM Execution** *(v6.0, implemented in the codebase, not active on the testnet)*: Block-STM optimistic concurrency control with static dependency analysis, multi-version memory (MVCC), and automatic fallback to sequential execution on conflict
- **HotStuff-2 Consensus** *(v6.0, implemented in the codebase, not active on the testnet)*: Two-phase BFT protocol with linear communication complexity and optimistic responsiveness
- **CLOB Precompile** *(v6.0)*: EVM precompile at address `0x0100` enabling Solidity smart contracts to atomically place orders, cancel orders, deposit/withdraw collateral, and query positions: a native order book precompile in the EVM
- **Frequent Batch Auctions** *(v6.0, implemented in the codebase, not active on the testnet)*: Uniform-price discrete auctions for MersennetOrders, designed to remove front-running by executing all orders within a batch window at a single clearing price
- **Commit-Reveal MEV Protection** *(v6.0, implemented in the codebase, not active on the testnet)*: Two-phase EVM transaction submission with cryptographic commitment, designed against sandwich attacks and transaction information leakage

---

## 2. System Architecture

### 2.1 High-Level Overview

Mersennet consists of four primary execution domains unified under a single consensus layer:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    BFT Proof-of-Stake Consensus Layer               │
│  (Round-robin leader, one finality vote each, >2/3 of stake)        │
└─────────────────────────────────────────────────────────────────────┘
                                │
          ┌─────────────────────┼─────────────────────┐
          │                     │                     │
┌─────────▼──────────┐  ┌──────▼──────────┐  ┌───────▼────────┐
│  MersennetEVM          │  │  MersennetOrders    │  │  Bridge        │
│  ┌───────────────┐ │  │  ┌────────────┐ │  │  (Queues)      │
│  │ Parallel Exec │ │  │  │ CLOB Engine│ │  │                │
│  │ (Block-STM)   │ │  │  │            │ │  │  Commit-Reveal │
│  │ ┌───────────┐ │ │  │  │  FBA Engine│ │  │  Pool          │
│  │ │ Tx Groups │ │ │  │  └────────────┘ │  └───────┬────────┘
│  │ └───────────┘ │ │  └──────┬──────────┘          │
│  └───────────────┘ │         │                      │
│  ┌───────────────┐ │  ┌──────▼──────────┐          │
│  │ CLOB          │◄├──┤  Precompile     │          │
│  │ Precompile    │ │  │  0x0100         │          │
│  │ (0x0100)      │ │  │  EVM ↔ CLOB    │          │
│  └───────────────┘ │  └─────────────────┘          │
└─────────┬──────────┘                                │
          │                                           │
          └─────────────────┬─────────────────────────┘
                            │
                ┌───────────▼───────────┐
                │   Unified State DB    │
                │ (sled; redb optional) │
                │   Binary Merkle Tree   │
                └───────────────────────┘
```

Parallel execution (Block-STM), the FBA engine and the commit-reveal pool are implemented in the codebase, not active on the testnet: blocks execute sequentially and markets match continuously.

### 2.2 Component Breakdown

#### 2.2.1 Execution Engine
- **EVM Runtime**: Full EVM compatibility using revm (Prague spec)
- **Parallel Execution** *(v6.0)*: Block-STM optimistic concurrency with dependency analysis, multi-version memory, and automatic fallback (implemented in the codebase, not active on the testnet: transactions execute sequentially)
- **CLOB Precompile** *(v6.0)*: Native EVM precompile at `0x0100` for atomic order book interaction from Solidity
- **Transaction Processing**: Multi-pool mempool (pending/queued/base_fee), validation pipeline, receipt generation
- **State Management**: Account balances, storage, contract code; every commit rewrites the full state image and recomputes the root
- **Gas Metering**: EIP-1559 fee market with base fee adjustment

#### 2.2.2 MersennetOrders Engine
- **Matching Engine**: Deterministic price-time priority matching with match-time margin validation
- **Frequent Batch Auctions** *(v6.0)*: Uniform-price discrete auctions for MEV-resistant order execution (implemented in the codebase, not active on the testnet)
- **Risk Engine**: Margin calculations, liquidation, insurance fund and bad-debt accounting (auto-deleveraging is implemented in the codebase, not active on the testnet)
- **Order Books**: BTreeMap-based price levels with FIFO ordering
- **Market Management**: Market creation, each market's published price step and order size, market halt/resume
- **Position Management**: VWAP entry pricing, realized/unrealized PnL tracking

#### 2.2.3 Bridge System
- **Message Queues**: FIFO queues with nonce-based ordering
- **Domain Routing**: MersennetOrders ↔ MersennetEVM message passing
- **Replay Protection**: Nonce sequencing prevents duplicate processing
- **Queue Limits**: Configurable maximum queue lengths
- **Commit-Reveal Pool** *(v6.0)*: Two-phase MEV protection for EVM transactions (implemented in the codebase, not active on the testnet)

#### 2.2.4 Consensus Engine
- **Live protocol**: leader-gated BFT. A round-robin leader over the address-sorted active set (benched validators skipped) proposes each block; every validator re-executes it and signs one finality vote
- **HotStuff-2 Protocol** *(v6.0)*: Two-phase BFT with Quorum Certificates, linear message complexity, and optimistic responsiveness (implemented in the codebase, not active on the testnet)
- **Two-round BFT**: Prevote/Precommit design option (not what the testnet runs)
- **Validator Set**: Staked validators; deterministic round-robin proposer selection (stake-weighted selection is a design option)
- **Finality**: a block is final once signed votes from more than 2/3 of the active stake (⌊2S/3⌋ + 1) are observed
- **Penalties**: downtime is never slashed (missed slots lead to benching and jailing); penalties for double-signing are planned before mainnet
- **Rewards**: Block rewards distributed proportionally to stake with halving schedule

### 2.3 Block Structure

Each block contains:

```rust
Block {
    number: u64,                    // Block height
    chain_id: u64,                  // Chain identifier
    gas_limit: u64,                 // Maximum gas per block
    gas_used: u64,                  // Actual gas consumed
    base_fee: U256,                 // EIP-1559 base fee
    coinbase: Address,              // Block proposer
    hash: B256,                     // Block hash
    proposer: Address,              // Consensus proposer
    finalized: bool,                 // Finality status
    consensus: Finalization,        // Consensus metadata
    state_root: B256,               // Merkle root of all state
    transactions: Vec<Transaction>, // EVM transactions
    receipts: Vec<Receipt>,        // Transaction receipts
    bridge_orders_to_evm: Vec<BridgeMessage>,  // Bridge messages
    bridge_evm_to_orders: Vec<BridgeMessage>,
    domain_events: Vec<DomainEvent>, // Indexed events
    rewards: Vec<Reward>,          // Validator rewards
    slashes: Vec<Slashing>,        // Slashing records
    applied_validator_changes: Vec<ValidatorChange>, // Staking changes
}
```

### 2.4 State Transition Function

The global state transition is defined as:

$$S_{t+1} = \mathcal{T}(S_t, B_t, \mathcal{M}_t)$$

Where:
- $S_t$ = State at height $t$
- $B_t$ = Block at height $t$
- $\mathcal{M}_t$ = Mempool state at height $t$

The transition function $\mathcal{T}$ executes in phases:

1. **Transaction Selection**: Select transactions from multi-pool mempool by fee priority (draining a commit-reveal pool is designed, not active on the testnet)
2. **Dependency Analysis** *(v6.0, implemented in the codebase, not active on the testnet)*: Analyze transaction read/write sets; group non-conflicting transactions for parallel execution
3. **EVM Execution**: Execute transactions in order in revm; MersennetOrders precompile calls (orders, collateral) run inside this step, and orders match in their own call. *(v6.0 design, implemented in the codebase, not active on the testnet: execute independent transaction groups in parallel on forked DB snapshots using Block-STM, validate via MVCC and merge results, falling back to sequential if < 8 txs or on conflict.)*
4. **Batch Auction Execution** *(v6.0, implemented in the codebase, not active on the testnet)*: Execute pending Frequent Batch Auctions across all markets; apply fills to MersennetOrders state
5. **MersennetOrders Matching**: Orders match inside their precompile call (step 3) by price-time priority and update positions
6. **Bridge Queues**: Collateral moves happen inside the precompile call; the bridge queues are part of the state root, and there is no separate bridge processing step today
7. **Consensus Finalization**: Finality votes over the proposed block (more than 2/3 of active stake); HotStuff-2 rounds (propose → vote → QC → 2-chain commit) are a design option, implemented in the codebase, not active on the testnet; missed slots are counted for benching and jailing
8. **State Commit**: Rewrite the full state image, recompute the Merkle state root, persist to database
9. **Event Indexing**: Index domain events for querying

#### 2.4.1 Block Validation Algorithm (Pseudocode)

The algorithm for validating a block $B_t$ at height $t$ can be expressed as:

```
1. Check that the previous block B_{t-1} exists and is valid.
2. Check that B_t.chain_id matches the network chain ID.
3. Let S[0] = state at end of block B_{t-1}.
4. For each EVM transaction TX_i in B_t.transactions:
     S[i+1] = APPLY_EVM(S[i], TX_i)
     If APPLY_EVM returns ERROR, reject block.
5. For each MersennetOrders operation OP_j (orders, collateral, etc.):
     S = APPLY_ORDERS(S, OP_j)
     If APPLY_ORDERS returns ERROR, reject block.
6. Dequeue bridge messages; for each message M_k:
     S = APPLY_BRIDGE(S, M_k)
7. Run consensus finality rounds on B_t.hash.
8. If finality fails (votes from no more than 2/3 of active stake), reject block.
9. Apply validator changes (stake, unbond, slash).
10. Distribute block rewards to validators.
11. Compute state_root = H(S).
12. Verify B_t.state_root == state_root.
13. Persist S to database; append B_t to chain.
```

This parallels the block validation logic of Bitcoin and Ethereum: each operation must produce a valid state transition; the final state root must match the block header; and consensus must attest to the block.

---

## 3. State Model and Persistence

### 3.1 Unified State Structure

The global state $S$ is partitioned into three domains:

$$S = (S_{evm}, S_{orders}, S_{bridge})$$

#### 3.1.1 EVM State ($S_{evm}$)

EVM state consists of:
- **Accounts**: $A = \{addr \rightarrow (balance, nonce, codeHash, code)\}$
- **Storage**: $St = \{(addr, slot) \rightarrow value\}$

Each account is represented as:
$$Account(addr) = (balance \in \mathbb{U}_{256}, nonce \in \mathbb{N}, codeHash \in \mathbb{B}_{32}, code \in \mathbb{B}^*)$$

Storage slots are keyed by $(address, slot)$ pairs:
$$Storage(addr, slot) = value \in \mathbb{U}_{256}$$

#### 3.1.2 MersennetOrders State ($S_{orders}$)

MersennetOrders state includes:
- **Markets**: $M = \{marketId \rightarrow (symbol, tickSize, lotSize, lastPrice)\}$
- **Orders**: $O = \{orderId \rightarrow (owner, market, side, price, size, tif)\}$
- **Order Books**: $B = \{marketId \rightarrow (bids, asks)\}$
- **Accounts**: $A_{orders} = \{owner \rightarrow (collateral, openOrders, positions)\}$
- **Positions**: $P = \{(owner, market) \rightarrow (size, entryPrice, realizedPnl)\}$

Market structure:
$$Market(id) = (symbol \in \Sigma^*, tickSize \in \mathbb{U}_{256}, lotSize \in \mathbb{U}_{256}, lastPrice \in \mathbb{U}_{256})$$

Order structure:
$$Order(id) = (owner \in \mathbb{A}_{20}, market \in \mathbb{N}, side \in \{Buy, Sell\}, price \in \mathbb{U}_{256}, size \in \mathbb{U}_{256}, tif \in \{GTC, IOC, FOK\})$$

Position structure:
$$Position(owner, market) = (size \in \mathbb{Z}_{128}, entryPrice \in \mathbb{U}_{256}, realizedPnl \in \mathbb{Z}_{128})$$

#### 3.1.3 Bridge State ($S_{bridge}$)

Bridge state consists of two FIFO queues:
- $Q_{orders \to evm}$: Messages from MersennetOrders to MersennetEVM
- $Q_{evm \to orders}$: Messages from MersennetEVM to MersennetOrders

Each queue is a sequence of messages:
$$Q = [m_1, m_2, \ldots, m_n]$$

Where each message:
$$Message = (nonce \in \mathbb{N}, from \in \{MersennetOrders, MersennetEVM\}, to \in \{MersennetOrders, MersennetEVM\}, payload \in \mathbb{B}^*)$$

### 3.2 State Root Computation

The state root $R$ commits all three domains in **one binary Merkle tree** over sorted key/value pairs:

$$R = \text{MerkleRoot}\left( H(k_1 \,||\, v_1), H(k_2 \,||\, v_2), \ldots, H(k_n \,||\, v_n) \right), \quad k_1 < k_2 < \cdots < k_n$$

Where $H: \mathbb{B}^* \rightarrow \mathbb{B}_{32}$ is Keccak-256 and $||$ denotes concatenation. The pairs come from six trees: accounts, storage (each slot is its own leaf; there is no per-account storage trie), the MersennetOrders state, the validator registry and the two bridge queues. The root includes neither the height nor the previous root: the block hash links each block to its parent.

The computation proceeds as:
1. Collect every key/value pair of accounts, storage slots, the MersennetOrders state, the validator registry and the bridge queues (records are bincode-encoded; a storage value is its 32-byte word)
2. Sort by key (lexicographically)
3. Hash each pair: $H(k \,||\, v)$
4. Build a binary Merkle tree from the leaf hashes; its root is the state root

### 3.3 Persistence Layer

State is persisted through a pluggable `StateBackend` trait with two embedded key-value backends: **sled** (the default, and the backend of the public testnet and its snapshots) and **redb** (ACID/MVCC, optional, selectable via config). Both expose the same tree layout:

- **Accounts Tree**: `accounts` - Maps addresses to account records
- **Storage Tree**: `storage` - Maps (address, slot) to values
- **MersennetOrders Tree**: `mersennet_orders` - Serialized MersennetOrders state snapshot
- **Validator Registry Tree**: `validator_registry` - Open validator set
- **Bridge Trees**: `bridge_orders_to_evm`, `bridge_evm_to_orders` - Queue snapshots

Each tree is flushed atomically on block commit, ensuring consistency.

### 3.4 State Snapshots

Snapshots enable fast node synchronization:

$$Snapshot = (height \in \mathbb{N}, stateRoot \in \mathbb{B}_{32}, data \in \mathbb{B}^*)$$

Snapshot format:
```rust
SnapshotRecord {
    height: u64,
    state_root: [u8; 32],
    accounts: Vec<(Address, AccountRecord)>,
    storage: Vec<((Address, U256), U256)>,
    mersennet_orders: Option<Vec<u8>>,
    bridge_orders_to_evm: Option<Vec<u8>>,
    bridge_evm_to_orders: Option<Vec<u8>>,
}
```

Snapshots are verified by recomputing the state root and comparing with the embedded hash.

---

## 4. Consensus Mechanism

### 4.1 Terminology

Following conventions from Tendermint, Solana, and Ethereum 2.0:

| Term | Definition |
|------|------------|
| **Validator** | A node that has staked tokens and participates in consensus by re-executing each block and broadcasting a signed finality vote |
| **Stake** | Tokens locked in a bonding account; voting power is proportional to stake |
| **Proposer** | The validator designated to propose a block at a given height; selected round-robin over the address-sorted active set |
| **Finality vote** | A signed message over `(height, blockHash)` that a validator gossips after re-executing the block |
| **Prevote / Precommit** | Messages of the two-round design option (prevote, then precommit after 2/3 prevotes); not used on the testnet |
| **Finality** | A block is finalized when signed finality votes from more than 2/3 of the active stake (⌊2S/3⌋ + 1) are observed; finalized blocks never roll back under honest majority |
| **Slashing** | Economic penalty (stake loss) for Byzantine behavior. Downtime is never slashed (missed slots lead to benching and jailing); penalties for double-signing are planned before mainnet |
| **Unbonding** | Process of withdrawing stake; requires waiting through an unbonding period (7,200 blocks on the testnet) |
| **Super majority** | More than 2/3 of the active stake; threshold for finality |

### 4.2 Proof-of-Stake Overview

Mersennet uses a Proof-of-Stake (PoS) consensus mechanism with the following properties:

- **Validator Set**: Dynamic set of staked validators
- **Proposer Selection**: Round-robin based on block height
- **Finality**: more than 2/3 of active stake (⌊2S/3⌋ + 1)
- **Penalties**: benching and jailing for downtime (never slashed); penalties for double-signing planned before mainnet
- **Unbonding**: Time-locked stake withdrawal

### 4.3 Validator Model

A validator is defined as a pair $(addr, stake) \in \mathbb{A}_{20} \times \mathbb{U}_{256}$:

$$\text{Validator} = (addr \in \mathbb{A}_{20},\, stake \in \mathbb{U}_{256})$$

where $\mathbb{A}_{20}$ denotes 20-byte addresses and $\mathbb{U}_{256}$ denotes 256-bit unsigned integers.

The validator set at height $t$:
$$V_t = \{v_1, v_2, \ldots, v_n\}$$

Let $s_v$ denote the stake of validator $v$. Total stake:
$$S_{\mathrm{total}}(t) = \sum_{v \in V_t} s_v$$

### 4.4 Proposer Selection

The proposer for block at height $h$ is selected deterministically. Let $L_t = (v_1, v_2, \ldots, v_n)$ be the active set at height $t$ sorted by address, without the validators benched for the rest of the epoch. Then:

$$\text{proposer}(h, r) = L_t[((h + r) \bmod n) + 1]$$

where $n$ is the length of $L_t$ and $r$ is the round (0 unless the elected leader timed out). The selection does not weigh stake.

This ensures fair rotation and prevents proposer centralization.

### 4.5 Finality Votes

Each block is finalized by signed finality votes, which give Byzantine Fault Tolerant (BFT) finality in one voting step:

#### 4.5.1 Vote Structure

After re-executing a block, each validator signs one finality vote over $(height, blockHash)$ and gossips it. Every node counts the stake behind the votes it has seen for that hash. (A two-round design, with a prevote phase and a precommit phase after 2/3 prevotes, is a design option; it is not what the testnet runs.)

#### 4.5.2 Voting Threshold

The finality threshold is:
$$T = \left\lfloor \frac{2 \cdot S_{total}}{3} \right\rfloor + 1$$

where $S_{total}$ is the stake of the active set. A block is finalized when $S_{votes} \geq T$, where $S_{votes}$ is the stake of the validators whose finality votes for its hash have been observed.

#### 4.5.3 Round Timeout

If the elected leader does not produce a block in time (about 8 seconds on the testnet: 3 block times + 2 s), every node moves to the next round, which rotates leadership to the next validator. On the live network a validator that misses its leader slots is **benched and then jailed, never slashed**; the timeout penalty below is a dormant parameter kept for the two-round design.

### 4.6 Penalties

Downtime is **never slashed**: missed slots lead to benching and jailing (§4.9). Penalties for double-signing are planned before mainnet. The parameters below describe that planned design and may change before mainnet.

#### 4.6.1 Planned Penalty Types

1. **Double-Sign**: Validator signs conflicting blocks at the same height/round
2. **Timeout**: a dormant parameter; downtime is benched and jailed instead

#### 4.6.2 Base Penalties (planned)

Base penalty rates (in basis points), as carried in the node configuration:
- Double-sign: $P_{double} = 500$ bps (5% of stake)
- Timeout: $P_{timeout} = 100$ bps (1% of stake), dormant; not applied on the live network (downtime → benching/jail)

#### 4.6.3 Escalation Mechanism (planned)

Penalties escalate based on:
- **Offense Count**: Number of previous offenses by the validator
- **Consecutive Misses**: Number of consecutive rounds missed

Escalated penalty:
$$P_{escalated} = P_{base} + (offenses \cdot step) + (consecutiveMisses \cdot step)$$

Capped at:
$$P_{max} = \max(P_{base}, escalationMax)$$

Where:
- $step = 25$ bps (escalation step)
- $escalationMax = 1000$ bps (maximum escalation)

Final slash amount:
$$slashAmount = stake \cdot \frac{P_{escalated}}{10,000}$$

#### 4.6.4 Slashing Execution (planned)

In the planned design, slashing proceeds in order:
1. Slash from unbonding queue (if any)
2. Slash from active stake
3. Remove validator if stake reaches zero

### 4.7 Unbonding Period

Validators must wait through an unbonding period before withdrawing stake:

$$unlockHeight = currentHeight + unbondingPeriod$$

Default unbonding period in the consensus engine: 2 blocks (configurable); the public testnet's open validator set uses `validator_set.unbonding_blocks` = 7,200 (~4 h).

During unbonding, stake cannot be used for voting. Downtime is never slashed (it leads to benching and jailing); penalties for double-signing are planned before mainnet.

### 4.8 Block Rewards

#### 4.8.1 Reward Calculation

Block reward at height $h$:
$$R(h) = R_0 \cdot 2^{-\lfloor h / H \rfloor}$$

Where:
- $R_0$ = initial reward per block ($2^{61} - 1$ wei ≈ 2.3 MRSN)
- $H$ = halving interval (33,550,336 blocks, the 5th perfect number $2^{12}(2^{13}-1)$; ~2.1 years at the public testnet's 2s block cadence, ~1.06 years at the code-default 1s)

In the reward rule, the reward is limited by the supply left under the cap (the design limit):
$$R_{effective}(h) = \min(R(h), S_{max} - S_{minted}(h))$$

#### 4.8.2 Reward Distribution

Rewards are distributed proportionally to stake:

$$reward_v = R_{\mathrm{effective}} \cdot \frac{s_v}{S_{\mathrm{total}}}$$

If $S_{\mathrm{total}} = 0$, rewards are burned.

#### 4.8.3 Supply Cap

The supply cap is $S_{max} = 2^{89} - 1$ wei ≈ 618.97M MRSN, a Mersenne prime and the design limit of the supply, not the target circulating supply. Block-reward emission follows the halving schedule and converges to ≈ 154.72M MRSN, well below the cap. Genesis amounts follow the token decision, published after review.

In the reward rule, once $S_{minted} \geq S_{max}$ no further rewards are minted; the converging emission schedule stays far below that point.

### 4.9 Validator Changes

On the public testnet, validator-set changes go through the staking precompile at `0x…0400` (`registerValidator`, `addSelfStake`, `delegate`, `undelegate`, `unregisterValidator`; 1,000 MRSN minimum self-stake; up to 50 validators by self + delegated stake form the active set at each 1,800-block epoch, 12 before block 2,127,600). At the engine level, changes are queued and applied at block boundaries:

- **Stake**: Add stake to existing validator or create new validator
- **Unbond**: Begin unbonding process for stake amount
- **Slash**: Immediate stake reduction with penalty

Changes are applied in order: slashes → unbonds → stakes.

### 4.10 HotStuff-2 Protocol *(v6.0)*

Mersennet's codebase implements HotStuff-2 [12] as a two-phase BFT consensus pipeline. **The live testnet finalizes blocks with leader-gated BFT: a round-robin leader over the address-sorted active set (benched validators skipped) and one signed finality vote per validator, final at ⌊2S/3⌋ + 1 of active stake. HotStuff-2 is implemented in the codebase (`crates/core/src/hotstuff2.rs`) as a design option; it is not active on the testnet.** Its design needs two phases instead of three while keeping the same safety guarantees.

#### 4.10.1 Protocol Overview

HotStuff-2 achieves BFT consensus in two phases (prepare + commit) instead of three, through a key insight: **two phases are sufficient for BFT** when the view-change mechanism is optimized. The protocol maintains:

- **Linear communication complexity**: $O(n)$ in the happy path, $O(n^2)$ worst case
- **Optimistic responsiveness**: Proceeds at network speed, not timeouts, when the leader is honest
- **2-chain commit rule**: A block is committed when it has a direct QC and a subsequent round's QC

#### 4.10.2 Quorum Certificates

A Quorum Certificate (QC) is cryptographic proof that $\geq 2/3$ of stake has voted for a specific block:

$$QC = (blockHash, height, round, signers, aggregateStake)$$

Where $aggregateStake \geq T = \lfloor 2S_{total}/3 \rfloor + 1$.

QCs replace the separate prevote/precommit tallies of CometBFT with a single, compact proof of quorum.

#### 4.10.3 Protocol Phases

**Phase 1: Propose**
The leader for round $r$ creates a proposal containing:
$$Proposal = (blockHash, height, round, proposer, parentQC, justify)$$

Where:
- $parentQC$: QC from the previous round (chain linkage)
- $justify$: Highest QC known to the proposer (safety proof)

**Phase 2: Vote**
Validators receiving a valid proposal vote if it satisfies the safety rules:
$$Vote = (blockHash, height, round, voter, voterStake)$$

When the leader collects votes totaling $\geq T$ stake, it forms a QC.

#### 4.10.4 The 2-Chain Commit Rule

This is the core innovation. A block $B$ at round $r$ is **committed** when:

1. A QC exists for $B$ at round $r$ (call it $QC_r$)
2. A QC exists for some block $B'$ at round $r+1$ where $B'$ extends $B$ (call it $QC_{r+1}$)

Formally:
$$\text{commit}(B) \iff \exists\, QC_r(B) \land \exists\, QC_{r+1}(B') : B' \text{ extends } B \land r' = r + 1$$

This is one fewer round than HotStuff's 3-chain rule (prepare → pre-commit → commit) and CometBFT's three-phase approach (prevote → precommit → commit).

**Phase comparison:**

| Protocol | Phases | Rounds to Commit |
|----------|--------|------------------|
| CometBFT/Tendermint | 3 (prevote, precommit, commit) | 3 |
| HotStuff (original) | 3 (prepare, pre-commit, commit) | 3 |
| **HotStuff-2** | **2 (prepare, commit)** | **2** |
| Jolteon/DiemBFT | 2 (+ quadratic view-change) | 2 |

#### 4.10.5 Safety Rules

A validator votes on a proposal only if:
1. $proposal.round > lastVotedRound$ (no equivocation)
2. $proposal$ extends $lockedQC$ OR $proposal.justify.round > lockedQC.round$ (locking rule)

The locking rule ensures that once a validator locks on a QC, it will not vote for conflicting proposals unless presented with a strictly higher QC, guaranteeing that committed blocks cannot be reverted.

#### 4.10.6 Timeout and View Change

If a round does not produce a QC within $timeout(r)$ milliseconds:

$$timeout(r) = baseTimeout + (r - lastCommittedRound) \cdot timeoutDelta$$

Validators broadcast a Timeout message containing their highest QC. When $\geq 2/3$ of stake has timed out, all validators advance to the next round using the highest QC from the timeout messages:

$$\text{advance}(r+1, \max_{i \in T}(highQC_i))$$

This ensures liveness: even if leaders fail, the protocol eventually progresses.

#### 4.10.7 Leader Election

Leaders are selected deterministically. The live network uses a stake-agnostic round-robin over the active set (`leader(height, round) = validators[(height + round) mod n]`, skipping benched validators), while a weighted round-robin based on stake is a design option:

$$leader(round) = validators[\text{weighted\_index}(round)]$$

Where $\text{weighted\_index}$ assigns rounds to validators proportionally to their stake, ensuring fair block production.

#### 4.10.8 Integration with Consensus Engine

The engine exposes a HotStuff-2 entry point, used by tests and benchmarks, not by the live node:

```rust
pub fn run_hotstuff2_round(&mut self, block_hash: B256, height: u64) -> HotStuff2Result
```

On first invocation, the HotStuff-2 state machine is initialized from the current validator set. In production the node runs the leader-gated protocol instead: one elected leader per height produces the block, every validator re-executes it and gossips a signed finality vote, and the height finalizes once votes covering more than 2/3 of active stake (⌊2S/3⌋ + 1) are observed. Leader election is deterministic round-robin over `(height + round)`, with timeout-based round rotation for failover.

---

## 5. Execution Engine

### 5.1 EVM Compatibility

Mersennet maintains full EVM compatibility using **revm** (Rust EVM):

- **Spec ID**: Prague with EOF (`PRAGUE_EOF`, a pre-final Prague spec); type-4 (EIP-7702) transactions are refused
- **Opcodes**: All standard EVM opcodes supported
- **Precompiles**: Standard Ethereum precompiles 0x01-0x0a (ecrecover, sha256, etc.); the BLS12-381 precompiles are not available
- **Gas Metering**: Accurate gas accounting per opcode
- **Block values**: on this testnet `block.timestamp`, `blockhash`, `block.coinbase` and `block.prevrandao` do not yet return what Ethereum returns, so contracts that depend on them do not behave as on Ethereum yet; a coming release changes this

### 5.2 Transaction Model

Transactions follow the standard Ethereum format:

$$Tx = (from, to?, value, data, gasLimit, gasPrice, nonce, chainId?)$$

Where:
- **from**: 20-byte sender address (externally owned or contract)
- **to**: 20-byte recipient address, or null for contract creation
- **value**: Amount of native token to transfer (in wei)
- **data**: Arbitrary byte payload (e.g., contract call parameters, deployed bytecode)
- **gasLimit**: Maximum gas the transaction may consume
- **gasPrice**: Fee per unit gas (must be ≥ base fee for inclusion)
- **nonce**: Sender's transaction count; prevents replay and enforces ordering
- **chainId**: Network identifier; prevents cross-chain replay when provided

Transaction hash: for standard Ethereum transactions (legacy, EIP-2930, EIP-1559) it is the Keccak-256 hash of the raw signed envelope, as on Ethereum:
$$H_{tx} = \text{Keccak256}(rawSignedEnvelope)$$

**Example**: A simple transfer of 1 ETH from Alice to Bob:
- from = Alice's address
- to = Bob's address
- value = 10^18 wei
- data = empty
- gasLimit = 21000 (standard transfer)
- gasPrice = 20 gwei
- nonce = 5 (Alice's 6th transaction)

The total fee paid is gasUsed × gasPrice; any unused gas is effectively "refunded" (never charged). For contract creation, to is null and data contains the deployed bytecode.

### 5.3 Mempool

The mempool maintains pending transactions with fee-based prioritization:

#### 5.3.1 Structure

The mempool maintains three pools (**pending**: executable; **queued**: future-nonce; **base-fee**: priced below the current base fee), each organized by sender:
$$Pool = \{sender \rightarrow \{nonce \rightarrow Tx\}\}$$

Each sender's transactions are ordered by nonce, and transactions are promoted or demoted between pools as nonces and the base fee move.

#### 5.3.2 Limits

- **Max Total**: Maximum transactions across all senders (default: 10,000)
- **Max Per Sender**: Maximum transactions per sender (default: 1,000)

#### 5.3.3 Eviction Policy

When mempool is full, transactions are evicted by:
1. Lowest fee first
2. Replacement requires fee bump: $fee_{new} \geq fee_{old} \cdot (1 + bumpBps / 10,000)$

Default bump: 1,000 bps (10%).

### 5.4 Transaction Validation

Before execution, transactions are validated:

1. **Basic Checks**:
   - $gasLimit \leq blockGasLimit$
   - $chainId$ matches (if provided)
   
2. **State Checks**:
   - $nonce \geq \mathrm{nonce}(a)$ (nonce too low rejected; $a$ = sender account)
   - $gasPrice \geq baseFee$ (gas price too low rejected)
   - $balance \geq gasCost + value$ (insufficient balance rejected)

Where:
$$gasCost = gasLimit \cdot gasPrice$$

### 5.5 Transaction Execution

Transaction execution follows standard EVM semantics:

1. **Environment Setup**:
   - Block number, coinbase, gas limit, base fee
   - Transaction caller, gas limit, gas price, nonce, value, data
   - Transaction kind (Call or Create)

2. **Execution**:
   - Execute EVM bytecode via revm
   - Track gas consumption
   - Capture logs and output

3. **State Updates**:
   - Update account balances (deduct gas + value)
   - Update account nonces
   - Update storage (if modified)
   - Deploy contracts (if creation)

### 5.6 Receipt Generation

After execution, a receipt is generated:

$$Receipt = (success, gasUsed, output, createdAddress?, logs, error?)$$

Receipts are indexed by transaction hash for RPC queries.

### 5.7 Block Execution Flow

Block execution proceeds as:

1. **Transaction Selection**:
   - Sort senders by highest ready fee
   - For each sender, select transaction with expected nonce
   - Stop when block gas limit reached

2. **Execution Loop**:
   - Execute selected transactions sequentially
   - Track cumulative gas usage
   - Generate receipts

3. **State Commit**:
   - Commit EVM state changes
   - Commit MersennetOrders state changes
   - Commit bridge queue changes
   - Compute state root

4. **Block Finalization**:
   - Run consensus finality rounds
   - Apply validator changes
   - Distribute rewards
   - Index domain events

### 5.8 Parallel EVM Execution *(v6.0)*

Mersennet v6.0 adds parallel transaction execution using optimistic concurrency control, inspired by Block-STM [10], Grevm [13], and Monad's [8] pipelining architecture, designed for multi-core utilization while preserving sequential execution semantics. *Status: implemented in the codebase, not active on the testnet; blocks execute sequentially.*

#### 5.8.1 Architecture

The `ParallelExecutor` operates in five phases:

```
Transactions ──► Dependency Analysis ──► Group Formation ──► Parallel Execution ──► MVCC Validation ──► State Merge
                      │                       │                      │                      │
                 Read/Write Sets         Union-Find           Forked DBs            Conflict Check
```

**Phase 1: Static Dependency Analysis**

For each transaction $tx_i$, compute its access set:
$$A(tx_i) = (R_i, W_i)$$

Where:
- $R_i$ = set of addresses read (from, to, contract)
- $W_i$ = set of addresses written (from, to)

For simple transfers: $R_i = \{from_i\}$, $W_i = \{from_i, to_i\}$.
For contract calls: $R_i = \{from_i\}$, $W_i = \{from_i, to_i, contract_i\}$.

The coinbase address is deliberately excluded from access sets to avoid collapsing all transactions into a single group (every transaction pays gas to coinbase).

**Phase 2: Group Formation (Union-Find)**

Transactions with overlapping write sets are grouped together:
$$tx_i \sim tx_j \iff W_i \cap (R_j \cup W_j) \neq \emptyset \lor W_j \cap (R_i \cup W_i) \neq \emptyset$$

Using a Union-Find data structure, transactions are partitioned into disjoint groups $G_1, G_2, \ldots, G_k$ where transactions in different groups have completely independent state access.

**Phase 3: Parallel Execution**

Each group $G_i$ is executed on a separate thread using `std::thread::scope`:

$$\forall i \in [1, k]: \text{thread}_i \leftarrow \text{execute}(G_i, \text{fork}(DB))$$

Each thread operates on a cloned `InMemoryDB` fork. Within a group, transactions execute sequentially to respect intra-group ordering.

**Phase 4: MVCC Validation**

Multi-Version Concurrency Control memory stores speculative writes:
$$MVCC[address][tx\_index] = AccountInfo$$

After parallel execution, validation checks that no cross-group conflicts occurred:
$$\forall tx_i \in G_a, tx_j \in G_b (a \neq b): W_i \cap W_j = \emptyset$$

If validation fails, the block falls back to sequential execution.

**Phase 5: State Merge**

Since groups have disjoint write sets, the forked DB snapshots are merged directly. Coinbase balance deltas (gas payments) are accumulated across all groups:

$$balance_{coinbase} = balance_{coinbase}^{base} + \sum_{g \in Groups} \Delta_{coinbase}^g$$

#### 5.8.2 Fallback

The parallel executor automatically falls back to sequential execution when:
- Transaction count < 8 (overhead exceeds benefit)
- Only one group is found (all transactions conflict)
- MVCC validation detects a conflict

#### 5.8.3 Comparison with Other Parallel EVM Implementations

| System | Approach | Dependency Detection | Conflict Resolution |
|--------|----------|---------------------|-------------------|
| Solana/Sealevel | Declared access lists | Upfront (developer) | Reject on conflict |
| Monad | Optimistic + pipeline | Runtime | Re-execute |
| Sei v2 | Optimistic | Runtime | Re-execute |
| Grevm/Block-STM | DAG + optimistic | Static + runtime | Re-execute |
| **Mersennet** | **Static analysis + MVCC** | **Static (heuristic) + runtime validation** | **Fallback to sequential** |

Mersennet's approach prioritizes correctness: static analysis groups most independent transactions correctly, MVCC validation catches edge cases, and sequential fallback guarantees correctness even in adversarial scenarios.

### 5.9 CLOB Precompile *(v6.0)*

The CLOB Precompile is Mersennet's defining innovation: a custom EVM precompile at address `0x0000000000000000000000000000000000000100` that gives Solidity smart contracts **direct, atomic access** to the MersennetOrders matching engine.

#### 5.9.1 Motivation

Without a native order book precompile, smart contract interaction with order books requires one of:
1. **Separate transactions**: Submit order in tx1, observe fill in tx2 (non-atomic, MEV-vulnerable)
2. **Bridge messages**: Send message to order book chain, wait for response (latency, complexity)
3. **Contract-based CLOB**: Implement matching in Solidity (gas-intensive; a precompile `placeOrder` call costs 50,000 gas, and a whole order transaction about 70,000 gas)

The CLOB Precompile eliminates these limitations. A single Solidity call can atomically:
1. Place an order on MersennetOrders
2. Receive the fill result
3. Execute follow-up logic based on the fill
4. All within one EVM transaction, one block, one state

#### 5.9.2 Interface (Solidity)

A subset of the precompile ABI; the [order book page](/architecture/order-book/) documents every function.

```solidity
interface IMersennetOrders {
    function placeOrder(uint64 marketId, bool isBuy, uint256 price, uint256 size, uint8 tif)
        external returns (uint256 orderId, uint256 filled, uint256 remaining);
    
    function cancelOrder(uint256 orderId) external returns (bool success);
    
    function depositCollateral(uint256 amount) external returns (bool success);
    
    function withdrawCollateral(uint256 amount) external returns (bool success);
    
    function getPosition(uint64 marketId) external view returns (int128 size, uint256 entryPrice);
    
    function getCollateral() external view returns (uint256 collateral);
    
    function isLiquidatable(address account) external view returns (bool);
    
    function getBestBidAsk(uint64 marketId) external view returns (uint256 bestBid, uint256 bestAsk);
}
```

#### 5.9.3 Gas Costs

| Function | Gas Cost | Rationale |
|----------|----------|-----------|
| `placeOrder` | 50,000 | State mutation + matching |
| `cancelOrder` | 20,000 | Order removal |
| `depositCollateral` | 25,000 | Balance update |
| `withdrawCollateral` | 25,000 | Balance update + margin check |
| `getPosition` | 5,000 | Read-only |
| `getCollateral` | 3,000 | Read-only |
| `isLiquidatable` | 10,000 | Multi-position scan |
| `getBestBidAsk` | 5,000 | Read-only |

An order transaction (a signed call to `placeOrder`) uses about 70,000 gas in total, with deterministic price-time priority matching.

#### 5.9.4 Implementation Architecture

The precompile uses a global context pattern for state access:

```
Block Execution Start
    └─► set_mersennet_orders_context(Arc<Mutex<MersennetOrdersState>>)
         │
         ├─► execute_tx_1 (EVM sees precompile at 0x0100)
         │    └─► CALL to 0x0100 → decode ABI → route to handler → mutate MersennetOrders state
         ├─► execute_tx_2 ...
         └─► ...
    └─► clear_mersennet_orders_context()
Block Execution End
```

The `Arc<Mutex<MersennetOrdersState>>` is shared between the EVM execution context and the precompile handlers, ensuring that state mutations from precompile calls are immediately visible to subsequent transactions in the same block.

#### 5.9.5 Use Cases Enabled

**1. Vault-Order Composability:**
```solidity
contract TradingVault {
    function rebalance(uint64 market, uint256 price, uint256 size) external {
        IMersennetOrders orders = IMersennetOrders(0x0100);
        (uint256 id, uint256 filled, ) = orders.placeOrder(market, true, price, size, 1);
        if (filled > 0) {
            // Update vault accounting based on fill
            _updatePositions(market, filled, price);
        }
    }
}
```

**2. Liquidation Bot:**
```solidity
contract LiquidationBot {
    function liquidateAndHedge(address target, uint64 market) external {
        IMersennetOrders orders = IMersennetOrders(0x0100);
        if (orders.isLiquidatable(target)) {
            // Liquidate target's position
            // Simultaneously hedge by placing opposite order
            (int128 size, ) = orders.getPosition(market);
            orders.placeOrder(market, size > 0, 0, uint256(size > 0 ? size : -size), 1); // IOC
        }
    }
}
```

**3. Automated Market Making:**
```solidity
contract MersennetMM {
    function refreshQuotes(uint64 market, uint256 mid, uint256 spread, uint256 size) external {
        IMersennetOrders orders = IMersennetOrders(0x0100);
        orders.placeOrder(market, true,  mid - spread, size, 0);  // GTC bid
        orders.placeOrder(market, false, mid + spread, size, 0);  // GTC ask
    }
}
```

---

## 6. MersennetOrders Matching Engine

### 6.1 Overview

MersennetOrders is a deterministic order matching engine designed for high-throughput trading with provable correctness. It supports limit orders with the time-in-force (TIF) options GTC, IOC and FOK. There is no separate market order type: a marketable IOC limit order plays that role.

### 6.2 Market Model

A market is defined as:
$$Market = (id, symbol, tickSize, lotSize, lastPrice)$$

Where:
- $id \in \mathbb{N}$: Unique market identifier
- $symbol \in \Sigma^*$: Market symbol (e.g., "BTC-PERP")
- $tickSize \in \mathbb{U}_{256}$: The market's published price step
- $lotSize \in \mathbb{U}_{256}$: The market's published order size
- $lastPrice \in \mathbb{U}_{256}$: Last traded price

### 6.3 Order Types

#### 6.3.1 Limit Orders

Limit orders specify a maximum (buy) or minimum (sell) execution price:

$$LimitOrder = (owner, market, side, price, size, tif)$$

Where:
- $side \in \{Buy, Sell\}$
- $price \in \mathbb{U}_{256}$: Limit price
- $size \in \mathbb{U}_{256}$: Order quantity
- $tif \in \{GTC, IOC, FOK\}$: Time-in-force

#### 6.3.2 Time-in-Force Options

- **GTC (Good-Till-Canceled)**: Order remains in book until filled or canceled
- **IOC (Immediate-Or-Cancel)**: Fill immediately at limit price, cancel remainder
- **FOK (Fill-Or-Kill)**: Fill completely at limit price or reject entirely

### 6.4 Order Book Structure

Order books maintain price levels using BTreeMap for efficient range queries:

$$OrderBook = (bids: \text{BTreeMap}_{\prec}(\mathbb{U}_{256}, \text{VecDeque}(\text{OrderId})), asks: \text{BTreeMap}_{\succ}(\mathbb{U}_{256}, \text{VecDeque}(\text{OrderId})))$$

- **Bids**: Sorted descending by price (highest first); $\text{BTreeMap}$ with reverse ordering
- **Asks**: Sorted ascending by price (lowest first)
- **Queues**: VecDeque for FIFO ordering within each price level (time priority)

#### 6.4.1 Algorithmic Complexity

| Operation | Time Complexity | Space |
|-----------|-----------------|-------|
| Insert order (resting) | $O(\log L + 1)$ | $O(1)$ |
| Cancel order | $O(\log L + k)$ | $O(1)$ |
| Match (find best level) | $O(1)$ (min/max of BTreeMap) | - |
| Match (iterate levels) | $O(L \cdot \bar{k})$ worst case | - |
| Get order book view | $O(L \cdot \bar{k})$ | $O(L)$ |

Where $L$ = number of price levels, $k$ = orders at a level, $\bar{k}$ = average orders per level. For liquid markets, $L$ is typically $O(10^2)$ to $O(10^3)$, $\bar{k} \approx O(1)$ to $O(10)$.

### 6.5 Matching Algorithm

The matching algorithm is deterministic and follows price-time priority:

#### 6.5.1 Matching Process

For a taker order $O_t = (side_t, price_t, size_t)$:

1. **Find Matching Levels**:
   - If $side_t = Buy$: Find asks with $price \leq price_t$
   - If $side_t = Sell$: Find bids with $price \geq price_t$

2. **Iterate Price Levels**:
   - Process levels in best-price-first order
   - Within each level, process orders FIFO (oldest first)

3. **Fill Calculation**:
   For each maker order $O_m$:
   $$fill = \min(size_t, size_m)$$
   
   Update:
   - $size_t = size_t - fill$
   - $size_m = size_m - fill$

4. **Position Updates**:
   After each fill, update positions (the fill prints at the maker's resting price):
   - Buyer position: $size_{buyer} = size_{buyer} + fill$, entry price per the weighted average of §6.8.1
   - Seller position: $size_{seller} = size_{seller} - fill$, entry price per the weighted average of §6.8.1

5. **Order Removal**:
   - Remove maker order if $size_m = 0$
   - Remove taker order if $size_t = 0$ or TIF requires cancellation

#### 6.5.2 Trade Generation

Each fill generates a trade record:

$$Trade = (taker, maker, market, side, price, size)$$

Trades are emitted as domain events and indexed for querying.

#### 6.5.3 Matching Determinism

Matching is fully deterministic:
- Price levels processed in sorted order
- Orders within level processed FIFO
- No randomness or external dependencies
- Same input orders produce same output trades

#### 6.5.4 Worked Example: Price-Time Priority Matching

Consider market "MERSENNET-PERP" with tick size 1 and lot size 1. Orders are written as price × size. Order book state:

**Bids**: 100 × 5 (Alice), 100 × 5 (Bob), 99 × 3 (Carol)  
**Asks**: 101 × 2 (Dave), 102 × 4 (Eve)

At 100, Alice's bid came first (time priority) and Bob's second. Dave's ask at 101 is the best ask.

**Taker order**: Frank submits Buy 100 × 8, GTC.

Matching proceeds:
1. Best ask: Dave at 101. 101 ≤ 100? No. No matching asks.
2. Frank's order rests behind the earlier bids at 100. New bids: 100 × 5 (Alice), 100 × 5 (Bob), 100 × 8 (Frank), 99 × 3 (Carol).

**Taker order**: Grace submits Sell 99 × 7, IOC.

Matching proceeds:
1. Best bid level: 100. 100 ≥ 99? Yes. Alice is first in the queue: fill min(7, 5) = 5 at 100, Alice's resting price. Alice is filled; Grace has 2 left.
2. Next in the queue: Bob. Fill min(2, 5) = 2 at 100. Bob has 3 left; Grace is filled, so nothing is left for her IOC to discard.
3. Trades: (taker=Grace, maker=Alice, market=MERSENNET-PERP, side=Sell, price=100, size=5) and (taker=Grace, maker=Bob, side=Sell, price=100, size=2).

**Taker order**: Henry submits Sell 100 × 6, FOK.

Available liquidity at ≥ 100: Bob 3 + Frank 8 = 11. Need 6. Available 11 ≥ 6, so the FOK order can fill completely.
1. Bob first: fill 3 at 100. Then Frank: fill 3 at 100. Frank has 5 left.
2. Trades: (taker=Henry, maker=Bob, side=Sell, price=100, size=3) and (taker=Henry, maker=Frank, side=Sell, price=100, size=3).

Final book: Bids: 100 × 5 (Frank), 99 × 3 (Carol). Asks unchanged: 101 × 2 (Dave), 102 × 4 (Eve).

This example illustrates price-time priority (Frank, added last at 100, fills after Alice and Bob), fills at the maker's resting price (Grace's limit was 99, she sold at 100), TIF semantics (IOC fills what it can at once, FOK all-or-nothing), and a deterministic outcome.

### 6.6 Risk Management

#### 6.6.1 Margin Requirements

**Initial Margin**:
$$IM = notional \cdot \frac{initialMarginBps}{10,000}$$

Where:
$$notional = price \cdot size$$

**Maintenance Margin**:
$$MM = notional \cdot \frac{maintenanceMarginBps}{10,000}$$

Default values:
- Initial margin: 0 bps (disabled by default, configurable)
- Maintenance margin: 0 bps (disabled by default, configurable)

The testnet uses 10% initial and 5% maintenance margin since block 1,605,600.

**Collateral backing.** Collateral is designed to stay 1:1 with escrowed native MRSN, and it is monitored. `depositCollateral` transfers the requested amount of native MRSN from the caller into the precompile's own address (`0x0100`) before crediting the account's collateral; the native debit happens first, so a deposit the caller cannot cover reverts and no collateral is created. `withdrawCollateral` validates the margin requirement, decrements collateral, and pays the native MRSN back out of the escrow. Because deposits and withdrawals only relocate native MRSN between the caller and the escrow, total supply is conserved. (The unsigned `mersennet_orders_depositCollateral` JSON-RPC helper is refused on public nodes; on devnets with `allow_unsigned_orders_rpc` it submits the same precompile call.)

#### 6.6.2 Account Equity

Account equity includes collateral and unrealized PnL:

$$\text{Equity} = \text{Collateral} + \sum_{p \in P} \text{UnrealizedPnL}(p)$$

where $P$ is the set of positions for the account. Unrealized PnL for a position $p$:
$$\text{UnrealizedPnL}(p) = \text{size}(p) \cdot (\text{markPrice} - \text{entryPrice}(p))$$

Since block 3,102,100 positions are marked at a **bounded mark price**: once per block it moves at most 2% toward the median of the market's last trade and its best bid and ask, and a breaker halts a market whose mark reaches 3x or one third of its mark at the start of the epoch. (Before that block the mark was the last traded price, falling back to the entry price.)

#### 6.6.3 Liquidation

An account is liquidatable when:
$$\text{Equity} < \text{MaintenanceMargin}$$

Liquidation process:
1. Cancel all open orders
2. Close the positions at the book (realized PnL applied); since block 3,102,100 the closing sweep fills only within 5% of the bounded mark price, and what is left stays open for the next call
3. Collateral cannot go below zero: a shortfall is covered by the insurance fund, and what remains is recorded as bad debt

### 6.7 Order Lifecycle

1. **Submission**: Order validated, margin checked, matching attempted
2. **Partial Fill**: Remaining size placed in order book (if GTC)
3. **Full Fill**: Order removed, trades generated
4. **Cancellation**: Order removed from book, open orders list updated
5. **Expiration**: IOC/FOK orders expire if not fully filled

### 6.8 Position Management

Positions track:
- **Size**: Long (positive) or short (negative)
- **Entry Price**: Volume-weighted average price (VWAP)
- **Realized PnL**: Cumulative realized profit/loss

#### 6.8.1 Entry Price Update (Weighted Average)

When adding to a position, the new entry price is the volume-weighted average:

$$\text{entryPrice}_{new} = \frac{|size_{old}| \cdot \text{entryPrice}_{old} + fill \cdot price}{|size_{old}| + fill}$$

For reducing a position (partial close), realized PnL is:
$$\text{realizedPnl} += \text{sign}(size) \cdot fill \cdot (price - \text{entryPrice})$$

For reversing (e.g., long 10 → short 5): close full position (realize PnL), then open opposite with remaining fill.

#### 6.8.2 Complexity of Position Updates

- **Add/Reduce**: $O(1)$, a single hash map lookup and update
- **Full book scan for margin**: $O(|P|)$ where $|P|$ = number of positions per account

Position updates on fills:
- **Opening**: Create new position with fill size and price
- **Adding**: Update size and recalculate entry price (weighted average)
- **Reducing**: Realize PnL, update size and entry price
- **Reversing**: Close position, realize PnL, open opposite position

### 6.9 Frequent Batch Auctions *(v6.0)*

Mersennet v6.0 adds Frequent Batch Auctions (FBA) as an alternative matching mode for MersennetOrders markets. FBA is designed to remove front-running and MEV extraction by executing all orders within a batch window at a single uniform clearing price. *Status: implemented in the codebase, not active on the testnet; markets match continuously.*

#### 6.9.1 Motivation

In continuous limit order books (CLOBs), the order of arrival determines execution priority. This creates opportunities for:
- **Front-running**: Observing a pending order and executing ahead of it
- **Sandwich attacks**: Placing orders before and after a victim's order to extract value
- **Latency arbitrage**: Exploiting speed advantages to capture stale quotes

FBA eliminates all of these by making order **arrival time within a batch window irrelevant**: only the price matters.

#### 6.9.2 Batch Window

Orders are collected during a configurable batch interval (default: 100ms):

$$\text{BatchWindow} = [t, t + \Delta t]$$

All orders submitted within this window are treated as simultaneous. At the end of the window, the batch auction executes.

#### 6.9.3 Clearing Price Algorithm

The clearing price $p^*$ is determined by the intersection of aggregate supply and demand curves:

**Step 1**: Sort buy orders descending by price, sell orders ascending by price.

**Step 2**: Build cumulative curves:
$$D(p) = \sum_{b \in Buys : price_b \geq p} size_b \quad \text{(demand at or above } p\text{)}$$
$$S(p) = \sum_{s \in Sells : price_s \leq p} size_s \quad \text{(supply at or below } p\text{)}$$

**Step 3**: Find the clearing price, the candidate price that matches the most volume (on a tie, the highest such price):
$$p^* = \arg\max_{p} \min(D(p), S(p))$$

**Step 4**: Determine matched volume:
$$V^* = \min(D(p^*), S(p^*))$$

**Step 5**: If demand exceeds supply at $p^*$, buy orders are pro-rata filled, rounded down:
$$fill_b = \left\lfloor size_b \cdot \frac{V^*}{D(p^*)} \right\rfloor \quad \forall b : price_b \geq p^*$$

Symmetrically for oversupplied sells. Units lost to rounding stay unfilled.

#### 6.9.4 Auction Result

All matched trades execute at the uniform clearing price $p^*$:

$$AuctionFill = (buyer, seller, price = p^*, size, market)$$

This means **every participant in the batch gets the same price**, eliminating information advantages from speed or ordering.

#### 6.9.5 Worked Example

**Batch orders for market BTC-PERP:**

| Order | Side | Limit Price | Size |
|-------|------|-------------|------|
| Alice | Buy  | 105         | 10   |
| Bob   | Buy  | 100         | 5    |
| Carol | Sell | 98          | 8    |
| Dave  | Sell | 102         | 4    |

**Step 1**: Sort buys descending: Alice(105, 10), Bob(100, 5). Sort sells ascending: Carol(98, 8), Dave(102, 4).

**Step 2**: Candidate prices: {98, 100, 102, 105}
- At $p=98$: $D(98) = 15$, $S(98) = 8$ → Matched = 8
- At $p=100$: $D(100) = 15$, $S(100) = 8$ → Matched = 8
- At $p=102$: $D(102) = 10$, $S(102) = 12$ → Matched = 10
- At $p=105$: $D(105) = 10$, $S(105) = 12$ → Matched = 10

**Step 3**: The most volume, 10, matches at 102 and at 105; on the tie the higher price wins, so $p^* = 105$.

**Step 4**: $V^* = \min(D(105), S(105)) = \min(10, 12) = 10$. Supply exceeds demand, so sells are pro-rata, rounded down:
- Carol: $\lfloor 8 \cdot (10/12) \rfloor = \lfloor 6.67 \rfloor = 6$
- Dave: $\lfloor 4 \cdot (10/12) \rfloor = \lfloor 3.33 \rfloor = 3$

**Result**: All fills at price 105. Alice buys 9 (6 from Carol, 3 from Dave); the tenth unit was lost to rounding and stays unfilled. Bob's order at 100 is below the clearing price and does not fill.

#### 6.9.6 FBA vs. Continuous Matching

| Property | Continuous CLOB | Frequent Batch Auction |
|----------|----------------|----------------------|
| Front-running | Vulnerable | **Immune** |
| Sandwich attacks | Vulnerable | **Immune** |
| Latency advantage | Critical | **Irrelevant** |
| Price discovery | Continuous | Discrete (per batch) |
| Execution latency | Immediate | Batch interval (~100ms) |
| Best for | Low-latency trading | Fairness-critical markets |

The FBA engine is implemented in the codebase, not active on the testnet. In the design it runs alongside the continuous CLOB, and a market can use either mode, or both (continuous with periodic batch settlement).

### 6.10 Insurance Fund and Auto-Deleveraging *(v6.0)*

#### 6.10.1 Insurance Fund

A protocol-level insurance fund backs liquidations. This testnet charges no trading fee; the fund grows from market listing fees (100 MRSN per `createMarket`), half of each liquidation fee (all of it when the caller is the liquidated account) and MRSN anyone adds with `contributeInsurance` (since block 3,102,100):

$$insuranceFund \mathrel{+}= listingFees + \tfrac{1}{2} \cdot liquidationFees + contributions$$

The fund covers liquidation deficits, namely when a liquidated account's losses exceed its collateral:

$$deficit = |losses| - collateral$$

If $deficit > 0$ and $insuranceFund \geq deficit$:
$$insuranceFund -= deficit$$

Otherwise the fund pays what it holds and the rest is recorded as bad debt.

#### 6.10.2 Auto-Deleveraging (ADL)

*Status: implemented in the codebase, not active on the testnet. On the testnet an uncovered loss is covered by the insurance fund, and what remains is recorded as bad debt.*

In the design, when the insurance fund is insufficient to cover a liquidation deficit, the protocol triggers Auto-Deleveraging (ADL). This closes the most profitable opposing positions to absorb the deficit:

1. Rank opposing positions by unrealized PnL (most profitable first)
2. Close positions until deficit is covered
3. Each deleveraged trader's position is reduced pro-rata

ADL is a last-resort mechanism, similar to BitMEX/dYdX's ADL systems.

### 6.11 Match-Time Margin Validation *(v6.0)*

Orders are validated for margin sufficiency at **match time**, not just submission time. This prevents scenarios where account equity drops between order submission and fill:

$$\text{submit\_order}(order) \rightarrow \text{match}(order) \rightarrow \text{check}: equity \geq IM(fill)$$

If the taker can no longer meet margin at match time, matching stops and a GTC remainder rests on the book. A resting maker that can no longer meet margin for its fill is dropped from the book, and matching continues with the next order.

---

## 7. Cross-Domain Bridge

### 7.1 Architecture

The bridge enables secure message passing between MersennetOrders and MersennetEVM domains:

```
MersennetOrders Domain          Bridge Queues          MersennetEVM Domain
     │                           │                       │
     │───enqueue(msg)───────────►│                       │
     │                           │                       │
     │                           │───dequeue(msg)───────►│
     │                           │                       │
     │                           │◄──enqueue(response)───│
     │                           │                       │
     │◄──dequeue(response)───────│                       │
```

### 7.2 Message Format

Bridge messages are structured as:

$$BridgeMessage = (nonce, from, to, payload)$$

Where:
- $nonce \in \mathbb{N}$: Sequential message identifier
- $from, to \in \{MersennetOrders, MersennetEVM\}$: Source and destination domains
- $payload \in \mathbb{B}^*$: Arbitrary byte payload

### 7.3 Queue Management

Each direction has a separate FIFO queue:

- $Q_{orders \to evm}$: MersennetOrders → MersennetEVM
- $Q_{evm \to orders}$: MersennetEVM → MersennetOrders

#### 7.3.1 Enqueue Operation

Enqueueing a message:
1. Increment domain-specific nonce
2. Create message with incremented nonce
3. Append to queue
4. Enforce queue length limit (if configured)

If queue is full, oldest messages are dropped (FIFO eviction).

#### 7.3.2 Dequeue Operation

Dequeueing messages:
1. Remove messages from queue head (FIFO)
2. Process in nonce order
3. Messages included in block for atomic processing

### 7.4 Replay Protection

Nonce sequencing prevents replay attacks:

- Each domain maintains independent nonce counter
- Messages must be processed in nonce order
- Gaps in nonce sequence indicate missing messages
- Duplicate nonces are rejected

### 7.5 Atomicity

Bridge messages are processed atomically within blocks:

- Messages dequeued during block execution
- State changes from both domains committed together
- State root includes bridge queue state
- Rollback on block rejection reverts all changes

### 7.6 Use Cases

Common bridge use cases:

1. **Order Settlement**: MersennetOrders fills trigger EVM contract callbacks
2. **Collateral Management**: EVM contracts deposit/withdraw MersennetOrders collateral
3. **Oracle Integration**: EVM oracles provide price feeds to MersennetOrders
4. **Cross-Domain DeFi**: EVM protocols interact with MersennetOrders positions

### 7.7 Worked Example: EVM-Triggered Collateral Deposit

A DeFi vault contract holds user funds and allocates part of them to MersennetOrders collateral. Flow:

1. **EVM**: User calls `Vault.allocateToOrders(amount)`. Contract validates balance, updates internal accounting.
2. **EVM**: In the same call, the contract calls `depositCollateral(amount)` on the precompile at `0x…0100`, which moves native MRSN from the contract into the escrow.
3. **MersennetOrders**: The contract's order-book account is credited in the same transaction (since block 1,605,600 the calling contract holds its own order-book account). It can now open positions.
4. **EVM**: Contract emits event `CollateralAllocated(user, amount)` for indexers.

Atomicity comes from the single transaction: if it reverts, neither the vault deduction nor the collateral credit is applied. The bridge queue RPC methods (`mersennet_bridge_*`) are disabled on public nodes; collateral moves through the precompile.

### 7.8 Commit-Reveal MEV Protection *(v6.0)*

The Commit-Reveal Pool is designed to protect EVM transactions from MEV through a two-phase submission scheme. *Status: implemented in the codebase, not active on the testnet.*

#### 7.8.1 Problem: MEV in EVM Transactions

Maximal Extractable Value (MEV) arises when validators or block builders can observe pending transactions and exploit them by:
- **Sandwich attacks**: Inserting trades before and after a victim's DEX swap
- **Front-running**: Copying a profitable transaction and executing it first
- **Back-running**: Executing immediately after a price-moving transaction

In 2024, estimated MEV extraction on Ethereum exceeded $600M [14]. For a chain like Mersennet that targets institutional use, MEV protection is essential.

#### 7.8.2 Commit-Reveal Scheme

**Phase 1: Commit**
Users submit a commitment hash:
$$commitment = H(encrypted\_tx \,||\, salt)$$

Where $H$ is Keccak-256, $encrypted\_tx$ is the transaction bytes, and $salt$ is a random 32-byte value. The commitment reveals nothing about the transaction content.

**Phase 2: Reveal**
In a subsequent block (within the commit window), the user reveals the actual transaction and salt. The pool verifies:
$$H(revealed\_tx \,||\, revealed\_salt) = commitment$$

If valid, the transaction is added to the execution queue.

#### 7.8.3 Properties

- **Pre-image hiding**: Commitment hash reveals no information about the transaction
- **Binding**: After committing, the user cannot change the transaction (bound by hash)
- **Expiration**: Commitments expire after $commitWindow$ blocks (default: 2), preventing indefinite queue buildup
- **Anti-replay**: Each commitment can only be revealed once

#### 7.8.4 Commit Window

The commit window balances security and latency:
$$validUntil = commitBlock + commitWindow$$

| Window | Security | Latency |
|--------|----------|---------|
| 1 block | Low (can observe commit, prepare attack) | Minimal |
| **2 blocks** (default) | **Good (commit hidden for 2 blocks)** | **~2 seconds** |
| 5 blocks | High (longer hiding period) | ~5 seconds |

#### 7.8.5 Combined MEV Protection

The MEV protection design combines two mechanisms, both implemented in the codebase and not active on the testnet:

| Attack Vector | Protection Mechanism |
|---------------|---------------------|
| DEX front-running | Commit-Reveal Pool |
| Order book front-running | Frequent Batch Auctions |
| Sandwich attacks | Commit-Reveal Pool |
| Latency arbitrage | Frequent Batch Auctions |
| Time-bandit attacks | BFT finality (finalized blocks never roll back) |

---

## 8. Fee Market and Token Economics

### 8.1 EIP-1559 Fee Market

Mersennet implements an EIP-1559-style fee market with adaptive base fee:

#### 8.1.1 Base Fee Calculation

Target gas usage:
$$G_{target} = \frac{G_{limit}}{\gamma}$$

Where:
- $G_{limit}$ = block gas limit (default: 30,000,000)
- $\gamma$ = elasticity multiplier (default: 2)

Base fee update formula:
$$baseFee_{t+1} = baseFee_t \cdot \left(1 + \frac{G_{used} - G_{target}}{G_{target} \cdot D}\right)$$

Where:
- $G_{used}$ = actual gas used in block
- $D$ = max change denominator (default: 8)

This ensures:
- Base fee increases when $G_{used} > G_{target}$
- Base fee decreases when $G_{used} < G_{target}$
- Maximum change per block is $\frac{1}{D}$ (12.5% default)

**Numerical example**: $G_{limit}=30\text{M}$, $\gamma=2$, $D=8$, $baseFee_t=20$ gwei.
- $G_{target}=15\text{M}$. If $G_{used}=20\text{M}$:
$$\Delta = \frac{20\text{M} - 15\text{M}}{15\text{M} \cdot 8} = \frac{5}{120} = 0.0417$$
$$baseFee_{t+1} = 20 \cdot (1 + 0.0417) = 20.83 \text{ gwei}$$
- If $G_{used}=10\text{M}$: $\Delta = -5/120 = -0.0417$, $baseFee_{t+1} = 19.17$ gwei.

#### 8.1.2 Fee Bounds

Base fee is bounded below by a floor:
$$baseFee_{t+1} \geq baseFee_{min}$$

On the testnet $baseFee_{min}$ is 1 gwei (10⁹ wei) since block 1,969,200 (1 wei before). A transaction priced under the floor is refused at the mempool.

#### 8.1.3 Transaction Fees

Total fee paid by transaction:
$$fee = gasUsed \cdot gasPrice$$

Where $gasPrice \geq baseFee$ (transactions below base fee are rejected). For a type-2 (EIP-1559) transaction, $gasPrice$ is its `maxFeePerGas`; the part above the base fee is not paid to the proposer, so wallets should send no tip (`eth_maxPriorityFeePerGas` returns 0).

#### 8.1.4 Base Fee Split and Burning

Since block 1,969,200 the base fee a block collects ($baseFee \cdot G_{used}$) is split: 25% is burned, 50% goes to the protocol treasury and 25% to the block proposer (its operator wallet). Before that block it was burned in full.
$$burned_{block} = 0.25 \cdot baseFee \cdot G_{used}$$

The burned part reduces total supply and creates deflationary pressure when network usage is high.

### 8.2 Token Economics

#### 8.2.1 Supply Schedule

The supply cap is:
$$S_{max} = 2^{89} - 1 \text{ wei} = 618{,}970{,}019{,}642{,}690{,}137{,}449{,}562{,}111 \text{ wei} \approx 618.97\text{M MRSN}$$

The cap is a Mersenne prime and the **design limit** of the supply, not the target circulating supply. Block-reward emission converges to ≈ 154.72M MRSN (see below), well under the cap. Genesis amounts follow the token decision, published after review. ~99% of block rewards are emitted by ~year 15 at the public testnet's 2s block cadence (~year 7-8 at the code-default 1s block time).

#### 8.2.2 Block Rewards

Initial reward per block:
$$R_0 = 2^{61} - 1 \text{ wei} = 2{,}305{,}843{,}009{,}213{,}693{,}951 \text{ wei} \approx 2.3 \text{ MRSN}$$

Reward halving schedule:
$$R(h) = R_0 \cdot 2^{-\lfloor h / H \rfloor}$$

Where $H = 33{,}550{,}336$ blocks, the 5th perfect number $2^{12}(2^{13}-1)$, whose Mersenne factor $2^{13}-1 = 8191$ is the mainnet chain ID (~2.1 years per halving at the public testnet's 2s cadence; ~1.06 years at the code-default 1s). The geometric series converges to a total emission of $R_0 \times H \times 2 \approx 154.72\text{M MRSN}$.

In the reward rule, the reward is limited by the supply left under the cap (the design limit):
$$R_{effective}(h) = \min(R(h), S_{max} - S_{minted}(h))$$

#### 8.2.3 Supply Dynamics

Minted supply at height $h$:
$$S_{minted}(h) = \sum_{i=0}^{h} R_{effective}(i)$$

Burned supply at height $h$ (the burned share $\beta_i$ of each block's base fee: 25% since block 1,969,200, all of it before):
$$S_{burned}(h) = \sum_{i=0}^{h} \beta_i \cdot baseFee_i \cdot G_{used,i}$$

Net supply:
$$S_{net}(h) = S_{minted}(h) - S_{burned}(h)$$

#### 8.2.4 Deflationary Mechanism

The system becomes deflationary when:
$$S_{burned} > S_{minted}$$

This occurs when:
- Network usage is high (high base fees)
- Block rewards have halved significantly
- Gas prices exceed reward distribution

#### 8.2.5 Economic Security

Validator security is maintained through:
- **Staking Rewards**: Incentivize honest validation
- **Penalties**: benching and jailing for downtime (never slashed); penalties for double-signing planned before mainnet
- **Unbonding Period**: Prevent stake withdrawal attacks
- **Supply Cap**: Prevent infinite inflation

---

## 9. Governance System

### 9.1 Overview

The codebase includes an on-chain governance module for parameter updates without hard forks. *Status: not active on the testnet; staking and fee parameters are set in the node configuration and change at switch heights.*

### 9.2 Proposal Types

#### 9.2.1 Fee Market Parameters

Proposal to update fee market:
$$Proposal_{feeMarket} = (gasLimit, elasticity, maxChangeDenom)$$

#### 9.2.2 Token Economics

Proposal to update token economics:
$$Proposal_{tokenEcon} = (maxSupply, initialReward, halvingInterval)$$

### 9.3 Governance Process

#### 9.3.1 Proposal Submission

1. Validator submits proposal with:
   - Title
   - Proposal kind (FeeMarket or TokenEconomics)
   - Parameters

2. Proposal is queued with:
   - Start height: $currentHeight + voteDelay$
   - End height: $startHeight + votingWindow$

Default parameters:
- Vote delay: 0 blocks
- Voting window: 1 block

#### 9.3.2 Voting

Validators vote with their stake weight:

$$Vote = (proposalId, voter, stake, support)$$

Where $support \in \{true, false\}$.

Vote tallies:
- $yesStake = \sum_{v \in V_{\mathrm{yes}}} s_v$
- $noStake = \sum_{v \in V_{\mathrm{no}}} s_v$

#### 9.3.3 Quorum and Threshold

Quorum requirement:
$$quorum = S_{total} \cdot \frac{quorumBps}{10,000}$$

Default quorum: 6,000 bps (60%).

Quorum reached when:
$$yesStake + noStake \geq quorum$$

Pass threshold:
$$passThreshold = (yesStake + noStake) \cdot \frac{passBps}{10,000}$$

Default pass: 5,000 bps (50% of votes).

Proposal passes when:
- Quorum reached
- $yesStake \geq passThreshold$

#### 9.3.4 Execution

Proposals execute after:
- Voting window closed
- Block finalized
- Proposal passed

Execution applies the proposal parameters to the engine.

### 9.4 Governance Security

- **Stake-Weighted**: Large validators have more influence
- **Quorum Requirement**: Prevents minority decisions
- **Finality Requirement**: Only executed on finalized blocks
- **One-Time Execution**: Proposals execute at most once

---

## 10. Network Layer and P2P Protocol

### 10.1 Network Architecture

Mersennet uses a hybrid networking approach:

- **UDP Gossip**: Fast message broadcasting
- **TCP Sync**: Reliable state synchronization
- **WebSocket**: Real-time RPC subscriptions (shipped in v7.0; six event types)

### 10.2 UDP Gossip Protocol

UDP gossip enables efficient message propagation. Following the convention of specifying wire formats (as in the Solana whitepaper [3]):

#### 10.2.1 Packet Format

$$Packet = (topic, data, ttl, id)$$

**JSON-serialized wire format** (current implementation):
```
{
  "topic": string,    // e.g., "block", "tx", "vote", "peer"
  "data": base64,     // Message payload
  "id": string,       // Unique packet ID (hex hash of topic+data+nonce)
  "ttl": u8           // Time-to-live (hop count)
}
```

Approximate size: 64 KB max (configurable receive buffer).

**Bridge message wire format** (included in block):
```
BridgeMessage {
  nonce: u64,         // Sequential identifier
  from: enum { MersennetOrders, MersennetEvm },
  to: enum { MersennetOrders, MersennetEvm },
  payload: bytes      // Arbitrary; application-defined
}
```

**Block hash input** (for reproducibility):
```
BlockHashInput = concat(
  number (8 bytes BE),
  chain_id (8 bytes BE),
  gas_limit (8 bytes BE),
  gas_used (8 bytes BE),
  base_fee (32 bytes BE),
  coinbase (20 bytes),
  tx_count (8 bytes BE),
  parent_hash (32 bytes),
  timestamp (8 bytes BE),
  tx_root (32 bytes),
  state_root (32 bytes),
  receipts_root (32 bytes)
)
block_hash = keccak256(BlockHashInput)
```

#### 10.2.2 Gossip Algorithm

1. **Broadcast**: Node sends packet to known peers
2. **Receive**: Node receives packet, checks TTL and seen set
3. **Forward**: If TTL > 0 and not seen, forward to other peers
4. **Deduplication**: Track seen packets to prevent loops

#### 10.2.3 Peer Management

- **Peer Discovery**: Maintain peer list from bootstrap nodes
- **Peer TTL**: Remove stale peers after timeout
- **Fanout**: Number of peers to forward to (default: 3)
- **Max Peers**: Maximum peer connections (default: 50)

### 10.3 TCP State Sync

TCP provides reliable state synchronization:

#### 10.3.1 Snapshot Transfer

Snapshot header:
$$Header = (magic, version, chunkSize, totalLen, hash)$$

Where:
- $magic = "PSNP"$ (Mersennet Snapshot Protocol)
- $version = 1$
- $chunkSize$: Bytes per chunk (default: 256 KB)
- $totalLen$: Total snapshot size
- $hash$: Keccak-256 hash of snapshot

#### 10.3.2 Chunked Transfer

1. Sender sends header
2. Sender streams chunks sequentially
3. Receiver reassembles chunks
4. Receiver verifies hash

#### 10.3.3 Verification

Receiver validates:
- Header magic and version
- Chunk count matches header
- Reassembled data hash matches header hash

### 10.4 Node Identity

Each node maintains a persistent identity:

$$Identity = (privateKey, publicKey, address)$$

Where:
- $privateKey \in \mathbb{B}_{32}$: ECDSA private key (secp256k1)
- $publicKey \in \mathbb{B}_{65}$: ECDSA uncompressed public key (secp256k1)
- $address = \text{last}_{20}(\text{Keccak256}(publicKey))$

Identity is persisted to disk and reused across restarts.

### 10.5 Peer Store

Peer store maintains known peers:

$$PeerStore = \{address \rightarrow (lastSeen, metadata)\}$$

Peers are:
- Loaded from disk on startup
- Updated on successful connections
- Pruned when stale
- Saved to disk periodically

---

## 11. State Synchronization

### 11.1 Snapshot Format

Snapshots enable fast node synchronization by providing a complete state checkpoint:

$$Snapshot = (height, stateRoot, accounts, storage, mersennetOrders, bridgeQueues)$$

Serialization uses **bincode** for efficient binary encoding.

### 11.2 Snapshot Generation

Snapshot creation process:

1. **State Freeze**: Pause state mutations
2. **Serialize EVM State**: Accounts and storage
3. **Serialize MersennetOrders**: Markets, orders, positions, order books
4. **Serialize Bridge**: Queue snapshots
5. **Compute Hash**: Keccak-256 of serialized data
6. **Package**: Create snapshot record with height and hash

### 11.3 Snapshot Verification

Receiving nodes verify snapshots:

1. **Receive Data**: Download snapshot bytes
2. **Reassemble**: If chunked, reassemble chunks
3. **Deserialize**: Parse snapshot structure
4. **Import State**: Load into database
5. **Verify Hash**: Recompute state root, compare with snapshot hash
6. **Validate**: Ensure state root matches

### 11.4 Incremental Sync

For nodes already partially synced:

1. **Request Blocks**: Fetch missing blocks from peers
2. **Validate Chain**: Verify block hashes and state roots
3. **Replay Execution**: Execute transactions to rebuild state
4. **Catch Up**: Continue until caught up to latest height

### 11.5 Sync Modes

- **Full Sync**: Download and verify all blocks from genesis
- **Fast Sync**: Download snapshot, verify, then sync recent blocks
- **Light Sync**: Download block headers only (future)

---

## 12. Domain Events and Indexing

### 12.1 Event Model

Domain events provide a structured log of state changes:

$$Event = (domain, kind, data, blockNumber, eventIndex)$$

Where:
- $domain \in \{mersennet_orders, bridge\}$: Event domain
- $kind \in \Sigma^*$: Event type
- $data \in \mathbb{B}^*$: Event-specific data
- $blockNumber$: Block containing event
- $eventIndex$: Index within block

### 12.2 MersennetOrders Events

#### 12.2.1 Market Events

**MarketAdded**:
$$MarketAdded = (marketId, symbol, tickSize, lotSize)$$

#### 12.2.2 Order Events

**OrderSubmitted**:
$$OrderSubmitted = (orderId?, owner, marketId, side, price, size, tif, filled, remaining)$$

**OrderCancelled**:
$$OrderCancelled = (orderId, owner, marketId)$$

#### 12.2.3 Trade Events

**Trade**:
$$Trade = (taker, maker, marketId, side, price, size)$$

#### 12.2.4 Risk Events

**MarginParamsUpdated**:
$$MarginParamsUpdated = (initialBps, maintenanceBps)$$

**CollateralDeposited**:
$$CollateralDeposited = (owner, amount)$$

**Liquidation**:
$$Liquidation = (owner, liquidated)$$

### 12.3 Bridge Events

**BridgeEnqueued**:
$$BridgeEnqueued = (queue, nonce, from, to, payload)$$

**BridgeDequeued**:
$$BridgeDequeued = (queue, nonce, from, to, payload)$$

### 12.4 Event Indexing

Events are indexed per block:

$$BlockEvents = [e_1, e_2, \ldots, e_n]$$

Events are included in block structure and queryable via RPC.

### 12.5 Event Queries

RPC method `mersennet_getDomainEvents` supports filtering:

- **Block Range**: $fromBlock$ to $toBlock$
- **Domain Filter**: Filter by domain (mersennet_orders, bridge)
- **Kind Filter**: Filter by event kind

Query result:
$$Result = \{events: [EventRecord], total: count\}$$

---

## 13. Security Analysis

### 13.1 Consensus Security

#### 13.1.1 Byzantine Fault Tolerance

Mersennet's consensus provides BFT guarantees:

- **Safety**: No two valid blocks can be finalized at the same height (assuming < 1/3 Byzantine stake)
- **Liveness**: Blocks will eventually finalize (assuming network eventually synchronizes)

These properties hold under the assumption that less than 1/3 of total stake is controlled by Byzantine validators.

#### 13.1.2 Penalties

- **Downtime**: never slashed; missed slots lead to benching and escalating jails (1, 2, 4, 8, 16, then 24 epochs)
- **Double-signing**: penalties are planned before mainnet

Penalties are meant to make an attack cost more than it can earn.

#### 13.1.3 Unbonding Security

Unbonding periods prevent short-range attacks:

- Validators cannot immediately withdraw stake
- Unbonding stake cannot vote and stays locked for the unbonding period (7,200 blocks on the testnet)
- Attackers cannot quickly exit after misbehavior

### 13.2 Execution Security

#### 13.2.1 Determinism

All execution is deterministic:
- Same inputs produce same outputs
- No randomness or external dependencies
- Enables full node verification

#### 13.2.2 State Consistency

State transitions are atomic:
- All domain changes commit together
- State root commits all components
- Rollback on failure reverts all changes

#### 13.2.3 Replay Protection

- Transaction nonces prevent replay
- Bridge message nonces prevent duplicate processing
- Chain ID prevents cross-chain replay

### 13.3 Economic Security

#### 13.3.1 Staking Requirements

Validators must stake to participate:
- Minimum self-stake (1,000 MRSN on the testnet) raises the cost of Sybil attacks
- Large stake requirement increases attack cost

#### 13.3.2 Reward Distribution

Rewards incentivize honest behavior:
- Proportional distribution encourages participation
- Jailing takes absent validators out of the active set and its rewards

#### 13.3.3 Fee Market Security

Fee market prevents spam:
- Base fee increases with demand
- Low-fee transactions are rejected
- Economic cost of spam attacks

### 13.4 Network Security

#### 13.4.1 Peer Authentication

- Node identity prevents impersonation
- Peer store tracks known peers
- Unknown peers are untrusted

#### 13.4.2 Message Validation

All messages are validated:
- Block structure validation
- Transaction signature verification (ECDSA secp256k1 recovery, shipped in v6.0)
- State root verification

#### 13.4.3 DoS Resistance

- Gas limits prevent infinite loops
- Mempool limits prevent memory exhaustion
- Queue limits prevent bridge spam

### 13.5 Attack Analysis (Detailed)

Following the Bitcoin whitepaper's treatment of attacker success probability [1], we analyze key attack vectors.

#### 13.5.1 Double-Spend (Reorganization)

**Scenario**: Attacker controls stake fraction $q < 1/3$. They wish to revert a finalized block (e.g., to double-spend).

**Analysis**: Under BFT finality, a block is finalized only when more than 2/3 of the active stake has signed finality votes for it. Let $p = 1 - q$ be the honest stake fraction. The finality threshold is $T = \lfloor 2S_{total}/3 \rfloor + 1$. For a conflicting block to be finalized, the attacker would need $T$ stake to vote for it. But the attacker controls only $q \cdot S_{total} < S_{total}/3 < T$. Thus:
$$P(\text{revert} \mid q < 1/3) = 0$$

Finality is *irreversible* under honest majority. No conflicting block can gain the threshold without at least 1/3 of stake signing two conflicting blocks; penalties for double-signing are planned before mainnet.

**Bitcoin comparison** [1]: In Nakamoto consensus, attacker success probability follows a Gambler's Ruin. For $q < 0.5$ and $z$ confirmations:
$$P_{\text{catch-up}} \approx \left(\frac{q}{p}\right)^z$$
e.g., $q=0.3$, $z=6$ → $P \approx 0.0012$. Mersennet's BFT yields $P=0$ after 1 finality round (no probabilistic waiting).

#### 13.5.2 Nothing-at-Stake (PoS)

**Scenario**: Validators vote on multiple forks to maximize rewards (no cost to voting on both).

**Mitigation**: Penalties for double-signing (signing conflicting blocks at the same height) are planned before mainnet, following the Slasher/Casper approach [7]. Until then, BFT finality means a conflicting block still needs votes from more than 2/3 of the active stake to finalize.

#### 13.5.3 Long-Range Attack

**Scenario**: Attacker acquires old validator keys (e.g., sold or compromised) and builds an alternative history from an old block.

**Mitigation**: (1) **Checkpointing**: Clients can trust recent finalized blocks and ignore history before them. (2) **Unbonding**: Old stake that has unbonded cannot vote; rebuilding history requires re-staking. (3) **Subjective reorg limits**: Light clients can adopt a policy of not accepting reorgs beyond N blocks. Full mitigation may require weak subjectivity (as in Ethereum 2.0) or social consensus on checkpoints.

#### 13.5.4 Denial-of-Service

**Scenario**: Attacker floods the network with invalid transactions or spam.

**Mitigation**: (1) **Fee market**: Base fee rises under load; spam becomes expensive. (2) **Mempool limits**: Max 10,000 txs total, 1,000 per sender; eviction by fee. (3) **Gas limits**: Each tx consumes gas; block limit caps total work per block.

#### 13.5.5 Bridge Queue Abuse

**Scenario**: Attacker enqueues many bridge messages to exhaust queue capacity.

**Mitigation**: (1) **Queue limits**: Configurable max length; FIFO eviction. (2) **Rate limiting** (future): Per-sender or per-contract caps. (3) **Economic cost**: Enqueue may require fees (future).

### 13.6 MEV Attack Surface Analysis *(v6.0)*

The v6.0 design adds layered MEV protection (implemented in the codebase, not active on the testnet). We analyze residual attack surfaces of that design:

#### 13.6.1 FBA Batch Boundary Attacks

**Scenario**: Attacker tries to manipulate which batch an order falls into (submitting just before/after batch boundary).

**Mitigation**: Batch boundaries are determined by block proposers, not individual submitters. Validators use network timestamp consensus for batch assignment. Manipulating batch assignment requires controlling the block proposer.

**Residual risk**: Block proposers can influence batch boundaries. Mitigated by leader rotation.

#### 13.6.2 Commit-Reveal Timing Attacks

**Scenario**: Attacker observes a commitment and submits their own non-committed transaction to front-run the reveal.

**Mitigation**: In the design, committed transactions are prioritized during block execution, and non-committed transactions execute after committed ones within the same block.

**Residual risk**: If an attacker can guess transaction content from commitment context (e.g., known address interacting with specific contract), they can front-run without seeing the tx content. Full mitigation requires encrypted mempools (future).

### 13.7 Known Limitations

1. ~~**No Signature Verification**~~: ✅ **Resolved in v5.x**: ECDSA secp256k1 transaction signing and verification implemented
2. ~~**Centralized Initialization**~~: ✅ **Resolved (14 Sep 2026)**: the validator set is permissionless through the staking precompile since block 1,348,200; genesis validators only seeded the first epochs
3. ~~**Limited P2P**~~: ✅ **Resolved in v5.x**: UDP gossip, TCP sync, peer discovery implemented
4. **No Encryption**: P2P messages are signed but not encrypted; a Noise (`Noise_XX_25519_ChaChaPoly_BLAKE2s`) transport exists as a module but is not wired into UDP gossip yet (`p2p.noise_enabled` is reserved)
5. ~~**Storage Engine**~~: ✅ **Resolved in v7.0**: redb (ACID/MVCC) is available via the pluggable `StateBackend` trait alongside sled; the public testnet runs sled
6. **Parallel Execution Heuristic** (parallel execution is not active on the testnet): Static dependency analysis may over-serialize transactions when addresses are not known upfront (e.g., delegate calls). Runtime MVCC validation catches this but triggers sequential fallback.

---

## 14. Performance Characteristics

### 14.1 Throughput

Following the analytical approach of the Solana whitepaper [3], we bound throughput by network, computation, and storage limits.

#### 14.1.1 Block Gas Limit

Default block gas limit: **30,000,000 gas**, one block every ~2 seconds on the testnet.

Assuming average transaction:
- Simple transfer: 21,000 gas
- Order transaction (a signed `placeOrder` call): ~70,000 gas

**Network capacity today:** at most a 30,000,000-gas block every 2 seconds, about 700 transfers or 200 orders a second (about 1,400 transfers or 400 orders per block).

**Engine execution speed (measured):** the node's own benchmark (`cargo run --release -p mersennet --bin tps-bench`, source `crates/core/benches/tps_bench.rs`), run on 27 Dec 2026 on one Intel i9-13900K, measures how fast the engine executes transactions, not network throughput:

| Workload | Engine execution speed |
|----------|------------------------|
| Simple transfers | about 70,000 a second |
| Contract deployments | about 39,000 a second |
| Order-matching operations | about 2.5 million a second |

The network is bounded by the block gas limit and the block time above, far below what the engine can execute.

#### 14.1.2 Block Time and Finality

**Live public testnet (leader-gated BFT with one finality vote per validator, the consensus the network runs today):**
- **Block time**: 2 seconds (`block_time_ms = 2000` in the network configuration)
- **Finality**: single-block; a block is final once signed finality votes from validators holding >2/3 of the stake are seen, so end-to-end finality is **~2 seconds**, set by the block interval rather than by vote latency

**HotStuff-2 pipeline** (implemented in the codebase, not active on the testnet): two phases (prepare, commit) with a 2-chain commit rule.

| Protocol | Finality | Notes |
|----------|----------|-------|
| **Mersennet testnet (live)** | **~2s** | Bounded by the 2s block interval |
| CometBFT | ~500ms-1s | Reference |
| Solana | ~400ms (slot) | Optimistic confirmation |
| Avalanche | ~1.35s | |
| Ethereum | ~12 min | Full economic finality |

#### 14.1.3 Order Matching Throughput

MersennetOrders matching is highly efficient:
- **Order book lookup**: O(log n) per price level (BTreeMap)
- **Queue operations**: O(1) FIFO enqueue/dequeue
- **Matching per order**: O(levels × orders_per_level) in worst case; typically O(1) to O(10) for liquid markets

**Measured engine speed:** the node's `tps-bench` (27 Dec 2026, one Intel i9-13900K) measures about 2.5 million order-matching operations a second in the engine. On the network an order transaction uses about 70,000 gas, so the testnet can carry about 200 orders a second today.

#### 14.1.4 Network Limits

On a 1 Gbps connection, block propagation is bounded by:
- Block size: ~100-500 KB typical (transactions + events + bridge messages)
- Propagation to ~8 peers: ~4 MB per block
- At one block every ~2 seconds: **~2 MB/s** sustained, well within 1 Gbps

### 14.2 Latency

#### 14.2.1 Finality Latency

Per-block consensus messaging on the live testnet: the leader gossips the block, and every validator re-executes it and gossips one signed finality vote.

End-to-end finality is governed by the configured 2-second block interval, so a transaction is final **~2 seconds** after the block containing it is proposed.

#### 14.2.2 Transaction Latency

Transaction inclusion on the live testnet:
- Mempool acceptance: <10ms
- Block inclusion: next block (~2s cadence)
- Finality: with the block (single-block finality)

Total: **~2-4 seconds** from submission to finality, depending on where in the block interval the transaction lands.

### 14.3 Storage

#### 14.3.1 State Size

State size depends on:
- Number of accounts
- Contract storage usage
- Order book depth
- Position count

Estimated: ~1 MB per 10,000 accounts (highly variable).

#### 14.3.2 Block Size

Block size depends on:
- Transaction count
- Event count
- Bridge message count

Estimated: ~100 KB per block (highly variable).

#### 14.3.3 Snapshot Size

Snapshot size equals state size plus metadata:
- Accounts: ~100 bytes each
- Storage: ~32 bytes per slot
- MersennetOrders: Variable

Estimated: ~10-100 MB for typical network (highly variable).

### 14.4 Network Bandwidth

#### 14.4.1 Block Propagation

Block size: ~100 KB
Propagation: Gossip to ~8 peers
Bandwidth: ~800 KB per block

At one block every ~2 seconds: ~400 KB/s

#### 14.4.2 State Sync

Snapshot size: ~10-100 MB
Transfer time: Depends on connection
Bandwidth: Burst during sync

### 14.5 Scalability Considerations

#### 14.5.1 Horizontal Scaling

- Multiple validators process in parallel
- State verification is parallelizable
- Event indexing can be distributed

#### 14.5.2 Vertical Scaling

- Faster CPUs improve execution
- More RAM enables larger mempools
- SSD storage improves state access

#### 14.5.3 Future Optimizations

- State sharding (future)
- Light clients (future)
- Stateless execution (future)

### 14.6 Benchmarks (Reference)

The node ships its own benchmark: `cargo run --release -p mersennet --bin tps-bench` (source `crates/core/benches/tps_bench.rs`). It measures how fast the engine executes transactions on one machine, not network throughput. Run on 27 Dec 2026 on one Intel i9-13900K:

| Benchmark | Result |
|-----------|--------|
| Simple transfers | about 70,000 a second |
| Contract deployments | about 39,000 a second |
| Order-matching operations | about 2.5 million a second |

**Network capacity today:** at most a 30,000,000-gas block every 2 seconds, about 700 transfers or 200 orders a second (an order transaction is about 70,000 gas).

**Gas cost reference** (EVM, Prague): Transfer = 21,000; SSTORE (cold) = 22,100; SLOAD = 2,100; CALL = 2,600 (cold address) or 100 (warm), calldata 16 gas per non-zero byte and 4 per zero byte; CREATE2 = 32,000; **CLOB placeOrder = 50,000** (precompile; about 70,000 gas for the whole order transaction).

**Comprehensive competitive comparison (v6.0):**

| Chain | Consensus | Finality | EVM TPS | CLOB | EVM ↔ CLOB | MEV Protection | Parallel |
|-------|-----------|----------|---------|------|-----------|----------------|----------|
| **Ethereum** | Gasper PoS | ~12 min | ~15 | N/A | N/A | PBS (partial) | No |
| **Solana** | PoH + Tower BFT | 400ms | ~65K | N/A | N/A | No | Sealevel |
| **Monad** | MonadBFT | ~1s | ~10K+ | N/A | N/A | No | Optimistic |
| **Sei v2** | Tendermint | 400ms | ~5K | N/A | N/A | No | Optimistic |
| **Aptos** | Jolteon | ~900ms | ~160K (Move) | N/A | N/A | No | Block-STM |
| **Hyperliquid** | HyperBFT | ~200ms | HyperEVM (alpha, dual-block) | 200K ops/s | **Async** (CoreWriter, seconds delay) | No (intentionally delayed) | Custom |
| **dYdX v4** | CometBFT | ~1.5s | Limited | Native | Bridge | No | No |
| **BASE** | Op Stack | ~2s (L2) | ~2K | N/A | N/A | No | No |
| **XDC** | XDPoS | ~2s | ~2K | N/A | N/A | No | No |
| **TRON** | DPoS | ~3s | ~2K | N/A | N/A | No | No |
| **Mersennet** | **Leader-gated BFT (HotStuff-2 designed)** | **~2s** | ~700 transfers/s (network) | ~200 orders/s (network) | **Precompile (atomic)** | FBA + commit-reveal designed, not active | Block-STM designed, not active |

**Mersennet's position**: a native order book precompile in the EVM gives atomic EVM ↔ CLOB composability in one transaction; parallel execution and MEV protection (FBA + commit-reveal) are designed on top (implemented in the codebase, not active on the testnet).

### 14.7 Deep Comparison: Mersennet vs. Hyperliquid HyperEVM *(v6.0)*

Hyperliquid is Mersennet's closest competitor, having launched HyperEVM (Cancun-spec EVM) in Q1 2025. However, their architecture has fundamental composability limitations that Mersennet solves.

#### 14.7.1 Hyperliquid's Dual-Execution Architecture

Hyperliquid runs two separate execution environments under one consensus:
- **HyperCore**: Native CLOB engine processing 200K orders/second
- **HyperEVM**: Cancun-spec EVM with dual blocks (big ~1min/30M gas, small ~1sec/2M gas)

These execute **sequentially in separate environments**. Smart contracts on HyperEVM interact with HyperCore via:
- **Read precompiles** (`0x111...111`): Read HyperCore state from the **previous block** (one block stale)
- **CoreWriter** (`0x333...333`): Queue actions for the **next HyperCore block** (intentionally delayed by several seconds)

#### 14.7.2 The Composability Gap

| Capability | Hyperliquid HyperEVM | Mersennet Precompile |
|-----------|---------------------|----------------------|
| Place order from Solidity | CoreWriter → queued → next block (seconds) | `placeOrder()` → **instant in same tx** |
| Read current order book | Previous block state (stale) | **Current state** (same tx) |
| Get fill result in same tx | **Impossible** | `returns (orderId, filled, remaining)` |
| Vault rebalance + order + callback | **3+ blocks minimum** | **1 transaction** |
| Smart contract market maker | Limited (delayed orders) | **Full real-time** |
| Liquidation check + hedge | Different blocks | **Same function call** |
| Gas cost for order | ~47K (CoreWriter) | 50K (precompile call; ~70K for the whole transaction) |
| EVM status | Alpha (evolving) | Working, tested |

#### 14.7.3 Why This Matters

The most valuable DeFi applications require atomic composability:

**Automated Market Making**: A smart contract MM must read the current order book, compute optimal bid/ask, submit orders, and react to fills, all atomically. On Hyperliquid, each step happens in a different block with seconds of delay. On Mersennet, it's one function call.

**Structured Products**: A vault that borrows collateral, places hedging orders, and adjusts positions based on fills requires atomic execution. On Hyperliquid, the fills arrive blocks later; the vault cannot react in time. On Mersennet, the vault sees fills instantly.

**Liquidation + Hedging**: Checking if an account is liquidatable and placing a hedging order in response must be atomic to be safe. On Hyperliquid, the market can move between the check and the hedge. On Mersennet, both happen in one transaction.

#### 14.7.4 Structural vs. Fixable

Hyperliquid's composability gap is **structural**, not a bug to be patched. Their dual-execution architecture was designed for maximum CLOB performance (200K ops/s) at the cost of EVM integration latency. To achieve atomic composability, they would need to:
1. Merge HyperCore and HyperEVM into one execution environment
2. Allow EVM calls to synchronously invoke CLOB operations
3. Remove the intentional CoreWriter delay

This is a fundamental architecture change that risks destabilizing their $10B+ production system. Mersennet was designed from day one with this integration in mind.

---

## 15. Implementation Details

### 15.1 Technology Stack

#### 15.1.1 Core Language

- **Rust**: Systems programming language
- **Edition**: 2024
- **Target**: Native performance

#### 15.1.2 Key Dependencies

- **revm**: EVM implementation
- **sled**: Embedded database (the default and production backend)
- **redb**: Optional ACID/MVCC storage backend (v7.0)
- **k256**: ECDSA cryptography
- **snow**: Noise protocol (v7.0; reserved module, P2P traffic is not encrypted today)
- **x25519-dalek**: X25519 key exchange (v7.0)
- **serde**: Serialization
- **tungstenite**: WebSocket real-time subscriptions (v7.0)
- **thiserror**: Error type derivation (v7.0)
- **ctrlc**: Graceful shutdown handling (v7.0)
- **tiny_http**: HTTP server
- **tracing**: Structured logging
- **metrics**: Metrics collection

### 15.2 Database Schema

#### 15.2.1 Storage Backends

Mersennet supports two storage backends via the `StateBackend` trait, selectable at runtime via configuration:

**Sled** (default; the production backend of the testnet):
- `accounts`: Address → AccountRecord
- `storage`: (Address, U256) → U256
- `mersennet_orders`: "state" → MersennetOrdersSnapshot
- `bridge_orders_to_evm`: "queue" → BridgeQueueRecord
- `bridge_evm_to_orders`: "queue" → BridgeQueueRecord

**redb** (optional, v7.0):
- `accounts`: \[u8\] → \[u8\] (bincode-encoded AccountRecord)
- `storage`: \[u8\] → \[u8\] (contract storage slots)
- `mersennet_orders`: \[u8\] → \[u8\] (MersennetOrdersSnapshot)
- `bridge_to_evm`: \[u8\] → \[u8\] (bridge queue records)
- `bridge_to_orders`: \[u8\] → \[u8\] (bridge queue records)
- `blocks`: u64 → \[u8\] (bincode-encoded Block)
- `meta`: \[u8\] → \[u8\] (chain metadata)

#### 15.2.2 Serialization

- **bincode**: Binary serialization for state and block storage
- **JSON**: Configuration and RPC
- **Hex**: Address and hash encoding

### 15.3 Code Organization

The implementation is a six-crate Cargo workspace:

```
crates/
├── core/                       # `mersennet`: engine, consensus (CometBFT-style
│   │                           # + hotstuff2.rs), parallel EVM executor, mempool,
│   │                           # precompiles (CLOB 0x0100 + shielded), FBA,
│   │                           # commit-reveal, state backends (sled/redb/flat),
│   │                           # bridge, governance, identity, prometheus,
│   │                           # shielded_* subsystems, config, crypto
├── network/                    # `mersennet-network`: p2p.rs, net_transport.rs
│   │                           # (TCP sync + UDP gossip), noise.rs (reserved)
├── rpc/                        # `mersennet-rpc`: rpc.rs, rpc_router.rs,
│   │                           # rpc_shielded.rs, ws.rs (WebSocket subscriptions)
├── node/                       # `mersennet-node`: binaries: mersennet,
│   │                           # genesis, faucet, loadtest, stresstest,
│   │                           # migrate-genesis
├── zkp/                        # `mersennet-zkp`: Poseidon, Pedersen, threshold
│   │                           # ElGamal, Noir circuit harness
└── state-proof/                # `mersennet-state-proof`: SP1 state-transition
                                # proof envelopes and prover/verifier glue
```

The SDKs (TypeScript `@mersennet/sdk`, Python `mersennet-sdk`, Go `sdk-go`), the block explorer and the Solidity contracts live in separate repositories.

**Total implementation**: about 70,000 lines of Rust across about 120 source files in the workspace, with 475 tests in the current release.

### 15.4 Configuration System

Configuration is JSON-based with hot-reload support:

```json
{
  "engine": {
    "chain_id": 131071,
    "state_path": "state",
    "gas_limit_per_block": 30000000,
    "fee_elasticity_multiplier": 2,
    "fee_max_change_denominator": 8
  },
  "mempool": {
    "max_total": 10000,
    "max_per_sender": 1000,
    "bump_bps": 1000
  },
  "mersennet_orders": {
    "initial_margin_bps": 0,
    "maintenance_margin_bps": 0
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
  }
}
```

### 15.5 Metrics and Observability

Prometheus metrics exposed at `/metrics`:

- `mersennet_up`: Node liveness gauge
- `mersennet_blocks_produced_total`: Block production counter
- `mersennet_consensus_finalized`: Finalized block counter
- `mersennet_block_tx_count`: Transactions in the latest block
- `mersennet_mempool_size`: Mempool size gauge
- `mersennet_height`: Current block height
- `mersennet_block_execution_seconds`: Block execution time histogram
- `mersennet_rpc_requests`: RPC request counter
- `mersennet_rpc_errors`: RPC error counter
- `mersennet_rpc_duration_seconds`: RPC latency histogram
- `mersennet_consensus_rounds`: Consensus round counter
- `mersennet_slashing_events`: Slashing evidence counter

### 15.6 Testing Strategy

#### 15.6.1 Unit Tests

- Individual component testing
- Mock dependencies
- Edge case coverage

#### 15.6.2 Integration Tests

- Full block execution
- State persistence
- Consensus simulation
- Order matching correctness

#### 15.6.3 Fuzz Testing

- Mempool fuzzing
- Transaction generation
- State mutation testing

#### 15.6.4 Property-Based Testing

- Determinism properties
- State consistency
- Matching correctness

---

## 16. Future Roadmap

### 16.1 Completed *(v6.0)*

The following items from v5.0's roadmap have been implemented:

- 🔬 **Parallel EVM Execution**: Block-STM optimistic concurrency control (implemented in the codebase, not active on the testnet)
- 🔬 **HotStuff-2 Consensus**: two-phase BFT pipeline implemented in the codebase, not active on the testnet; the live network runs the leader-gated single-vote protocol
- ✅ **CLOB Precompile**: EVM-callable order book at `0x0100`
- 🔬 **Frequent Batch Auctions**: MEV-resistant uniform-price auctions (implemented in the codebase, not active on the testnet)
- 🔬 **Commit-Reveal MEV Protection**: Two-phase EVM transaction submission (implemented in the codebase, not active on the testnet)
- ✅ **Transaction Signature Verification**: ECDSA secp256k1 signing and recovery
- ✅ **Multi-Pool Mempool**: Pending/queued/base_fee pools with validation pipeline
- ✅ **Insurance Fund**: Protocol-level liquidation backstop (auto-deleveraging is implemented in the codebase, not active on the testnet; an uncovered loss is recorded as bad debt)
- ✅ **CI/CD Pipeline**: GitHub Actions with check, test, clippy, fmt
- ✅ **Multi-Node Testnet**: Docker Compose with 3-validator deployment
- ✅ **Prometheus Metrics**: Full observability with structured logging

### 16.2 Completed *(v7.0)*

- ✅ **Storage backends (redb and sled)**: pure-Rust ACID-compliant MVCC storage (redb) via the pluggable `StateBackend` trait, runtime-selectable (`storage_backend: "redb"` or `"sled"`); the public testnet runs sled.
- ✅ **WebSocket Subscriptions**: Real-time event streaming for `NewHeads`, `NewPendingTransactions`, `Logs`, `MersennetOrdersTrades`, `MersennetOrdersBook`, and `BatchAuctionResults`. Configurable via `ws.enabled` / `ws.addr`.
- 🔬 **Block Pipeline**: Overlapping execution of block N+1 with consensus of block N (Monad-style pipelining). Configurable depth, automatic drain-and-commit. Implemented in the codebase, not active on the testnet.
- 🔬 **Noise Protocol Encryption**: `Noise_XX_25519_ChaChaPoly_BLAKE2s` handshake and transport implemented as a module (same pattern as libp2p and WireGuard); not yet wired into the UDP gossip layer, so P2P traffic is signed but unencrypted.
- 🔬 **ZK State Proofs**: Modular prover framework with `StateProver` trait, `MockProver` implementation, batch aggregation (`BatchProofAggregator`), and checkpoint chain verification (`CheckpointStore`). ZK checkpoints are implemented in the codebase, not active on the testnet; the per-block proof on the testnet is a development-prover proof of the shielded pool's transition (empty until the privacy hard fork).
- 🔬 **Account Abstraction (ERC-4337)**: Full `UserOperation` lifecycle: `EntryPoint` with nonce/gas/signature validation, `UserOpMempool` with sender indexing, `Bundler` for bundle creation, paymaster staking support. Implemented in the codebase, not active on the testnet.
- 🚧 **Cross-Chain Bridge Infrastructure** *(implemented in the node, not yet live)*: Multi-chain deposit/withdrawal (Ethereum, Arbitrum, Optimism, Base, custom chains), relayer verification, token configuration with min/max/daily limits, Merkle proof generation for withdrawal finalization. The bridge is not wired to public RPC and no bridge contracts are deployed on any external chain yet.
- ✅ **TypeScript SDK**: `MersennetProvider` (JSON-RPC), `MersennetSubscription` (WebSocket), `MersennetOrders` (CLOB interaction), `MersennetPrecompile` (ABI encoding for `0x0100`). 1,012 lines.
- ✅ **Block Explorer**: Standalone dark-themed web UI for blocks, transactions, order book, validators, and search. 1,272 lines.
- ✅ **Production Hardening**: Graceful shutdown (Ctrl+C handler), health check logging, startup banner.
- ✅ **Test Suite Expansion**: 475 tests in the current release, across the workspace (including integration tests covering redb lifecycle, parallel execution, WebSocket subscriptions, pipeline, ZK proofs, Noise encryption, FBA, and commit-reveal).

### 16.3 Short-Term (Months 1-3)

- **Flat State Architecture**: Separate state storage from state trie computation. Store current account state in a flat key-value table; compute Merkle proofs only when needed (for light clients or bridges).
- **Grafana Dashboards**: Pre-built dashboards for all Prometheus metrics.
- **Cargo Workspace Restructure** *(completed)*: The repository is now a six-crate workspace (`core`, `network`, `rpc`, `node`, `zkp`, `state-proof`) for independent compilation and testing.
- **SP1 ZK Integration** *(underway)*: Replace MockProver with the SP1 zkVM for production-grade state transition proofs. The `mersennet-state-proof` crate ships the SP1 prover/verifier glue behind the `prover`/`sp1` feature flags.

### 16.4 Medium-Term (Months 4-6)

- **Programmable Market Makers**: A framework for on-chain, low-latency market-making strategies executed via the CLOB precompile. Market makers deploy Solidity contracts that:
  - Receive price feeds (oracle or on-chain)
  - Compute bid/ask quotes
  - Submit/cancel orders via the `0x0100` precompile
  - Automatically manage inventory and risk

- **Encrypted Mempools**: Full threshold encryption using BEAST-MEV [14] or similar schemes. Transactions are encrypted until included in a block, preventing all forms of MEV including those that commit-reveal cannot fully address (e.g., cross-contract information leakage).

- **Formal Verification**: Mathematical proofs of matching engine correctness (price-time priority, determinism, conservation of value).

### 16.5 Long-Term (Months 7-12)

- **DAG-Based Mempool**: Narwhal-style [11] DAG mempool for parallel data dissemination, eliminating redundant transaction broadcasts and enabling horizontal bandwidth scaling.
- **Consensus Upgrade Path**: Evaluate Bullshark [11] and Shoal for DAG-based consensus with zero communication overhead, potentially achieving 40-80% latency reduction over HotStuff-2.
- **State Sharding**: Partition MersennetOrders markets across shards for horizontal throughput scaling. Each shard processes its own order book independently; cross-shard trades use atomic commit protocols.
- **SDK Expansion**: Python (`sdk-python/`) and Go (`sdk-go/`) client libraries now ship alongside the TypeScript SDK; a Rust client library remains future work.
- **Public Testnet** *(live)*: the public testnet (chain ID 131071, ~2 s blocks) runs with an open validator set (the four genesis validators plus community-run ones, the live set on the [explorer](https://explorer.mersennet.com/validators)), a public RPC, faucet, explorer, trading terminal, signed node releases and a points program for traders and node runners; the shielded pool and the bridge remain future work.
- **Mainnet Launch**: Production deployment with genesis validator ceremony.

### 16.6 Research Areas

- **Parallel MersennetOrders**: Extend Block-STM to order matching. Independent markets can be matched in parallel; cross-market risk calculations require coordination.
- **Verifiable Delay Functions (VDFs)**: Time-based randomness for fair leader election in adversarial environments.
- **Intent-Based Execution**: Users express trade intents ("buy 10 ETH at best available price across all liquidity sources") and solvers compete to fill them optimally.
- **Recursive ZK Proofs**: Prove the correctness of proving, enabling infinite scalability through proof aggregation.

---

## 17. Applications

Mersennet's unified architecture, combining EVM programmability with native order matching, enables a wide range of applications. We categorize them into financial, semi-financial, and non-financial use cases, following the framework established in the [Ethereum whitepaper](https://ethereum.org/whitepaper/).

### 17.1 Real-World Asset (RWA) Tokenization and Trading

**Problem**: Traditional assets (bonds, equities, real estate, commodities) are illiquid, opaque, and difficult to fractionalize. Settlement takes days; custody is expensive; ownership transfer requires intermediaries.

**Mersennet Solution**: Tokenize RWAs as EVM-compatible assets (ERC-20 or custom contracts) and trade them on MersennetOrders. The native order book provides:

- **Deterministic matching**: Price-time priority with provable correctness
- **Atomic settlement**: Trades and token transfers occur in the same block
- **Composability**: RWA tokens can collateralize DeFi positions, trigger smart contract logic, or bridge to other chains

**Example Workflow**:
1. Issuer deploys an RWA token contract (e.g., a bond token representing $1M face value)
2. Buyers and sellers submit limit orders as signed transactions to the order-book precompile (`0x…0100`), sent with `eth_sendRawTransaction`
3. Matching engine executes trades; EVM updates token balances
4. Bridge messages can trigger off-chain settlement (e.g., delivery vs. payment) via EVM callbacks

**Market Opportunity**: The global RWA tokenization market is projected to exceed $16 trillion by 2030 (source: industry estimates). Mersennet's dual-domain design is well-suited for regulated asset classes requiring both programmability (compliance, KYC hooks) and high-performance order execution.

### 17.2 Institutional Credit On-Chain

**Problem**: Institutional credit markets such as bonds, loans, credit default swaps (CDS), and asset-backed securities (ABS) are fragmented, over-the-counter, and lack transparent pricing. On-chain credit protocols (e.g., Centrifuge, Maple, Goldfinch) have emerged but typically lack native order books; trading occurs via AMMs or OTC.

**Mersennet Solution**: MersennetOrders can host **credit instrument order books**:

- **Bond trading**: Tokenized bonds with limit order books for price discovery
- **Loan syndication**: Primary issuance and secondary trading of loan tokens
- **Credit derivatives**: CDS-like instruments with deterministic matching and settlement
- **ABS tranches**: Senior/subordinate structures with order books for each tranche

The bridge enables EVM contracts (e.g., collateral managers, oracles) to interact with credit positions. Margin and liquidation logic in MersennetOrders provide risk management for leveraged credit positions.

**Use Case: Tokenized Bond Market**
1. Issuer mints bond tokens (ERC-20) with maturity, coupon, and face value
2. Market created with `createMarket` on the order-book precompile (permissionless, with a listing fee in MRSN)
3. Institutional buyers and sellers submit limit orders
4. Trades execute with price-time priority; EVM records ownership
5. Coupon payments and principal redemption are triggered by EVM logic (oracle or time-based)

**Market Opportunity**: On-chain credit markets are estimated at $2.5T+ and growing. Mersennet's deterministic matching and EVM composability position it for institutional adoption.

### 17.3 Decentralized Perpetual and Derivative Exchanges

**Problem**: Decentralized perpetual exchanges (e.g., dYdX, GMX, Hyperliquid) require either off-chain order books with on-chain settlement (hybrid) or AMM-based pricing. Hybrid models introduce centralization; AMMs suffer from impermanent loss and poor execution for large orders.

**Mersennet Solution**: **Fully on-chain order books** with MersennetOrders:

- **Perpetual futures**: Market per asset (e.g., BTC-PERP, ETH-PERP); users deposit collateral, open long/short positions via limit orders (GTC, IOC or FOK)
- **Options**: Markets for strike/expiry combinations; matching engine handles bid/ask
- **Swaps**: Fixed-for-floating or basis swaps with order books

Margin and liquidation are native to MersennetOrders; no need for separate vault contracts. EVM contracts can build on top: automated market makers providing liquidity, insurance funds, or vault strategies.

### 17.4 Token Systems and Sub-Currencies

As with Ethereum, token systems are straightforward on Mersennet. The key operation is: subtract X units from A and give X units to B, with A's approval. Mersennet adds:

- **Trading**: Tokens can be listed on MersennetOrders for limit order trading
- **Collateral**: Tokens can back MersennetOrders collateral for leveraged positions

Example: A stablecoin (e.g., USDC) is deployed as an ERC-20. A market is created for USDC/ETH. Users deposit USDC as collateral, trade ETH-perpetuals, and settle in USDC, all within Mersennet's unified state.

### 17.5 Financial Derivatives and Hedging

Mersennet supports derivatives beyond perps:

- **Hedging contracts**: User A is long ETH, User B is short; they enter a swap contract (EVM) that references MersennetOrders positions
- **Structured products**: Tranched products where each tranche trades on MersennetOrders
- **Insurance**: Parametric insurance with EVM oracles and MersennetOrders for secondary trading of policy tokens

### 17.6 Decentralized Autonomous Organizations (DAOs)

DAOs can use Mersennet for:

- **Treasury management**: DAO holds tokens; governance votes on orders to execute via MersennetOrders
- **Token distribution**: Vesting contracts (EVM) release tokens; recipients trade on MersennetOrders
- **Governance over markets**: DAO controls fee parameters, market creation, or margin requirements via on-chain governance

### 17.7 Identity and Compliance

- **KYC-gated markets**: EVM contracts check identity credentials before allowing MersennetOrders access
- **Whitelisted participants**: Only approved addresses can submit orders
- **Audit trails**: Domain events provide a complete, queryable log of all order and trade activity

### 17.8 Cross-Chain and Bridged Assets

Mersennet can serve as a **trading hub** for bridged assets:

- Assets bridged from Ethereum, Cosmos, etc., appear as EVM tokens
- MersennetOrders provides deep liquidity and price discovery
- Bridge messages can trigger cross-chain settlements (e.g., lock-mint, burn-unlock)

---

## 18. Miscellanea and Concerns

### 18.1 Fee Market Design and EIP-1559 Rationale

As in Ethereum, transaction fees serve two purposes: (1) compensate validators for processing and (2) prevent spam. Mersennet adopts EIP-1559's adaptive base fee:

- **Target gas**: $G_{target} = G_{limit} / \gamma$
- **Base fee adjustment**: Increases when $G_{used} > G_{target}$, decreases when $G_{used} < G_{target}$
- **Base fee split**: since block 1,969,200, 25% of base fee × gas used is burned, 50% goes to the protocol treasury and 25% to the block proposer; the burned part creates deflationary pressure

This design ensures the network self-regulates: high demand raises fees and discourages low-value transactions; low demand lowers fees and attracts usage. The elasticity multiplier and max-change denominator control how quickly the base fee responds.

**Critique of pure market-based fees**: In a voluntary fee model, miners may include transactions that impose high costs on the network (e.g., complex contract execution) but pay low fees, because the cost is borne by all nodes. EIP-1559's base fee aligns miner incentives with network welfare by tying the minimum acceptable fee to actual block utilization.

### 18.2 Computation and Determinism

Mersennet's EVM is Turing-complete. As with Ethereum, malicious or buggy contracts could theoretically cause infinite loops. The gas mechanism bounds execution: each operation consumes gas; when gas is exhausted, execution halts and reverts (but the sender still pays for gas consumed). This ensures:

- **Bounded computation**: No transaction can run indefinitely
- **Predictable cost**: Senders know maximum cost upfront (gas_limit × gas_price)

MersennetOrders, by contrast, is **not** Turing-complete. Its logic is fixed: order matching, margin checks, liquidations. This simplifies verification and eliminates gas as a concern for the matching engine. The separation of domains (Turing-complete EVM for flexibility, fixed logic for MersennetOrders) provides both power and predictability.

### 18.3 Scalability Considerations

Like Ethereum and Bitcoin, Mersennet requires every full node to process every transaction. Throughput is therefore bounded by:

- Block gas limit (30M default)
- Block time (about 2 seconds on the testnet)
- Order transactions (about 70,000 gas each, so at most about 200 orders a second on the network today)

**Horizontal scaling**: Multiple validators participate in consensus; each executes the same block and verifies the same state transition. Throughput does not scale with validator count: all validators do the same work.

**Future directions**:
- **Sharding**: Partition state and transactions across shards; more complex, requires cross-shard messaging
- **Rollups**: Execute transactions off-chain, post commitments to Mersennet; inherits security from L1
- **Light clients**: Nodes that verify blocks without full state; rely on state roots and Merkle proofs

### 18.4 Centralization Risks

**Validator concentration**: If a small number of entities control >1/3 of stake, they could theoretically halt finality. Mitigations: (1) broad validator set, (2) stake limits per validator (governance), (3) benching and jailing of absent validators (downtime is never slashed).

**Mining/validation centralization**: Unlike Bitcoin's ASIC-dominated mining, Mersennet's PoS does not favor specialized hardware. Validators need only standard servers with reliable connectivity.

**Governance centralization**: Parameter changes require governance votes. If governance is captured, parameters could be altered to benefit insiders. Mitigation: transparent governance, timelocks, and community participation.

### 18.5 Implementation Notes and Limitations

- ~~**No transaction signature verification**~~: ✅ **Resolved**: ECDSA secp256k1 signing and verification implemented with chain ID replay protection.
- **Validator onboarding**: permissionless since block 1,348,200 (staking precompile); the genesis set only seeded the first epochs.
- **Network encryption**: P2P messages are unencrypted; TLS or noise protocol is planned.
- **Bridge queue limits**: Queues have configurable max length; under high load, oldest messages may be evicted (FIFO). Applications must handle backpressure.
- **Parallel execution accuracy** *(v6.0, not active on the testnet)*: Static dependency analysis uses heuristic address extraction. Delegate calls or self-modifying contracts may produce inaccurate access sets. MVCC validation detects these cases and triggers sequential fallback.
- **CLOB precompile global state** *(v6.0)*: The precompile uses a global `Arc<Mutex<>>` for MersennetOrders state access. This is thread-safe but limits precompile calls to serial execution within a block. Future work: per-market locking for parallel precompile calls.
- **FBA clearing price precision** *(v6.0, not active on the testnet)*: Pro-rata fills use integer division which may leave small residuals. These are allocated to the last matched order.

### 18.6 Comparison with Existing Systems

| Feature | Bitcoin | Ethereum | Solana | Hyperliquid | dYdX v4 | **Mersennet v7** |
|--------|---------|----------|--------|------------|---------|-------------|
| Consensus | PoW | Gasper PoS | PoH+Tower | HyperBFT | CometBFT | **Leader-gated BFT PoS** (HotStuff-2 designed) |
| Execution | Script | Sequential EVM | Parallel BPF | HyperCore + HyperEVM (dual) | EVM-like | **EVM + native CLOB** (parallel EVM and pipeline designed, not active) |
| Order Matching | None | Contract | None | Native 200K/s | Native | **Native** (~200 orders/s on the network; engine benchmark ~2.5M ops/s) |
| EVM ↔ CLOB | N/A | N/A | N/A | **Async** (CoreWriter, next-block, delayed) | Bridge | **Precompile (atomic, same-tx)** |
| Fill result in same tx | N/A | N/A | N/A | **No** (fills in future block) | No | **Yes** |
| MEV Protection | None | PBS (partial) | None | None on EVM | None | FBA + commit-reveal designed, not active |
| Finality | ~60 min | ~12 min | ~400ms | ~200ms | ~1.5s | **~2s** |
| State Model | UTXO | Account | Account | Dual (Core+EVM) | Account | **Multi-domain (unified)** |
| Account Abstraction | No | ERC-4337 | No | No | No | ERC-4337 designed, not active |
| Cross-Chain Bridge | No | External | Wormhole | No | IBC | **Multi-chain infrastructure (implemented, not yet live)** |
| P2P Encryption | None | DevP2P | QUIC | Custom | Tendermint | Signed, unencrypted (**Noise XX** planned) |
| ZK Proofs | No | No | No | No | No | State proof framework (development prover on the testnet) |
| TPS | ~7 | ~15 | ~65K | ~200K ops | ~1K | ~700 transfers/s on the network (engine benchmark ~70K/s) |

Mersennet's distinguishing feature is **TRUE atomic composability**: the CLOB precompile at `0x0100` allows Solidity smart contracts to place orders, receive fill results, and react to them in a **single transaction**. Hyperliquid's HyperEVM, while a major step forward, fundamentally cannot achieve this: CoreWriter actions are queued for the next block and intentionally delayed by seconds. This structural difference means Mersennet can support DeFi use cases (smart contract MMs, vault strategies, atomic liquidation+hedge) in one transaction, which Hyperliquid's async design cannot.

---

## 19. Conclusion

Mersennet v7.0 describes a blockchain architecture that unifies EVM execution and native order matching within a single canonical state, with parallel execution, MEV-resistant trade execution, account abstraction, cross-chain bridges and ZK state proofs designed on top (implemented in the codebase; their status on the testnet is noted throughout this paper).

**Key achievements (v6.0 → v7.0):**

1. **Parallel EVM Execution**: Block-STM optimistic concurrency control, implemented in the codebase, not active on the testnet
2. **CLOB Precompile**: A native order book precompile in the EVM for atomic smart contract ↔ order book interaction, enabling composable DeFi strategies in one transaction (live on the testnet)
3. **HotStuff-2 Consensus Pipeline**: Two-phase BFT implemented in the codebase, not active on the testnet; the live network runs leader-gated BFT (one finality vote per validator) at a ~2s block interval
4. **Native CLOB Performance**: about 2.5 million order-matching operations a second in the engine benchmark (`tps-bench`, 27 Dec 2026, one Intel i9-13900K); the network can carry about 200 orders a second today
5. **MEV Protection**: Layered design with Frequent Batch Auctions (against order book front-running) and Commit-Reveal Pool (for EVM transactions), implemented in the codebase, not active on the testnet
6. **Storage**: sled as the default and production backend, with an optional ACID-compliant redb backend (MVCC) through the pluggable `StateBackend` trait
7. **Account Abstraction**: ERC-4337-compatible UserOperation bundling, EntryPoint validation, paymaster support, implemented in the codebase, not active on the testnet
8. **Cross-Chain Bridge Infrastructure**: Multi-chain deposit/withdrawal infrastructure with relayer verification (Ethereum, Arbitrum, Optimism, Base, custom chains), implemented in the node but not yet wired to public RPC or live on any network
9. **ZK State Proofs**: Modular framework with mock prover, batch aggregation, and checkpoint chains for trustless light clients and future STARK integration; on the testnet the per-block proof is a development-prover proof of the shielded pool's transition, and checkpoints are not active
10. **Noise P2P Encryption**: A `Noise_XX_25519_ChaChaPoly_BLAKE2s` module (the same pattern as libp2p and WireGuard); reserved, not active: P2P messages are signed but not encrypted
11. **Block Pipeline**: Overlapping execution and consensus (Monad-style pipelining), implemented in the codebase, not active on the testnet
12. **Developer Tooling**: TypeScript SDK (1,012 lines), Block Explorer (1,272 lines), WebSocket subscriptions for real-time events
13. **Economic Security**: PoS with benching and escalating jails (downtime is never slashed; penalties for double-signing are planned before mainnet), an insurance fund with bad-debt accounting, and halving token economics
14. **Production Hardening**: Graceful shutdown, health checks, 475 tests in the current release, an engine benchmark (`tps-bench`)

**Competitive positioning:**

| Capability | Best-in-Class Competitor | Mersennet v7 |
|-----------|--------------------------|----------------|
| EVM Throughput | Monad (~10K TPS) | ~700 transfers/s on the network; engine ~70,000/s measured (`tps-bench`) |
| Order Matching | Hyperliquid (200K ops/s) | ~200 orders/s on the network; engine ~2.5M ops/s measured |
| Finality | Hyperliquid (~200ms) | ~2s |
| EVM ↔ CLOB | Hyperliquid (async CoreWriter, next block) | **Precompile (atomic)** |
| MEV Protection | Ethereum (PBS, partial) | FBA + commit-reveal (designed, not active) |
| Account Abstraction | Ethereum (ERC-4337 external) | ERC-4337 (designed, not active) |
| Cross-Chain | Cosmos (IBC) | Multi-chain bridge (implemented, not live) |
| ZK Proofs | zkSync (validity proofs) | State proof framework (development prover) |
| Smart Contracts | Ethereum (full EVM) | Full EVM + precompile |

The concept of a multi-domain state transition function with atomic cross-domain precompiles provides a platform with real potential. Rather than choosing between a general-purpose chain (Ethereum), a parallel chain (Monad), or a specialized trading chain (Hyperliquid), Mersennet aims to offer all three in a single, coherent system.

We believe Mersennet is well-positioned to capture the intersection of:
- **Real-world asset tokenization** ($16T+ market by 2030): Programmable compliance + institutional-grade order books
- **On-chain derivatives** ($2.5T+ market): Full EVM DeFi composability + native CLOB performance
- **Institutional credit** ($2.5T+ market): Transparent price discovery + EVM settlement logic

The implementation comprises about 70,000 lines of Rust across about 120 source files, with 475 tests in the current release, a live public testnet with an open validator set, CI/CD, and Prometheus observability.

As Mersennet continues to evolve toward mainnet, we welcome contributions from researchers, developers, and the broader blockchain community.

---

## 20. References

### 20.1 Foundational Papers

- [1] Nakamoto, S. (2008). "Bitcoin: A Peer-to-Peer Electronic Cash System." https://bitcoin.org/bitcoin.pdf
- [2] Buterin, V. (2014). "A Next-Generation Smart Contract and Decentralized Application Platform." https://ethereum.org/whitepaper/
- [3] Yakovenko, A. (2020). "Solana: A new architecture for a high performance blockchain." https://solana.com/solana-whitepaper.pdf
- [4] Wood, G. (2016). "Polkadot: Vision for a Heterogeneous Multi-Chain Framework." https://assets.polkadot.network/Polkadot-whitepaper.pdf
- [5] Wood, G. (2014). "Ethereum: A Secure Decentralised Generalised Transaction Ledger." Ethereum Yellow Paper.
- [6] Buchman, E., Kwon, J., & Milosevic, Z. (2018). "The latest gossip on BFT consensus." arXiv:1807.04938 (Tendermint).
- [7] Buterin, V. & Griffith, V. (2017). "Casper the Friendly Finality Gadget." https://arxiv.org/abs/1710.09437
- [8] Monad. (2024). "Parallel Execution." https://docs.monad.xyz/monad-arch/execution/parallel-execution
- [9] Sei Labs. (2024). "Sei v2 - The First Parallelized EVM Blockchain." https://blog.sei.io/sei-v2-the-first-parallelized-evm
- [10] Gelashvili, R. et al. (2023). "Block-STM: Scaling Blockchain Execution by Turning Ordering Curse to a Performance Blessing." Aptos Labs.
- [11] Danezis, G. et al. (2022). "Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus." EuroSys 2022. Spiegelman, A. et al. (2022). "Bullshark: DAG BFT Protocols Made Practical." CCS 2022.
- [12] Malkhi, D. & Nayak, K. (2023). "HotStuff-2: Optimal Two-Phase Responsive BFT." Cryptology ePrint Archive, Paper 2023/397.
- [13] Galxe. (2025). "Grevm: Block-STM Parallel EVM for Reth." https://github.com/galxe/grevm
- [14] Momeni, P. et al. (2025). "BEAST-MEV: Batched Threshold Encryption with Silent Setup for MEV prevention." Cryptology ePrint Archive, Paper 2025/1419.
- [15] Erigon. "Choice of storage engine." https://github.com/erigontech/erigon/wiki/Choice-of-storage-engine
- [16] Succinct Labs. (2025). "SP1: A performant, open-source zkVM." https://docs.succinct.xyz/docs/sp1/introduction

### 20.2 Specifications and Standards

- EIP-1559: Fee market change for ETH 1.0 chain. https://eips.ethereum.org/EIPS/eip-1559
- EIP-2718: Typed transaction envelope. https://eips.ethereum.org/EIPS/eip-2718
- JSON-RPC 2.0 Specification. https://www.jsonrpc.org/specification

### 20.3 Technical Documentation

- revm: Rust EVM implementation. https://github.com/bluealloy/revm
- sled: Embedded database. https://github.com/spacejam/sled
- Ethereum Yellow Paper: Formal specification of Ethereum. https://ethereum.github.io/yellowpaper/paper.pdf

### 20.4 Further Reading

- B-money (Wei Dai, 1998): http://www.weidai.com/bmoney.txt
- Reusable Proofs of Work (Hal Finney, 2005): https://nakamotoinstitute.org/finney/rpow/
- Colored Coins: https://docs.google.com/document/d/1AnkP_cVZTCMLIzw4DvsW6M8Q2JC0lIzrTLuoWu2z1BE/
- GHOST Protocol (Sompolinsky & Zohar, 2013): https://eprint.iacr.org/2013/881.pdf

---

## Appendix A: Mathematical Notation

### A.1 Data Types

- $\mathbb{U}_{256}$: 256-bit unsigned integer
- $\mathbb{Z}_{128}$: 128-bit signed integer
- $\mathbb{B}^*$: Arbitrary byte string
- $\mathbb{B}_{n}$: Fixed-length byte string of $n$ bytes
- $\mathbb{A}_{20}$: 20-byte address (20 bytes)
- $\Sigma^*$: Arbitrary string over alphabet $\Sigma$
- $\mathbb{N}$: Natural numbers (non-negative integers)

### A.2 Functions and Operators

- $H(\cdot)$: Keccak-256 hash function; $H: \mathbb{B}^* \rightarrow \mathbb{B}_{32}$
- $||$: Concatenation operator
- $\lfloor x \rfloor$: Floor function
- $\min(a, b)$, $\max(a, b)$: Minimum, maximum

### A.3 Complexity Notation

- $O(f(n))$: Upper bound; $g(n) \in O(f(n))$ iff $\exists c, n_0 : \forall n > n_0,\, g(n) \leq c \cdot f(n)$
- $\Omega(f(n))$: Lower bound
- $\Theta(f(n))$: Tight bound ($O$ and $\Omega$)

### A.4 Probability

- $P(A)$: Probability of event $A$
- $P(A \mid B)$: Conditional probability of $A$ given $B$

## Appendix B: Glossary

- **ADL**: Auto-Deleveraging; backstop mechanism that closes profitable positions when insurance fund is depleted
- **BFT**: Byzantine Fault Tolerance
- **Block-STM**: Software Transactional Memory for blockchain; optimistic parallel execution with MVCC validation
- **CLOB**: Central Limit Order Book
- **Commit-Reveal**: Two-phase MEV protection where users commit a hash before revealing the actual transaction
- **EVM**: Ethereum Virtual Machine
- **FBA**: Frequent Batch Auction; discrete-time uniform-price auction mechanism
- **FIFO**: First-In-First-Out
- **FOK**: Fill-Or-Kill
- **GTC**: Good-Till-Canceled
- **HotStuff-2**: Two-phase BFT consensus protocol with linear communication complexity
- **IOC**: Immediate-Or-Cancel
- **MEV**: Maximal Extractable Value; profit extractable by reordering/inserting/censoring transactions
- **MVCC**: Multi-Version Concurrency Control; allows multiple speculative versions of state
- **PoH**: Proof of History (Solana)
- **PoS**: Proof-of-Stake
- **Precompile**: Native code callable from EVM at a fixed address with predefined gas costs
- **QC**: Quorum Certificate; proof that 2/3+ of stake has voted for a specific block
- **RPC**: Remote Procedure Call
- **Slashing**: Economic penalty for validator misbehavior
- **Super majority**: more than 2/3 of the active stake; threshold for finality
- **TTL**: Time-To-Live
- **Unbonding**: Process of withdrawing staked tokens after a waiting period
- **VWAP**: Volume-Weighted Average Price; used for position entry price calculation

## Appendix C: Version History

- **v7.1** (June 2026): **Tokenomics & collateral finalization**. Mersenne-prime tokenomics adopted across the protocol: supply cap $2^{89}-1$ wei (≈618.97M MRSN, the design limit), initial block reward $2^{61}-1$ wei (≈2.3 MRSN), halving every 33,550,336 blocks (the 5th perfect number $2^{12}(2^{13}-1)$, whose Mersenne factor $2^{13}-1=8191$ is the mainnet chain ID); block-reward emission converges to ≈154.72M MRSN. CLOB collateral is now **backed 1:1 by escrowed native MRSN**: `depositCollateral` moves native MRSN into the precompile escrow (`0x0100`) and `withdrawCollateral` pays it back, so an unbackable deposit reverts rather than minting collateral. WebSocket `MersennetOrdersTrades` fill events are now emitted to subscribers.
- **v7.0** (March 2026): **Production infrastructure release**. Optional storage engine (redb with ACID/MVCC via pluggable `StateBackend` trait), WebSocket real-time subscriptions (6 event types), Block pipeline (overlapping execution+consensus), Noise protocol P2P encryption (Noise_XX_25519_ChaChaPoly_BLAKE2s), ZK state proofs (modular prover framework with batch aggregation and checkpoint chains), Account Abstraction (ERC-4337 UserOperation/EntryPoint/Bundler), Cross-chain bridge infrastructure (Ethereum/Arbitrum/Optimism/Base with relayer verification), TypeScript SDK (1,012 lines), Block Explorer (1,272 lines), production hardening (graceful shutdown, health checks), 72 tests passing, 36 Rust source files, 15,205 lines of Rust
- **v6.0** (March 2026): **Major architecture upgrade**. Parallel EVM execution (Block-STM optimistic concurrency, MVCC validation, automatic fallback), HotStuff-2 two-phase BFT consensus (Quorum Certificates, 2-chain commit rule), CLOB Precompile at `0x0100` (8 Solidity-callable functions for atomic EVM ↔ order book interaction), Frequent Batch Auctions (uniform-price MEV-resistant matching), Commit-Reveal MEV protection, Insurance Fund + Auto-Deleveraging, match-time margin validation, comprehensive competitive analysis (vs. Ethereum, Solana, Monad, Sei, Aptos, Sui, Hyperliquid, dYdX, BASE, XDC, TRON), updated benchmarks (replaced in this edition by the measured `tps-bench` figures of §14.6), expanded Related Work table, updated code organization (28 source files, 10,600 lines), 16 academic references
- **v5.0** (January 2026): Technical depth, adding position VWAP formula, entry price update math, order book complexity table (Big-O), EIP-1559 numerical example, Attack Analysis probability formulae (Bitcoin Gambler's Ruin comparison), Benchmarks section (block execution, order matching, RPC latency), expanded Appendix A (complexity notation, probability), new Appendix D (Complexity Analysis), new Appendix E (Formulae Reference)
- **v4.0** (January 2026): Incorporates patterns from top blockchain whitepapers, adding Preface & scope, Related Work table, Terminology, performance numbers, Attack Analysis, wire formats
- **v3.0** (January 2026): Ethereum-style expansion, adding conceptual intro, Applications, Miscellanea, comparison table
- **v2.0** (January 2026): Comprehensive technical whitepaper
- **v1.0** (Initial): Basic technical draft

---

## Appendix D: Complexity Analysis

Summary of asymptotic complexity for key operations:

| Component | Operation | Time | Space |
|-----------|-----------|------|-------|
| **Mempool** | Insert tx | $O(\log k)$ | $O(1)$ |
| | Evict (full) | $O(n)$ scan | - |
| | Select for block | $O(n \log n)$ sort | $O(m)$ |
| | Promote/Demote | $O(n)$ scan | - |
| **EVM (sequential)** | Execute tx | $O(gas)$ | $O(1)$ per op |
| | SLOAD/SSTORE | $O(\log |St|)$ | - |
| **EVM (parallel)** *(v6.0)* | Dependency analysis | $O(n)$ | $O(n \cdot |A|)$ |
| | Group formation (Union-Find) | $O(n \cdot \alpha(n))$ | $O(n)$ |
| | Parallel execution | $O(\max_g |G_g| \cdot gas)$ | $O(k \cdot |DB|)$ |
| | MVCC validation | $O(n \cdot |W|)$ | $O(n \cdot |W|)$ |
| | State merge | $O(\sum_g |dirty_g|)$ | $O(1)$ per group |
| **Order Book** | Insert order | $O(\log L)$ | $O(1)$ |
| | Match (full fill) | $O(L \cdot \bar{k})$ | $O(trades)$ |
| | Cancel | $O(\log L + k)$ | $O(1)$ |
| **FBA** *(v6.0)* | Clearing price | $O(n \log n)$ sort | $O(n)$ |
| | Pro-rata fill | $O(n)$ | $O(fills)$ |
| **CLOB Precompile** *(v6.0)* | ABI decode + dispatch | $O(1)$ | $O(1)$ |
| | placeOrder | $O(\log L + \bar{k})$ | $O(1)$ |
| **Commit-Reveal** *(v6.0)* | Commit/Reveal | $O(1)$ hash | $O(1)$ |
| | Prune expired | $O(n)$ | - |
| **Bridge** | Enqueue/Dequeue | $O(1)$ | $O(1)$ |
| **State** | Commit (full rewrite) | $O(N)$ | - |
| | State root | $O(N \log N)$ sort + hash | $O(N)$ |
| **Consensus (live, one vote each)** | Finality votes | $O(|V|)$ messages | $O(|V|)$ |
| **Consensus (HotStuff-2)** *(v6.0)* | Propose + Vote | $O(|V|)$ linear | $O(|V|)$ |
| | QC formation | $O(|V|)$ | $O(|V|)$ |
| | 2-chain commit | $O(1)$ | $O(1)$ |

$n$ = mempool/batch size, $k$ = txs per sender or parallel groups, $m$ = selected txs, $L$ = price levels, $\bar{k}$ = avg orders/level, $|V|$ = validators, $|A|$ = addresses per tx, $|W|$ = write set per tx, $|dirty|$ = modified accounts, $|DB|$ = database size, $\alpha(n)$ = inverse Ackermann (nearly constant), $|G_g|$ = transactions in group $g$.

---

## Appendix E: Formulae Reference

### State & Consensus

| Formula | Description |
|---------|-------------|
| $S = (S_{evm}, S_{orders}, S_{bridge})$ | Multi-domain state |
| $T = \lfloor 2 S_{total} / 3 \rfloor + 1$ | Finality threshold |
| $\text{proposer}(h, r) = L_t[((h + r) \bmod n) + 1]$ | Round-robin proposer ($L_t$ = address-sorted active set without benched validators, $n$ its length, $r$ the round) |
| $R(h) = R_0 \cdot 2^{-\lfloor h/H \rfloor}$ | Block reward (halving) |
| $reward_v = R \cdot s_v / S_{\mathrm{total}}$ | Per-validator reward ($s_v$ = stake of validator $v$) |

### HotStuff-2 Consensus *(v6.0)*

| Formula | Description |
|---------|-------------|
| $QC = (blockHash, height, round, signers, aggregateStake)$ | Quorum Certificate |
| $\text{commit}(B) \iff \exists QC_r(B) \land \exists QC_{r+1}(B')$ | 2-chain commit rule |
| $timeout(r) = base + (r - lastCommit) \cdot delta$ | Progressive timeout |
| $leader(h, r) = validators[(h + r) \bmod n]$ | Leader rotation (live); weighted election is a design option |

### Slashing (planned design)

| Formula | Description |
|---------|-------------|
| $P_{escalated} = P_{base} + (offenses + misses) \cdot step$ | Planned escalated penalty (bps); downtime is never slashed |
| $slashAmount = stake \cdot P_{escalated} / 10{,}000$ | Slash amount |

### Fee Market (EIP-1559)

| Formula | Description |
|---------|-------------|
| $G_{target} = G_{limit} / \gamma$ | Target gas per block |
| $baseFee_{t+1} = baseFee_t (1 + (G_{used} - G_{target})/(G_{target} \cdot D))$ | Base fee update |
| $fee = gasUsed \cdot gasPrice$ | Transaction fee |
| $burned = 0.25 \cdot baseFee \cdot G_{used}$ | Burned per block since block 1,969,200 (50% to the treasury, 25% to the proposer) |

### MersennetOrders

| Formula | Description |
|---------|-------------|
| $IM = notional \cdot initialBps / 10{,}000$ | Initial margin |
| $MM = notional \cdot maintenanceBps / 10{,}000$ | Maintenance margin |
| $\text{Equity} = \text{Collateral} + \sum_{p \in P} \text{UnrealizedPnL}(p)$ | Account equity ($P$ = positions) |
| $\text{UnrealizedPnL}(p) = \text{size}(p) \cdot (\text{markPrice} - \text{entryPrice}(p))$ | Position PnL |
| $entryPrice_{new} = (|size_{old}| \cdot ep_{old} + fill \cdot price) / (|size_{old}| + fill)$ | VWAP entry price |
| $insuranceFund \mathrel{+}= listingFees + liquidationFees / 2 + contributions$ | Insurance fund inflows (no trading fee on the testnet) |

### Frequent Batch Auctions *(v6.0)*

| Formula | Description |
|---------|-------------|
| $D(p) = \sum_{b : price_b \geq p} size_b$ | Cumulative demand at price $p$ |
| $S(p) = \sum_{s : price_s \leq p} size_s$ | Cumulative supply at price $p$ |
| $p^* = \max\{p : D(p) \geq S(p)\}$ | Clearing price |
| $V^* = \min(D(p^*), S(p^*))$ | Matched volume |
| $fill_b = size_b \cdot V^* / D(p^*)$ | Pro-rata buy fill |

### Parallel Execution *(v6.0)*

| Formula | Description |
|---------|-------------|
| $A(tx_i) = (R_i, W_i)$ | Transaction access set (reads, writes) |
| $tx_i \sim tx_j \iff W_i \cap (R_j \cup W_j) \neq \emptyset$ | Conflict relation |
| $balance_{cb} = balance_{cb}^{base} + \sum_g \Delta_{cb}^g$ | Coinbase merge across groups |

### Commit-Reveal *(v6.0)*

| Formula | Description |
|---------|-------------|
| $commitment = H(tx \| salt)$ | Commitment hash |
| $validUntil = commitBlock + commitWindow$ | Commitment expiration |

### Mempool

| Formula | Description |
|---------|-------------|
| $fee_{new} \geq fee_{old} \cdot (1 + bumpBps/10{,}000)$ | Replacement fee bump |

---

## Appendix F: RPC Method Quick Reference

Orders, cancels and collateral moves are signed transactions to the precompile `0x…0100`, sent with `eth_sendRawTransaction`. The mutation methods below are disabled on public nodes.

**Mersennet Native Methods:**

| Method | Description |
|--------|-------------|
| `mersennetId` | Returns chain ID |
| `mersennet_blockNumber` | Returns latest block number |
| `mersennet_getBalance` | Returns account balance |
| `mersennet_getBlockByNumber` | Returns block by number |
| `mersennet_sendTransaction` | Disabled on public nodes (returns `-32601`); use `eth_sendRawTransaction` |
| `mersennet_getTransactionReceipt` | Returns receipt by hash |
| `mersennet_getDomainEvents` | Returns filtered domain events |

**MersennetOrders Methods:**

| Method | Description |
|--------|-------------|
| `mersennet_orders_addMarket` | Disabled (returns `-32601`); markets are listed with `createMarket` on the precompile |
| `mersennet_orders_submitOrder` | Unsigned order: refused on public nodes (`-32604`); send a signed `placeOrder` transaction |
| `mersennet_orders_cancelOrder` | Unsigned cancel: refused on public nodes (`-32604`); send a signed `cancelOrder` transaction |
| `mersennet_orders_getOrderBook` | Returns order book |
| `mersennet_orders_getOpenOrders` | Returns user's open orders |
| `mersennet_orders_depositCollateral` | Unsigned deposit: refused on public nodes (`-32604`); send a signed `depositCollateral` transaction |
| `mersennet_orders_setMarginParams` | Disabled (returns `-32601`) |
| `mersennet_orders_isLiquidatable` | Checks if an account can be liquidated |
| `mersennet_orders_liquidate` | Disabled (returns `-32601`); call `liquidate(address)` on the precompile |

Collateral withdrawal is performed via the CLOB precompile (`withdrawCollateral(uint256)` at `0x0100`), not a dedicated RPC method.

**Bridge Methods:** the four `mersennet_bridge_*` queue methods (`enqueueOrdersToEvm`, `enqueueEvmToOrders`, `dequeueOrdersToEvm`, `dequeueEvmToOrders`) are disabled over RPC. The queues are consensus state and change only through block execution.

**Ethereum Compatibility Layer:**

| Method | Alias For | Description |
|--------|-----------|-------------|
| `eth_chainId` | `mersennetId` | Returns chain ID |
| `eth_blockNumber` | `mersennet_blockNumber` | Returns latest block number |
| `eth_getBalance` | `mersennet_getBalance` | Returns account balance |
| `eth_getBlockByHash` | - | Returns block by hash |
| `eth_gasPrice` | - | Returns current gas price |
| `eth_getCode` | - | Returns contract code |
| `eth_getStorageAt` | - | Returns storage value |
| `eth_getTransactionCount` | - | Returns account nonce |
| `eth_call` | - | Simulates call (no state change) |
| `eth_estimateGas` | - | Estimates gas for call |
| `eth_sendRawTransaction` | - | Submits a signed transaction (the way to send) |
| `net_version` | - | Returns network ID |
| `web3_clientVersion` | - | Returns client version |

**CLOB Precompile ABI** *(accessible from Solidity at `0x0100`)*:

| Function Selector | Function | Gas |
|-------------------|----------|-----|
| `placeOrder(uint64,bool,uint256,uint256,uint8)` | Place limit order | 50,000 |
| `cancelOrder(uint256)` | Cancel order | 20,000 |
| `depositCollateral(uint256)` | Deposit margin | 25,000 |
| `withdrawCollateral(uint256)` | Withdraw margin | 25,000 |
| `getPosition(uint64)` | Get position | 5,000 |
| `getCollateral()` | Get collateral | 3,000 |
| `isLiquidatable(address)` | Check liquidation | 10,000 |
| `getBestBidAsk(uint64)` | Get top-of-book | 5,000 |

---

**End of Whitepaper**
