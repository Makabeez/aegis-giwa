# Aegis launchpad review: Ammora (and Moralume)

**Contracts:** two deployments of `ALCSegmentedFactoryV4` on GIWA Sepolia (chain 91342), both verified, Solidity 0.8.28:
- `0x1a30507113c5F3BC1B0d740b69548B499ebF83Cf` (Ammora, ~10,200 transactions). Owner `0xB83C…16C3` (EOA), which also owns its config registry, fee vault, graduation adapter and graduated-pool fee controller.
- `0x35353a2Dab7426EcCAe6f5FB267702a542ab68fA` (used by Ammora and Moralume, ~3,600 transactions). Owner `0x13cD…c637` (EOA), same role set. Same code apart from an extra router token check.

Plus the per-launch curve (`ALCSegmentedPoolV4`), token (`ALCToken`), `FeeVault`, `AmmoraV4GraduationAdapter`, and the graduated pools (`ARLConcentratedPoolV3`, `ARLPool`) with their factories and fee controller. Ammora's other 16 listed addresses are unverified and show almost no activity, so they are out of scope.
**Date:** 2026-12-11, config survey and admin state re-checked 2026-12-21 · **Method:** manual review of verified source plus live on-chain state. Review notes, not a formal audit.
**Result:** Tier **C** · score **45/100 (medium)** · flags **10** (access-control, honeypot-rug) · written on-chain with schema 6 (hand-reviewed launchpad).

## Verdict

The engineering is careful. The token is a plain fixed-supply ERC-20 with no owner. The fee vault only credits fees that were actually deposited. Wiring of the graduation adapter is one-shot. Ownership transfers are two-step everywhere.

The problem is what the design allows **after graduation**. Each launch runs under a config, and configs are created permissionlessly. The code only guarantees that **10%** of the migrated liquidity stays locked; the rest of a creator's share is handed over unlocked. Configs that use exactly that minimum are live today: **6 of 18** on the first registry and **55 of 218** on the second (up from 40 of 186 on 2026-12-11; the newest was created on 2026-12-17) leave **90% of graduated liquidity unlocked with the creator**. On those launches, the creator can withdraw most of the pool right after graduation, taking out the ETH that buyers paid into the curve. That is why this launchpad is tier C even though no admin key can touch user funds directly.

## Findings

### AM-1. Creators can keep up to 90% of graduated liquidity unlocked (high, launch-dependent)
`MigrationLiquidity.enforceAuthoringRules` requires only `MIN_LOCKED_LIQUIDITY_BPS = 1_000` (10%) to be permanently locked or vesting with at least a one-day cliff. In `_distributeConcentrated` the creator's remainder (`liquidity − allocated`) is minted as a plain, unlocked position, and `removeLiquidity` lets its owner withdraw it at any time. Enabled configs on 2026-12-21: 61 of 232 use the 90%-unlocked split, one leaves 80% and one 50% unlocked with the creator, and the rest lock 95–100%.
**Fix:** require the creator's remainder to vest (for example, at least 6 months with a cliff), or raise the locked floor. **For the terminal:** read each launch's config (`curve.configId()` → `configRegistry.get(id).liquidityDistribution`) and show "LP locked: 10% / 100%" next to every Ammora token.

### AM-2. One key per deployment can re-price graduated pools, with 24h notice (medium)
The graduated-pool fee controller's owner can `proposeConfig` for any graduated pool and execute it after `minimumDelay` (24 hours). Fees are capped at 99%, which in practice would stop trading in that pool. The 24h timelock gives holders time to leave, but nothing caps the new fee at a reasonable level. **Fix before mainnet:** a multisig as owner and a much lower fee cap for proposed configs.

### AM-3. Single EOA owners (medium)
Each deployment is run by one EOA that owns the factory, config registry, fee vault, adapter and fee controller. Its powers: enabling or disabling configs (affects new launches only), approving launch callbacks, fee-vault operators and accruers, reward settings on graduated pools, and AM-2. **It cannot move curve ETH, launch tokens or locked liquidity.** **Fix before mainnet:** a multisig. The canonical Safe contracts are already deployed on GIWA Sepolia.

### I1. Pre-activation "AG vault" (info)
The graduated-pool factory owner can install an AG vault that is allowed to trade before a pool activates. Graduated pools activate in the same block they are created, so this cannot be used on graduated launches. It only applies to pools seeded by hand.

### I2. Not covered
The per-launch curves hold the buyers' funds individually. Unlike our other reviews, we did not sum balances across all launches here. The 16 unverified addresses in the list are out of scope.

## Team response

Shared privately with the Ammora team on 2026-12-12, with 72 hours to respond before publication, followed by a public reminder on 2026-12-19. Moralume, which launches through the same factory (`0x3535…68fA`), was sent the findings on 2026-12-19. No response from either team as of 2026-12-21.

## Why tier C

Our tiers: **A** = verified, no admin path to user funds, liquidity lock enforced in code, multisig plus timelock. **B** = the same with a single key. **C** = verified, but the design lets someone other than the buyer control the graduated liquidity. Ammora's code allows configs where the creator keeps 90% of graduated liquidity unlocked, and some live configs use it. Raising the locked floor (AM-1) would move it to tier B.

*Aegis · aegisgiwa.com · not a formal audit; testnet state as of the review date.*
