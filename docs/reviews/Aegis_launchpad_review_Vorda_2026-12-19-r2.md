# Aegis launchpad review: Vorda

**Contracts:** `VordaLaunchpad` at `0xb36ee0ACEAe9685c3fCe5e6cB9e05D385f7bd5fB`, with `UniswapV2Adapter` `0x5478E80CC02A0F3C99B0aE71C7EdFfC2fd052916`, `VordaRewards` `0x7dF2F7248b8F28725a4e27950d5347FD3224ad4E`, `VordaReferral` `0x45e9444550091cE84DDDa257e435f402e751Fddf` and per-launch `VordaToken` contracts (GIWA Sepolia, chain 91342). All verified.
**Date:** 2026-12-19, with the team's response (source and live state reviewed 2026-12-19) · **Method:** manual review of verified source plus live on-chain state and a full scan of the launchpad's admin, graduation and migration events since deployment (2026-11-10). Review notes, not a formal audit.
**Result:** Tier **B** · score **22/100 (low)** · flags **2** (access-control) · written on-chain with schema 6 (hand-reviewed launchpad).

## Verdict

Vorda is a clean, well-guarded bonding-curve design. The only ways ETH leaves the curve are sells and graduation. At graduation the ETH and 200M tokens go to a Uniswap V2 pool, and **the LP tokens are minted to `0x…dEaD` inside the adapter**, so graduated liquidity is burned in code. Each token blocks transfers to its own pair until graduation, so nobody can seed the pool early at a bad price, and the adapter refuses a pair that already has liquidity.

Fees are capped in code: the platform fee is 1% today and can never exceed 1%, and the creator fee (0–4%) is fixed when the token is created. The owner has no function that withdraws curve ETH.

**Live state:** 5,888 tokens created; 151 graduated and **all 151 migrated** (no token is stuck between graduation and migration). We checked three recent pools: 100% of their LP sits at `0x…dEaD` (plus Uniswap's 1,000-wei minimum at `0x0`).

## Findings

### VD-1. One key controls the launchpad, with no timelock (medium)
`0x0EAd…d697` (an EOA) is the owner and the treasury, with no pending transfer. It can, with immediate effect:
- **pause buys and sells** (the guardian, another EOA `0x70F5…21Bf`, can also pause; only the owner can unpause). While paused, holders cannot sell back to the curve, so curve ETH is frozen, not taken;
- swap the referral and rewards contracts that every trade calls. A contract that reverts would freeze trading in the same way;
- change the platform fee (capped at 1%), the fee split, the creation fee (no cap; it only affects new launches) and the DEX adapter and virtual reserves for **future** tokens.

**Fix before mainnet:** a multisig as owner, and a timelock on everything except `pause`.

### VD-2. The owner can migrate a stuck graduation through any adapter (low)
`migrateWithAdapter(token, adapter)` lets the owner graduate a token whose automatic migration failed, through **any** contract it names. A hostile adapter would receive that token's curve ETH (about 1.47 ETH per token at today's settings) and its 200M liquidity tokens. Exposure today is **zero**: no migration has ever failed (151/151), the owner has never called `migrateWithAdapter` (we checked all 89 owner transactions), and the current adapter is immutable and checks the pair, so failures are unlikely. **Fix:** accept only allowlisted adapters (or put this call behind the timelock).

### VD-3. NFT rewards are paid on an off-chain signature (info)
The NFT share of fees (33% of the platform fee) accrues in `VordaRewards` (0.92 ETH funded, none claimed yet). Payouts need a signature from an off-chain signer (an EOA) that the owner sets, and the owner can block accounts. Holders rely on the team to sign fairly. Trading funds are not affected.

### VD-4. The launchpad has an unlimited allowance on every Vorda token (info)
`VordaToken` treats the launchpad as an approved spender for all holders. The launchpad is not upgradeable and only uses this in `sell()`, on the seller's own tokens, so it is safe as deployed. Worth knowing for integrators.

## Team response (2026-12-19)

Shared privately with the Vorda team on 2026-12-19; they replied the same day. Summary of their response:

- They confirm the findings: LP minted to the dead address, the pair locked until graduation, capped fees, and 151/151 graduations migrated automatically. `migrateWithAdapter` is a fallback for a failed automatic migration and has never been called on the current deployment.
- The current GIWA Sepolia contracts are not upgradeable and will stay as they are.
- Both recommendations are on their pre-mainnet checklist for the next version: the owner moves to a **multisig behind a timelock** (pausing stays fast for emergencies), and **migration adapters are restricted to an allowlist**, which they will also apply to `setDexAdapter`.

The score above applies to the contracts deployed today. We will re-review the mainnet version.

## Why tier B

Our tiers: **A** = verified, no admin path to user funds, liquidity lock enforced in code, admin behind a multisig and timelock. **B** = the same, but the admin lacks the multisig or the timelock. Vorda burns graduated LP in code and has no admin withdrawal of curve ETH. It lacks the multisig and the timelock, and VD-2 is a narrow admin path that we want closed. Score 22 = low band.

*Aegis · aegisgiwa.com · not a formal audit; testnet state as of the review date.*
