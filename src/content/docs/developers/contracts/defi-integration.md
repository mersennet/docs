---
title: "DeFi Integration"
description: "Reference for integrating a Uniswap V2-style AMM (Mersennet Swap) on Mersennet: swaps, liquidity and price queries through a Router. The AMM router and factory are not deployed on this testnet."
---

:::caution[AMM contracts not deployed on the current testnet]
The Mersennet Swap AMM described in this guide is **not deployed on the current testnet chain** (the chain was reset for the consensus overhaul; only the [foundation contracts](/resources/contracts/) were redeployed). Trading on Mersennet happens on the native [MersennetOrders CLOB](/architecture/order-book/). This guide is kept as an integration reference for when the AMM returns.
:::

Mersennet Swap is a Uniswap V2-style AMM. This guide shows how to swap tokens, add liquidity, and query prices using a Router contract.

## Contract Addresses

For current, live addresses always check [Deployed Contracts](/resources/contracts/). The token addresses on the current chain:

| Contract | Address |
|----------|---------|
| WMRSN | `0x5bBF04528469591280D36D46209c7CCD5a68a798` |
| MockUSDC | `0xA44B23d1D0C0133dA71DeCe399d5d5aDE6DD22d1` |
| MockUSDT | `0x3923578a19d0e9B35cef08B7Eba0cb6D4B9c28F6` |
| MockDAI | `0x27942c2cEE3e0e02377d01BFE6E74cefC9a9FD45` |

## Router ABI (Key Functions)

```javascript
const ROUTER_ABI = [
  "function getAmountsOut(uint256 amountIn, address[] path) view returns (uint256[] amounts)",
  "function getAmountsIn(uint256 amountOut, address[] path) view returns (uint256[] amounts)",
  "function swapExactTokensForTokens(uint256 amountIn, uint256 amountOutMin, address[] path, address to, uint256 deadline) returns (uint256[] amounts)",
  "function swapExactMRSNForTokens(uint256 amountOutMin, address[] path, address to, uint256 deadline) payable returns (uint256[] amounts)",
  "function swapExactTokensForMRSN(uint256 amountIn, uint256 amountOutMin, address[] path, address to, uint256 deadline) returns (uint256[] amounts)",
  "function addLiquidity(address tokenA, address tokenB, uint256 amountADesired, uint256 amountBDesired, uint256 amountAMin, uint256 amountBMin, address to, uint256 deadline) returns (uint256 amountA, uint256 amountB, uint256 liquidity)",
  "function addLiquidityMRSN(address token, uint256 amountTokenDesired, uint256 amountTokenMin, uint256 amountMRSNMin, address to, uint256 deadline) payable returns (uint256 amountToken, uint256 amountMRSN, uint256 liquidity)",
  "function removeLiquidity(address tokenA, address tokenB, uint256 liquidity, uint256 amountAMin, uint256 amountBMin, address to, uint256 deadline) returns (uint256 amountA, uint256 amountB)",
  "function removeLiquidityMRSN(address token, uint256 liquidity, uint256 amountTokenMin, uint256 amountMRSNMin, address to, uint256 deadline) returns (uint256 amountToken, uint256 amountMRSN)",
  "function factory() view returns (address)",
  "function WMRSN() view returns (address)",
];
```

## Query Prices

Get the expected output amount for a swap (without executing):

```javascript
const { ethers } = require("ethers");

const RPC_URL = "https://rpc.mersennet.com";
const CHAIN_ID = 131071;
// Placeholder: no contract deployed at this address on the current testnet; see the caution above
const ROUTER = "0x9f337f433e71ce969b991511f1dcd3d0622116bb";
const WMRSN = "0x5bBF04528469591280D36D46209c7CCD5a68a798";
const MOCK_USDC = "0xA44B23d1D0C0133dA71DeCe399d5d5aDE6DD22d1";

const provider = new ethers.JsonRpcProvider(RPC_URL, CHAIN_ID);
const router = new ethers.Contract(ROUTER, ROUTER_ABI, provider);

// How much USDC for 1 MRSN? (path: WMRSN -> USDC)
const amountIn = ethers.parseEther("1");
const path = [WMRSN, MOCK_USDC];
const amounts = await router.getAmountsOut(amountIn, path);
console.log("1 MRSN -> USDC:", ethers.formatUnits(amounts[1], 6));

// How much MRSN for 100 USDC? (path: USDC -> WMRSN)
const amountOut = ethers.parseUnits("100", 6);
const pathReverse = [MOCK_USDC, WMRSN];
const amountsIn = await router.getAmountsIn(amountOut, pathReverse);
console.log("100 USDC needs MRSN:", ethers.formatEther(amountsIn[0]));
```

## Swap Tokens

### Token → Token (e.g., USDC → USDT)

```javascript
const { ethers } = require("ethers");

const provider = new ethers.JsonRpcProvider(RPC_URL, CHAIN_ID);
const wallet = new ethers.Wallet(process.env.PRIVATE_KEY, provider);
const router = new ethers.Contract(ROUTER, ROUTER_ABI, wallet);

const USDC = "0xA44B23d1D0C0133dA71DeCe399d5d5aDE6DD22d1";
const USDT = "0x3923578a19d0e9B35cef08B7Eba0cb6D4B9c28F6";

const amountIn = ethers.parseUnits("10", 6); // 10 USDC
const path = [USDC, USDT];
const amounts = await router.getAmountsOut(amountIn, path);
const amountOutMin = amounts[1] * 95n / 100n; // 5% slippage

const deadline = Math.floor(Date.now() / 1000) + 60 * 20; // 20 min

// Approve router to spend USDC
const erc20 = new ethers.Contract(USDC, ["function approve(address,uint256) returns (bool)"], wallet);
await erc20.approve(ROUTER, amountIn);

const tx = await router.swapExactTokensForTokens(
  amountIn,
  amountOutMin,
  path,
  wallet.address,
  deadline
);
await tx.wait();
console.log("Swap complete");
```

### MRSN → Token (e.g., MRSN → USDC)

```javascript
const amountOutMin = 0n; // Or use getAmountsOut for a minimum
const path = [WMRSN, MOCK_USDC];
const value = ethers.parseEther("0.5"); // 0.5 MRSN
const deadline = Math.floor(Date.now() / 1000) + 60 * 20;

const tx = await router.swapExactMRSNForTokens(
  amountOutMin,
  path,
  wallet.address,
  deadline,
  { value }
);
await tx.wait();
```

### Token → MRSN (e.g., USDC → MRSN)

```javascript
const amountIn = ethers.parseUnits("50", 6); // 50 USDC
const path = [MOCK_USDC, WMRSN];
const amounts = await router.getAmountsOut(amountIn, path);
const amountOutMin = amounts[1] * 95n / 100n;

await erc20.approve(ROUTER, amountIn);

const tx = await router.swapExactTokensForMRSN(
  amountIn,
  amountOutMin,
  path,
  wallet.address,
  deadline
);
await tx.wait();
```

## Add Liquidity

### Add ERC-20 / ERC-20 (e.g., USDC/USDT)

```javascript
const amountADesired = ethers.parseUnits("100", 6); // 100 USDC
const amountBDesired = ethers.parseUnits("100", 6); // 100 USDT
const amountAMin = amountADesired * 95n / 100n;
const amountBMin = amountBDesired * 95n / 100n;
const deadline = Math.floor(Date.now() / 1000) + 60 * 20;

const ERC20_ABI = ["function approve(address,uint256) returns (bool)"];
const erc20A = new ethers.Contract(USDC, ERC20_ABI, wallet);
const erc20B = new ethers.Contract(USDT, ERC20_ABI, wallet);
await erc20A.approve(ROUTER, amountADesired);
await erc20B.approve(ROUTER, amountBDesired);

const tx = await router.addLiquidity(
  USDC,
  USDT,
  amountADesired,
  amountBDesired,
  amountAMin,
  amountBMin,
  wallet.address,
  deadline
);
await tx.wait();
```

### Add MRSN / Token (e.g., MRSN/USDC)

```javascript
const amountTokenDesired = ethers.parseUnits("100", 6);
const amountTokenMin = amountTokenDesired * 95n / 100n;
const amountMRSNMin = ethers.parseEther("0.5");
const deadline = Math.floor(Date.now() / 1000) + 60 * 20;

await erc20.approve(ROUTER, amountTokenDesired);

const tx = await router.addLiquidityMRSN(
  MOCK_USDC,
  amountTokenDesired,
  amountTokenMin,
  amountMRSNMin,
  wallet.address,
  deadline,
  { value: ethers.parseEther("1") } // MRSN sent as msg.value
);
await tx.wait();
```

## Remove Liquidity

```javascript
// `factory` is the Factory contract from the section below; `deadline` as above.
const deadline = Math.floor(Date.now() / 1000) + 60 * 20;
const pairAddress = await factory.getPair(USDC, USDT);
const lpToken = new ethers.Contract(pairAddress, ["function approve(address,uint256) returns (bool)"], wallet);

const liquidity = ethers.parseEther("1"); // Amount of LP tokens
await lpToken.approve(ROUTER, liquidity);

const tx = await router.removeLiquidity(
  USDC,
  USDT,
  liquidity,
  0n,
  0n,
  wallet.address,
  deadline
);
await tx.wait();
```

## Factory: Get Pair Address

```javascript
const FACTORY_ABI = ["function getPair(address, address) view returns (address)"];
const factory = new ethers.Contract(
  // Placeholder: no contract deployed at this address on the current testnet; see the caution above
  "0x63f7a64db6d2b965189b8b48b7435668021f6b17",
  FACTORY_ABI,
  provider
);

const pair = await factory.getPair(WMRSN, MOCK_USDC);
console.log("WMRSN/USDC pair:", pair);
```

## Pair: Get Reserves

```javascript
const PAIR_ABI = [
  "function getReserves() view returns (uint112 reserve0, uint112 reserve1, uint32 blockTimestampLast)",
  "function token0() view returns (address)",
  "function token1() view returns (address)",
];

const pair = new ethers.Contract(pairAddress, PAIR_ABI, provider);
const [reserve0, reserve1] = await pair.getReserves();
const token0 = await pair.token0();
const token1 = await pair.token1();

console.log("Reserves:", reserve0.toString(), reserve1.toString());
```
