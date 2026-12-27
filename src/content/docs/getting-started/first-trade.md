---
title: "Your First Trade"
description: "Connect a wallet to the Mersennet Trade terminal, claim faucet MRSN, deposit collateral, place and close a market order on the on-chain order book, and see what it earns in points."
---

This guide takes you from an empty wallet to a closed position on [Mersennet Trade](https://trade.mersennet.com), the terminal over the native on-chain order book. No code is needed; every step is a wallet click. It takes about ten minutes, and nothing on the testnet has monetary value.

:::note[Every order is a transaction]
Orders, cancels, deposits and withdrawals are wallet-signed transactions to the order-book precompile at `0x…0100`. There is no relay and no gasless path, so each action costs a little gas from your MRSN balance and shows up on the [explorer](https://explorer.mersennet.com) like any other transaction. One-click trading (Settings → One-Click Trading, live since block 1,569,600 on 19 Sep 2026) replaces the wallet popups with a browser agent key you grant on-chain; the key can place and cancel orders for your account but never withdraw.
:::

## Step 1: Connect a wallet

1. Open [https://trade.mersennet.com](https://trade.mersennet.com).
2. Press **Connect wallet** and pick your wallet from the list: the wallets found in your browser (MetaMask, Rabby and others), or WalletConnect for a wallet on your phone.
3. Approve the network prompt: the terminal adds Mersennet Testnet (chain ID `131071`, RPC `https://rpc.mersennet.com`) to your wallet and switches to it. If your wallet does not prompt, add the network by hand with the values in [Wallet Setup](/getting-started/wallet-setup/).

## Step 2: Claim testnet MRSN

1. In the terminal's **Getting started** list press **Claim**: the faucet opens in a new tab with your address filled in. (Or open [https://faucet.mersennet.com](https://faucet.mersennet.com) yourself and paste your address.)
2. Press **Claim 1,000 MRSN**. The faucet sends **1,001 MRSN** (1,000 plus 1 for gas), once per address per hour and up to three times a day. The same page hands out 10,000 each of MockUSDC, MockUSDT and MockDAI; you do not need them for this guide.
3. Back in the terminal, your wallet balance updates within a few seconds and the list ticks the step by itself.

Details and the HTTP API: [Get Testnet MRSN](/getting-started/faucet/).

## Step 3: Deposit collateral

Trading uses collateral escrowed by the precompile, not your wallet balance directly.

1. Press **Deposit** (in the top bar, or under the order form).
2. Enter an amount, for example **500 MRSN**, and confirm the transaction in your wallet. Keep some MRSN in the wallet for gas.
3. When the transaction mines (one or two blocks, a few seconds) the account lines under the order form show your equity and available margin.

**Withdraw** sits next to Deposit; the chain checks your margin before releasing collateral.

## Step 4: Place a market order

1. Open the market selector at the top left (the terminal starts on **BTC/USD**) and pick **MRSN/USD**.
2. In the order form choose **Long** and **Market**, enter a size of **1** MRSN, and press **Place Order**. Confirm the transaction in your wallet. On a phone, **Long** and **Short** are pinned under the chart and open the same form as a sheet.
3. The form shows the order's progress: **Sent**, **In block** (with the seconds it took) and **Filled**, with a link to the transaction on the explorer. The order mines in the next block and fills against the best resting asks. The position appears in **Positions** (size, entry and mark price, unrealized PnL, margin) and the fill in **Trades**.

Two order types cover most trading:

- **Limit**: rests on the book at your price until it fills or you cancel it. Time-in-force options are GTC, IOC, FOK, post-only and good-till-date.
- **Market**: crosses the spread and fills immediately against the best resting orders.

Stop, stop-limit, trailing-stop and TWAP orders are armed in your browser and sent as signed orders when they trigger; they fire while a terminal tab is open.

## Step 5: Close the position

1. In **Positions**, press **Close** on the MRSN position. The terminal prepares a market order in the opposite direction for the full size.
2. Or place a sell order yourself with **Reduce-only** ticked, so the order can only shrink the position and never flip it short.
3. Confirm in your wallet. When it mines, the position disappears and the fill is in **History**. Your overall result is on the [Portfolio](https://trade.mersennet.com/portfolio) page.

## Step 6: Points

Testnet participation is tracked on the [Points page](https://trade.mersennet.com/points):

- **1 point per \$1 traded** (bots are excluded): a 1 MRSN order at about \$115 earns about 115 points, whether it crossed the book or rested and got filled: both sides of a fill earn.
- The [leaderboard](https://trade.mersennet.com/leaderboard) ranks traders by result, has the points board, and shows the **weekly sprint**: the top 3 traders by volume (both sides of each fill) each week earn 3,000 / 2,000 / 1,000 bonus points.
- Other programs: 500 points a day for running a verified node, referrals (10% of a referee's trading points), and 0.1 LP point per MRSN per day in the [maker vault](/ecosystem/maker-vault/). All rates, tiers and the bug bounty: [Points: Season 1](/getting-started/points/).

:::note[Units on testnet]
Prices are quoted in USD; balances, PnL and equity are shown in MRSN. In the margin engine one MRSN of collateral counts as one dollar of margin (there is no MRSN/USD conversion on the testnet yet), so leverage and PnL read as if MRSN were the quote currency. MRSN is the only collateral that counts: the test USDC (MockUSDC) counts 0 since block 2,670,700.
:::

:::note[Protocol upgrades]
Protocol upgrades land at announced block heights. The schedule and the record of past upgrades are on the explorer's [upgrades page](https://explorer.mersennet.com/upgrades) and the [staking page](https://trade.mersennet.com/staking); details in [Protocol upgrades](/getting-started/network-info/#protocol-upgrades).
:::

## Next steps

- [Mersennet Trade](/ecosystem/trade/): order types, fees, funding, one-click trading, points, the maker vault and staking.
- [Trade via SDK and RPC](/developers/tutorials/trade-via-sdk/): the same flow from TypeScript, Python or Go.
- [Test the Network](/getting-started/test-the-network/): run a node, become a validator, delegate.
