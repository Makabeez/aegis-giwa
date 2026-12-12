# Aegis launchpad review: Gamapad

**Contracts:** `LaunchFactory` at `0xa06afA279a704960e7bFc17d5113a2283dD4E7d4`, with `FeePolicy` `0x5E84dD21CB0db9bf60264c3aa546223F8C69Cccf`, `FeeVault` `0x73Ca49192e3F3dA74525B9Fa6Edf298BA0fB51F3`, executor `0x4C2E849a7227dA2eFe36D9864174Edc7302d6f7d`, hook `0x1E90eC46D6EA54B8077F09a93A11685C4d7A6acc` and a Uniswap v4 PoolManager (GIWA Sepolia, chain 91342). All verified.
**Date:** 2026-12-06 (source reviewed 2026-11-27, live state re-checked 2026-12-06) · **Method:** manual review of verified source plus live on-chain state; v4-core diffed against the canonical 1.0.1 release. Review notes, not a formal audit.
**Result:** Tier **B** · score **18/100 (low)** · flags **2** (access-control) · written on-chain with schema 6 (hand-reviewed launchpad).

## Verdict

Gamapad is the strongest bonding-curve design we have reviewed on GIWA. Curve ETH can only leave through sells, or through graduation to an executor that has no admin. Pool initialisation and the single liquidity add are restricted to the executor and the locker, and removing liquidity reverts, so **graduated liquidity is locked permanently, in code**. The v4 core is identical to the canonical 1.0.1 release.

Fee powers are capped and timelocked: the base fee is 1% today with a hard cap of 2%, the launch fee is 0.0005 ETH with a cap of 0.01 ETH, and admin or treasury changes wait 24 hours (`DELAY` = 86,400 s). Nothing is pending today.

**Solvency at review time:** 4,006 launches. The fee vault owes 6.6231 ETH and holds exactly 6.6231 ETH.

## Findings

### GP-1. One key is admin, treasury and PoolManager owner (medium)
`0x74E5…A058` (an EOA) is the fee policy admin, the treasury and the vault binder, and owns the v4 PoolManager. Its powers are bounded and delayed, but it is still a single key. **Fix before mainnet:** a multisig as admin.

### GP-2. The PoolManager owner can switch on a v4 protocol fee (low)
Up to 0.1%. If set, swaps through routers that don't expect it revert until clients update: trading is disrupted, no funds are lost. No such fee is set today.

### GP-3. After graduation, swaps need a router that settles the hook fee (info)
Graduated pools charge the hook fee via `collectFee()`. Generic v4 routers revert. **For integrators:** route through Gamapad's router or settle the hook fee yourself.

### GP-4. The admin can pause new launches (info)
`launchesPaused` stops new launches only. Trading, sells and graduation of existing launches are not pausable.

## Why tier B

Our tiers: **A** = verified, no admin path to user funds, liquidity lock enforced in code, admin behind a multisig and timelock. **B** = the same, but the admin is a single key. Gamapad has the timelock, but not the multisig. Score 18 = low band.

*Aegis · aegisgiwa.com · not a formal audit; testnet state as of the review date.*
