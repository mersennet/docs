---
title: "Integrate Mersennet"
description: "One page for partners adding Mersennet: wallets, custody and payments, data providers, trading firms, and infrastructure. Network settings, finality, APIs, limits and test funds."
---

This page is for teams adding Mersennet to an existing product. Pick your section; each one lists what to set, what differs from Ethereum, and how to test it.

:::caution[Testnet]
Mersennet is a public testnet. MRSN has no monetary value, there is no mainnet yet, and a testnet can be reset ([testnet policies](/resources/testnet-policies/)). Keep the chain ID, the endpoints and the contract addresses in your configuration, not in your code.
:::

## The essentials

| | |
|---|---|
| **Chain ID** | `131071` (`0x1ffff`) |
| **RPC** | `https://rpc.mersennet.com`, 100 requests per second per IP, no key |
| **WebSocket** | `wss://rpc.mersennet.com`, subscriptions only |
| **Native token** | MRSN, 18 decimals |
| **Blocks** | about every 2 seconds |
| **Explorer** | `https://explorer.mersennet.com` with `/tx/<hash>`, `/address/<address>` and `/block/<number>` |
| **Test funds** | [faucet.mersennet.com](https://faucet.mersennet.com), or the [faucet API](/getting-started/faucet/) |

Addresses, keys, signatures and transactions are Ethereum's: existing EVM libraries work without changes. Full list: [Network Information](/getting-started/network-info/).

**What differs from Ethereum**

- **No tip.** `eth_maxPriorityFeePerGas` returns `0x0`. Transactions pay the base fee, at least 1 gwei.
- **Finality is fast and explicit.** A block is final once more than two thirds of the active stake has signed it, normally within a block or two. Read it with the `finalized` block tag.
- **Sign locally.** `eth_sendTransaction` is disabled; send signed transactions with `eth_sendRawTransaction`.
- **Logs are paged.** `eth_getLogs` accepts at most 2,000 blocks per call.
- **No `debug_*` or `trace_*` methods.**

## Wallets

Offer the network with one call ([EIP-3085](https://eips.ethereum.org/EIPS/eip-3085)):

```javascript
await window.ethereum.request({
  method: 'wallet_addEthereumChain',
  params: [{
    chainId: '0x1ffff',
    chainName: 'Mersennet Testnet',
    nativeCurrency: { name: 'MRSN', symbol: 'MRSN', decimals: 18 },
    rpcUrls: ['https://rpc.mersennet.com'],
    blockExplorerUrls: ['https://explorer.mersennet.com'],
  }],
});
```

- Show the fee from `eth_estimateGas` and the base fee. Hide the tip field, or set it to 0.
- Mark the network as a testnet and do not show a fiat value for MRSN.
- Calls to `0x0000000000000000000000000000000000000100` (order book) and `0x0000000000000000000000000000000000000400` (staking) are native precompiles. A refused call reverts with a readable reason your wallet can show, except a refused `withdrawCollateral`, `withdrawTokenCollateral` or `liquidate`: those succeed and return `false`, and nothing moves ([details](/developers/rpc/errors/#order-book-mersennet_orders_)).
- For batched balance reads use Multicall3, listed in [Deployed Contracts](/resources/contracts/).

## Custody, payments and exchanges

Deposits and withdrawals work as on any EVM chain. Credit a deposit when its block is **final**, not when it is mined:

```javascript
import { JsonRpcProvider } from 'ethers';

const provider = new JsonRpcProvider('https://rpc.mersennet.com', 131071);

// Returns the native MRSN transfers to your addresses in final blocks from..to.
export async function finalDeposits(addresses, from) {
  const mine = new Set(addresses.map((a) => a.toLowerCase()));
  const { number: to } = await provider.getBlock('finalized');
  const found = [];
  for (let n = from; n <= to; n++) {
    const block = await provider.getBlock(n, true);
    for (const tx of block.prefetchedTransactions) {
      if (!tx.to || !mine.has(tx.to.toLowerCase()) || tx.value === 0n) continue;
      const receipt = await provider.getTransactionReceipt(tx.hash);
      if (receipt?.status === 1) found.push({ hash: tx.hash, to: tx.to, value: tx.value, block: n });
    }
  }
  return { found, next: to + 1 };
}
```

- MRSN sent by a contract (an internal transfer) does not appear as a transaction to your address. Compare balances if you need to credit those.
- For ERC-20 tokens read `Transfer` events with `eth_getLogs`, up to the `finalized` block.
- If `finalized` stops advancing while `latest` moves on, pause crediting until it catches up.
- For production volumes run your own node: [Run a Node](/validators/run-a-node/).

## Market data providers

Mersennet Trade is a perpetuals exchange whose order book runs on the chain. Its public API needs no key, allows browser calls from any site, and is limited to 600 requests per minute per IP.

| Data | Endpoint |
|---|---|
| Every market in one call | `GET https://trade.mersennet.com/api/v1/tickers` |
| Order book of a market | `GET https://trade.mersennet.com/api/v1/markets/{id}/orderbook` |
| Recent trades of a market | `GET https://trade.mersennet.com/api/v1/trades/{id}` |
| Market list and tick sizes | `GET https://trade.mersennet.com/api/v1/markets` |
| Machine-readable description | `GET https://trade.mersennet.com/api/v1/openapi.json` |

Please label these figures as testnet data. An automated market maker and other bots trade on every market, so volume is not a measure of demand.

## Trading firms and bots

Orders, cancels, deposits and withdrawals are signed transactions to the order book precompile at `0x0000000000000000000000000000000000000100`, so they can be sent by any EVM signer.

1. Claim test MRSN from the faucet and deposit part of it as collateral.
2. Follow [Trade via SDK](/developers/tutorials/trade-via-sdk/) for a full round trip in TypeScript, Python or Go.
3. Subscribe to trades over WebSocket with `mersennet_subscribe` `MersennetOrdersTrades` ([topics](/developers/rpc/overview/#endpoints)). The public endpoint does not push book updates: poll `mersennet_orders_getOrderBook`, or use the `orderbook:<id>` channel of the trade feed at `wss://trade.mersennet.com/ws`.

Read prices with the market's `priceScale` (`GET /api/v1/markets`): an on-chain price is the human price times that number. A separate trading key can place and cancel orders for your account without being able to withdraw ([agent delegation](/architecture/order-book/)).

## Infrastructure and apps

- **Contracts:** Hardhat and Foundry work as they are: [Hardhat](/developers/quick-start/hardhat/), [Foundry](/developers/quick-start/foundry/).
- **SDKs:** [JavaScript](/developers/sdks/javascript/), [Python](/developers/sdks/python/) and [Go](/developers/sdks/go/).
- **AI agents:** the [agent kit](https://github.com/mersennet/agent-kit) (MIT) has an MCP server that lets an agent read the network, prepare transactions for you to sign and, if you set it up, trade with a key you give it; a one-page guide for coding agents; and a small example bot.
- **Indexers:** read blocks with `eth_getBlockByNumber` (a `newHeads` subscription is a good signal that one arrived, but its `parentHash` is not the parent's real hash, so it cannot detect a replaced block; a coming release fixes this) and treat blocks above `finalized` as replaceable.
- **Your own node:** one command on a Linux server, x86-64 or ARM64: [Run a Node](/validators/run-a-node/).

## Before you ship

- [ ] `eth_chainId` returns the chain ID in your configuration, checked at start.
- [ ] A transfer sent and received with faucet funds, seen on the explorer.
- [ ] Deposits credited from `finalized` blocks only.
- [ ] HTTP 429 answers are retried after a pause.
- [ ] The network is labelled as a testnet wherever users see it.

## Contact

Tell us what you are building, or what is missing here, on [Discord](https://discord.gg/aJSQ63PUes) or in the [Telegram group](https://t.me/Mersennet).
