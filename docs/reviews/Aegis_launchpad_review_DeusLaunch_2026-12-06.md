# Aegis launchpad review: DeusLaunch

**Contracts:** `DeusLaunchFactory` at `0xb3B575A35844CB4Ad77beB243f6daadC9Ad42e0e`, `DeusLaunchLocker` at `0x53bfca4e6900156ce2804605dad0c1431347ee06`, and the per-launch `DeusLauncherToken` (GIWA Sepolia, chain 91342). All verified. Based on the Pons Family launchpad (MIT).
**Date:** 2026-12-06 (source reviewed 2026-11-27, admin state re-checked 2026-12-06) · **Method:** manual review of verified source plus live on-chain state; Uniswap contracts diffed against the canonical repositories. Review notes, not a formal audit.
**Result:** Tier **B** · score **20/100 (low)** · flags **2** (access-control) · written on-chain with schema 6 (hand-reviewed launchpad).

## Verdict

DeusLaunch has no bonding curve and holds no buyer ETH. At launch, the whole token supply goes into a one-sided Uniswap V3 position, and the position NFT goes into a locker that **has no withdraw function and no arbitrary-call function**: launch liquidity cannot be removed by anyone, the owner included. The Uniswap V3 core used is identical to the canonical release.

The token is a plain fixed-supply ERC-20: no owner, no mint, no blacklist, no transfer tax. Launch protections (max wallet, max cumulative buy) apply only during a short window after launch, then it behaves like any ERC-20.

What keeps it at tier B rather than A is that one externally owned account (`0xb3ea…0a9a`) owns both the factory and the locker, with no timelock.

## Findings

### DL-1. One key owns the factory and the locker (medium)
The owner (`0xb3ea…0a9a`, an EOA, no pending transfer) sets the launch fee (0.0005 ETH today), the protocol fee recipient, the protocol fee share for **future** launches (capped at 50%) and fee collectors. It **cannot** touch existing tokens, their locked liquidity or the fee split already snapshotted for them. **Fix before mainnet:** move ownership to a multisig, ideally behind a timelock.

### DL-2. "LP locked" depends on the position manager (medium)
A launch's lock is only as good as its position manager. The owner can add DEX configurations for future launches; today the only one is canonical Uniswap V3. **For integrators:** treat a launch as locked only if its token's `positionManager()` is `0x7521…16c5` and `dexFactory()` is `0x151b…De6f`.

### DL-3. The creator's buy is the only one allowed in the launch block (low)
In the launch block every buy except the creator's atomic initial buy is blocked, and that initial buy is exempt from the max-wallet limit. **For integrators:** show `initialBuyAmount` from `TokenLaunched` so buyers see how much the creator took.

### DL-4. Uniswap V3 factory owner can take up to 25% of LP fees (low)
The V3 factory owner, a separate EOA, can switch on the protocol fee (up to 1/4 of swap fees). Principal is unaffected.

## Team response (2026-12-08)

DeusLaunch: moving ownership to a multisig is a priority for mainnet; on testnet they are waiting for Safe support on GIWA. Note for the team: the canonical Safe contracts (v1.3.0 and v1.4.1, factory and singletons) are already deployed on GIWA Sepolia at their standard addresses; only the Safe web app is missing.

## Why tier B

Our tiers: **A** = verified, no admin path to user funds, liquidity lock enforced in code, admin behind a multisig and timelock. **B** = the same, but the admin is a single key. DeusLaunch meets everything except the single key. Score 20 = low band.

*Aegis · aegisgiwa.com · not a formal audit; testnet state as of the review date.*
