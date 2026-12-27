---
title: "Error Reference"
description: "Every JSON-RPC error code Mersennet returns, what causes it, and how to fix it."
---

Every error the Mersennet RPC can return, in one place. Errors follow the
JSON-RPC 2.0 envelope:

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32602, "message": "invalid address" } }
```

## Standard JSON-RPC

| Code | Meaning | Typical cause & fix |
|------|---------|---------------------|
| `-32700` | Parse error | Request body is not valid JSON. Check `Content-Type: application/json` and quoting. |
| `-32600` | Invalid request | Malformed JSON-RPC envelope, empty batch, more than 100 calls in a batch, or a body over 2 MiB. |
| `-32601` | Method not found | Typo in the method name; a method disabled on this node (`eth_sendTransaction`, `mersennet_orders_addMarket` / `setMarginParams` / `liquidate` over RPC); or any non-subscription method sent over the WebSocket endpoint (`WS: method not supported`). See [Methods](/developers/rpc/methods/). |
| `-32602` | Invalid params | Wrong type, missing field, or malformed hex (addresses are 20 bytes `0x…`, hashes 32 bytes). The message names the offending parameter. |
| `3` | Execution reverted | `eth_call` / `eth_estimateGas` of a call that reverts. `message` is `execution reverted`, plus `: <reason>` when the revert data is a Solidity `Error(string)`; `data` is the revert bytes (`0x…`, `0x` for a bare `revert()`). Same shape as geth, so ethers, viem and wallets decode it (ethers v6: `CALL_EXCEPTION` with `e.data` and `e.reason`). |
| `-32000` | Execution error | Generic server-side failure while executing the request: the message carries the underlying reason. Also a call that *halts* in `eth_call` / `eth_estimateGas` (`out of gas`, `invalid opcode: INVALID`, `gas required exceeds allowance (N)`, …). |

## Transaction submission

| Code | Meaning | Typical cause & fix |
|------|---------|---------------------|
| `-32005` | Transaction rejected | The mempool refused the transaction. The `data` field carries the rejection reason: nonce too low, insufficient balance, fee below floor, wrong chain ID (testnet `131071`, mainnet `8191`), invalid signature, or a full queue. Also returned (with HTTP 429) when the per-IP rate limit of 100 requests/second is exceeded: back off and retry. |

## Order book (`mersennet_orders_*`)

| Code | Error | Fix |
|------|-------|-----|
| `-32604` | Unsigned mutation disabled | Unsigned `mersennet_orders_*` mutations are disabled on this node; submit a signed transaction to the precompile at `0x…0100`. |

CLOB and staking business errors (unknown market, bad tick/lot size, insufficient collateral, not the order's owner, …) are **reverts with a reason** from block 1,969,200 (passed at 16:40 UTC on Tue 29 Sep 2026): the transaction fails with `Error(string)` output carrying the precompile's message, and only the call's base gas (20,000) plus the intrinsic cost is charged; the rest is refunded, like a Solidity `require`. `eth_call` and `eth_estimateGas` report the same refusal as a code `3` error (`execution reverted: unknown market`, revert bytes in `data`), so a client can simulate an order and show the reason before sending it (the trade terminal does). Older node releases returned the revert bytes as the `result` of `eth_call` and a gas figure from `eth_estimateGas`; `mersennet_call` keeps that older answer. Before that block a refused call is a precompile *halt*: empty output and the whole gas limit consumed.

Three calls are the exception and do **not** revert: a refused `withdrawCollateral`, `withdrawTokenCollateral` or `liquidate` (a withdrawal larger than the collateral or one that would leave the account below maintenance margin, an unknown token, an account that is not liquidatable) succeeds and returns `false`. The transaction is mined with status 1 and nothing moves, so simulate it with `eth_call` first (the `result` is the encoded `false`) or check the collateral afterwards.

Reason strings (verbatim): `unknown market`, `market is halted`, `size must be > 0`, `fok not fillable`, `insufficient collateral for initial margin`, `caller does not own this order`, `post-only order would cross the book`, `post-only/expiry flags require GTC time-in-force`, `market symbol already exists`, `invalid market parameters`, `token is not a registered collateral asset` (from `depositTokenCollateral`), plus the agent-delegation and calldata messages (`invalid agent address`, `missing marketId`, `invalid TimeInForce value`, …).

## Privacy / shielded

| Code | Meaning | Fix |
|------|---------|-----|
| `-32604` | Forbidden | The viewing key or grant doesn't authorize this read. Check the grant's `scope` and expiry; see [Selective Disclosure](/privacy/selective-disclosure/). |
| `-32605` | Method disabled | Shielded methods are gated behind the privacy hard fork: before activation, shielded mutations return this code. After the fork the transparent state, log and transaction-metadata methods (`eth_getLogs`, `eth_getTransactionByHash`, receipts, filters, `eth_getBalance`…) return it instead. |

:::tip[Debugging checklist]
1. Wrong network? `eth_chainId` should return `0x1ffff` (testnet) or `0x1fff` (mainnet).
2. Stale nonce? `eth_getTransactionCount(addr, "pending")` returns the nonce of the mined state: the tag is ignored and transactions still waiting in the mempool are not counted. When you send several transactions in a row, count the nonce locally.
3. Shielded call failing? Confirm privacy activation by checking whether shielded mutations return `-32605` ("shielded methods are disabled until the privacy hard fork activates"); that indicates the fork has not activated.
:::
