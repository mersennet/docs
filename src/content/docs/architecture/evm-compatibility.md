---
title: "EVM Compatibility"
description: "How Mersennet runs the EVM: supported opcodes, precompiles, transaction types and gas, and what differs from Ethereum for Solidity contracts."
---

Mersennet implements an **EVM-compatible** execution environment, allowing developers to deploy and run existing Ethereum smart contracts with minimal or no modification. This document describes the EVM implementation, supported features, and differences from Ethereum mainnet.

## Overview

| Aspect | Mersennet |
|--------|-------------|
| **EVM Version** | Prague with EOF (revm `SpecId::PRAGUE_EOF`, a pre-final Prague spec) |
| **Chain ID** | 131071 |
| **Token** | MRSN (18 decimals) |
| **Block Time** | ~2 seconds |

## Prague EVM

Mersennet runs revm's **Prague with EOF** specification (`SpecId::PRAGUE_EOF`, a pre-final version of Prague), which includes:

- All Shanghai features, including **PUSH0** (EIP-3855)
- Cancun features, including **transient storage** (`TSTORE`/`TLOAD`, EIP-1153) and **MCOPY** (EIP-5656)
- Prague-era additions as that pre-final spec defines them. Two Prague features are not available: the BLS12-381 precompiles (EIP-2537) and type-4 (EIP-7702) transactions, which are refused.

Contracts compiled for any solc `evmVersion` up to Cancun deploy unchanged, and standard tooling works (Hardhat, Foundry, Remix, and standard wallets). One difference matters for some contracts: on this testnet `block.timestamp`, `blockhash`, `block.coinbase` and `block.prevrandao` do not yet return what Ethereum returns, so contracts that depend on them do not behave as on Ethereum yet. A coming release changes this.

## Supported Opcodes

Mersennet supports the standard Ethereum opcodes defined in the Prague spec, including:

- **Arithmetic**: ADD, SUB, MUL, DIV, MOD, etc.
- **Comparison**: LT, GT, SLT, SGT, EQ, etc.
- **Bitwise**: AND, OR, XOR, NOT, SHL, SHR, SAR
- **Crypto**: KECCAK256, ECRECOVER
- **Memory/Storage**: MSTORE, MLOAD, SLOAD, SSTORE
- **Control flow**: JUMP, JUMPI, PC, JUMPDEST
- **System**: CALL, DELEGATECALL, STATICCALL, CREATE, CREATE2
- **Block/Context**: NUMBER, GASLIMIT, BASEFEE, CHAINID, etc. (BLOCKHASH, TIMESTAMP, COINBASE and PREVRANDAO exist but do not yet return what Ethereum returns; see above)

## Precompiles

### Standard Ethereum Precompiles

Mersennet supports the standard Ethereum precompiles at 0x01-0x0a. The BLS12-381 precompiles that Prague adds (EIP-2537) are not available.

| Address | Precompile | Description |
|---------|------------|-------------|
| 0x01 | ecRecover | ECDSA signature recovery |
| 0x02 | SHA256 | SHA-256 hash |
| 0x03 | RIPEMD160 | RIPEMD-160 hash |
| 0x04 | identity | Identity (copy input to output) |
| 0x05 | modexp | Modular exponentiation |
| 0x06 | ecAdd | Elliptic curve point addition |
| 0x07 | ecMul | Elliptic curve scalar multiplication |
| 0x08 | ecPairing | BN254 pairing |
| 0x09 | blake2f | BLAKE2 compression function |
| 0x0a | KZG point evaluation | EIP-4844 point-evaluation precompile |

### Mersennet Extensions

Mersennet adds **custom precompiles** for native protocol features:

| Address | Precompile | Description |
|---------|------------|-------------|
| **0x0100** | **MersennetOrders** | Native on-chain CLOB: orders, markets, collateral |
| **0x0200** | Shielded transfer | Shielded-pool transfers (privacy hard fork) |
| **0x0201** | Shield / unshield bridge | Transparent ↔ shielded value movement (privacy hard fork) |
| **0x0202** | Code publication | Contract-code publication for the shielded EVM |
| **0x0300** | State-proof verifier | Checks state-transition proofs on-chain; on the testnet these are development-prover proofs (a hash of the public outputs), not zero-knowledge proofs |
| **0x0400** | **MersennetStaking** | Delegated staking: `delegate`, `undelegate`, `claimRewards`, `withdrawUnbonded` |

See [MersennetOrders (On-chain CLOB)](/architecture/order-book/) and the [Staking Guide](/validators/staking/) for full documentation.

## Gas Metering

Mersennet uses gas metering consistent with Ethereum:

- Each opcode has a cost (e.g. ADD = 3, SSTORE = 20,000 for cold)
- Transactions specify a `gasLimit`; execution stops if gas is exhausted
- Gas is paid in MRSN (converted at the current gas price)

Gas costs follow revm's pre-final Prague spec (`PRAGUE_EOF`), which keeps costs predictable when porting contracts.

## Differences from Ethereum Mainnet

### Transaction Format

Mersennet uses a **custom binary transaction format** alongside standard Ethereum RLP-encoded (EIP-155) transactions, and `eth_sendRawTransaction` accepts both. Key points:

- Transactions include: `from`, `to`, `value`, `data`, `gasLimit`, `gasPrice`, `nonce`
- Accepted Ethereum envelopes: legacy (EIP-155), type 1 (EIP-2930) and type 2 (EIP-1559). Type 3 (blob) and type 4 (EIP-7702) transactions are refused.
- Chain ID 131071 is used for replay protection (testnet)

### EIP-1559 Base Fee (Send No Tip)

Mersennet implements EIP-1559's dynamic base fee: the base fee adjusts each block based on target utilization (`fee_elasticity_multiplier: 2`, `fee_max_change_denominator: 8`, i.e. up to 12.5% change per block). `eth_maxPriorityFeePerGas` returns `0x0`, and wallets should send **no tip**: an EIP-1559 transaction is charged its `maxFeePerGas` for every unit of gas it uses, and the part above the base fee is not paid to the proposer. A `maxFeePerGas` close to the base fee (`eth_gasPrice`) keeps the cost down.

Validators earn primarily from **block rewards**, not transaction fees. Fee market parameters are node configuration (`engine.fee_elasticity_multiplier`, `engine.fee_max_change_denominator`), the same in every node's canonical config.

### Block Structure

Mersennet blocks include additional fields beyond standard Ethereum:

- **Rewards**: Per-validator block reward distribution
- **MersennetOrders events**: Order submissions, trades, liquidations (if applicable)

The RPC and block structure expose these for explorers and indexers.

### Native Token

- **Ethereum**: ETH (18 decimals)
- **Mersennet**: MRSN (18 decimals)

Same decimal precision, so contract logic that assumes 18 decimals works unchanged.

## Summary

| Feature | Status |
|---------|--------|
| Prague EVM | ✅ revm `PRAGUE_EOF` (pre-final Prague); no BLS12-381 precompiles, type-4 transactions refused |
| Standard opcodes | ✅ Supported |
| Block values (`block.timestamp`, `blockhash`, `block.coinbase`, `block.prevrandao`) | Not yet as on Ethereum (a coming release changes this) |
| Standard precompiles | ✅ 0x01-0x0a |
| MersennetOrders precompile (0x0100) | ✅ Supported |
| MersennetStaking precompile (0x0400) | ✅ Supported |
| Custom tx format | ✅ Custom binary + Ethereum RLP (EIP-155) both accepted |
| EIP-1559 | ✅ Dynamic base fee; a type-2 transaction pays its `maxFeePerGas`, so send no tip |
| Gas metering | ✅ Ethereum-compatible |

Mersennet is designed for **EVM ecosystem compatibility**: deploy your contracts, use your tools, and leverage the native MersennetOrders precompile for advanced DeFi strategies.
