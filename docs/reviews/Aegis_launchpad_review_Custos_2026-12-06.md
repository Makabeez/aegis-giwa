# Aegis launchpad review: Custos

**Contract:** `CustosRealityLaunchpad` at `0x61Ce8427cFC9947dAe0eBc84E367d6e666f90285` (GIWA Sepolia, chain 91342), verified source, Solidity 0.8.30, single file (launchpad + `RealityToken`).
**Date:** 2026-12-06 · **Method:** manual review of the verified source plus live on-chain state. Review notes, not a formal audit.
**Result:** Tier **A** · score **10/100 (low)** · flags **0** · written on-chain with schema 6 (hand-reviewed launchpad).

## Verdict

Custos is the simplest launchpad design on GIWA, and that works in its favour. There is **no owner, no admin function, no fee, no withdrawal path and no upgrade**: once deployed, nobody can change the rules or touch the ETH. Each launch is a permanent constant-product curve against a virtual ETH reserve, and sells can only pay out ETH that the same launch actually raised.

Our automated scan had scored this contract 70 (73 on a fresh rescan). Two of its findings were wrong, and this hand review replaces that score:

- "Inverted AMM formula in `quoteFor()`": not the case. `quoteFor` returns `amountIn × tokenReserve / (quoteReserve + amountIn)` and `quoteSell` returns `amountIn × quoteReserve / (tokenReserve + amountIn)`. Both are the standard constant-product output formula.
- "`sell()` checks `out <= raised` instead of `quoteReserve`": checking `raised` is correct. `quoteReserve` includes the virtual reserve, which is not real ETH. Bounding each sell by the launch's own `raised` is what keeps launches isolated from each other.

## How it works

- `createLaunch` deploys a fixed-supply `RealityToken`: no owner, no mint, no blacklist, no transfer tax. The **entire supply stays in the launchpad**; the creator receives nothing.
- The creator picks the virtual ETH reserve (1e12 to 1e24 wei), which sets the starting price. Markets are permanent: no start or end time, no graduation.
- `buy` and `sell` use a reentrancy lock, update state before paying out, and only pay ETH to the seller.
- The contract has no `receive` or `fallback`, so plain ETH transfers to it revert.

**Solvency at review time:** 6,606 launches, 260 of them holding ETH. The sum of every launch's `raised` is 19.0925 ETH, and the contract holds exactly 19.0925 ETH: every ETH buyers put in is still there and backed launch by launch. The largest single launch holds 6.71 ETH.

## Findings

### L1. A creator can buy the first block of supply in the same transaction (low)
`createLaunch` and `buy` are separate calls, but nothing stops a creator's contract from calling both in one transaction. With a small virtual reserve, the first buy takes a large share of the supply at the lowest price. That is not a contract bug, but buyers should check holder concentration. **Terminal suggestion:** show the top holder's share next to new Custos launches.

### L2. `buy` has no deadline (low)
`sell` takes a deadline, `buy` only takes `minOut`. A buy transaction left pending fills later at whatever price still meets `minOut`. Wallets that set a tight `minOut` are protected.

### I1. Tokens trade only on the Custos curve (info)
There is no graduation to a DEX. That is a stated design choice ("permanent market"), but users should know there is no other exit than selling back to the curve.

### I2. "Curated" is always false on-chain (info)
`curated` is hard-coded to `false`; the contract comments say certification is a separate, off-chain claim. Nothing on-chain backs a "curated" label shown elsewhere.

### I3. Token metadata is unchecked (info)
Name, symbol and metadata URI are free text, so a launch can copy another project's name. The token address is the only reliable identifier.

## Why tier A

Our tiers: **A** = verified, no admin path to user funds, liquidity rules enforced in code, no single key that can change them. Custos has no admin key at all, which meets the bar outright. The score of 10 reflects the low-severity items above.

*Aegis · aegisgiwa.com · not a formal audit; testnet state as of the review date.*
