---
title: "Verifiable state: SP1 + Groth16 bridge"
description: "Each block's shielded pool transition runs through the SP1 proof pipeline (development proofs today), with a Groth16 bridge designed to verify it on Ethereum for trustless light clients."
---

Privacy is only half of the design. The other half is **verifiability**: anyone should be able to confirm that Mersennet's state evolved correctly, from a succinct proof, without trusting a full node. Today the proof covers the **shielded pool**: for every block, the transition of the pool's note commitment root and nullifier root runs through the **SP1** proof pipeline. The pool is empty until the privacy hard fork; transparent balances and the order book are secured by validator finality (votes from more than 2/3 of stake), not by this proof. The testnet currently emits **development proofs** (deterministic hash commitments over the block program's outputs, not yet zero-knowledge proofs); the `sp1` build feature hands proving and verification to external SP1 prover programs, named by `MERSENNET_SP1_PROVE_ADAPTER` and `MERSENNET_SP1_VERIFY_ADAPTER`. In the production design, proofs are verified on Ethereum through a **Groth16** bridge (the Ethereum verifier contract is not yet deployed).

## State transition proofs (SP1)

For each block, a prover runs the Mersennet state-transition program inside [SP1](https://docs.succinct.xyz) (a RISC-V zkVM) and produces a proof that:

- The shielded pool's previous note commitment root transitions to the new one under the block's shielded transactions (today transfers, shields, unshields and liquidation executions; shielded orders and liquidation claims do not enter the proof yet).
- The previous nullifier root transitions to the new nullifier root (no double-spends).
- The market state hash and block hash are consistent.

The proof and its public outputs are retrievable over JSON-RPC:

```bash
# Fetch the latest state-transition proof
curl -s https://rpc.mersennet.com \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"mersennet_getLatestStateProof","params":[]}'
```

```json
{
  "blockHeight": 1592357,
  "prevStateRoot": "0x…",
  "newStateRoot":  "0x…",
  "prevNullifierRoot": "0x…",
  "newNullifierRoot":  "0x…",
  "blockHash":     "0x…",
  "newMarketStateHash": "0x…",
  "txCount": 12,
  "proofBincodeHex": "0x…",
  "proofType": "SP1",
  "proverMode": "development"
}
```

`prevStateRoot` and `newStateRoot` are the shielded pool's note commitment roots, not the block header's state root; until the privacy hard fork they stay the same from block to block. Note that `proofType` is `"SP1"` in both modes; `proverMode` is the authoritative field distinguishing real SP1 proofs from development ones.

A stateless verifier is available as `mersennet_verifyStateProof`, and `mersennet_getStateProof` fetches the proof for a block still inside the node's recent window (about 2,048 blocks on the public RPC; older heights return `proof: null`).

## The Ethereum bridge (Groth16)

To anchor Mersennet on Ethereum, the design **wraps the SP1 proof into a Groth16 proof** and submits it to an on-chain verifier. This lets an Ethereum contract (and therefore any Ethereum-based light client) accept Mersennet state roots as soon as a valid proof is verified. `Groth16Verifier.sol` is in the contracts repo and ships without a verifying key (it is set once the wrapping circuit is final); the wrapping helper is in the node repo (`programs/state-transition-wrap`). **This path is not yet live**: no verifier is deployed on Ethereum today.

```mermaid
flowchart LR
  Block["Mersennet block"] --> SP1["SP1 state-transition proof"]
  SP1 --> Wrap["Groth16 wrapping circuit"]
  Wrap --> Verifier["Groth16Verifier.sol (Ethereum)"]
  Verifier --> Bridge["Bridge: accepts new state root"]
  Bridge --> Light["Light clients / cross-chain apps"]
```

The bridge contract consumes the proof together with the block program's public outputs (encoded as field elements) and, on success, records the verified state root. The chain-side path that prepares this calldata and the on-chain verification precompile are part of the protocol's verifiable-state workstream.

## Why this enables light clients

A light client does not need to re-execute Mersennet or trust a specific RPC provider. It only needs to:

1. Obtain the latest state proof (`mersennet_getLatestStateProof`).
2. Verify it (`mersennet_verifyStateProof` today, or via the Ethereum Groth16 verifier once deployed).
3. Trust the resulting shielded pool roots.

This is the foundation for trustless bridges, cross-chain messaging, and independent verification of the chain's privacy invariants.

Note: trustless verification requires `proverMode: "sp1"`. Development proofs verify pipeline integrity end to end, but anyone can regenerate them from public outputs, so they still require trusting the proving node.

## Current Status on Testnet

The testnet generates a state proof for **every block** and carries it with the block over gossip. Nodes do not verify these proofs when they import blocks: a proof is checked on request, with `mersennet_verifyStateProof`. The RPC serves proofs for about the last 2,000 blocks only. This is live today, ahead of the privacy hard fork. Proof responses include a `proverMode` field:

- `development`: the proof pipeline runs end-to-end with a fast development prover (what the testnet currently uses; the [explorer](https://explorer.mersennet.com/verify) labels these "Development proof")
- `sp1`: real SP1 zkVM proving on dedicated prover hardware

The proof format, roots, and verification flow are identical in both modes, so integrations built against development proofs carry over unchanged. See the [Shielded JSON-RPC reference](/developers/privacy/shielded-rpc/) for exact response shapes.
