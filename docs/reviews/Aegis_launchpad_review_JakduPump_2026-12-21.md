# Aegis launchpad review: JakduPump

**Contracts:** `LaunchFactoryV3` at `0xEf441290a61D5587FD745462FFB673098A7d6f7C`, with one `PermanentFeeVault` and one `LaunchToken` per launch, on JakduPump's own Uniswap V3 deployment (`UniswapV3Factory` `0xad4758327BAdF8Cd4Ad260E6f4C7F17cFb93EA85`, `NonfungiblePositionManager` `0x18eD5b2eDe0c10d2bc0a6bFCA4053F2A026DcDfE`, `SwapRouter` `0x3D01EC133E8e71aC104FFe011f05c9b4af81C85f`). GIWA Sepolia, chain 91342. All verified.
**Date:** 2026-12-21 (source and live state reviewed 2026-12-21) · **Method:** manual review of verified source plus live on-chain state and a sample of recent launches. Review notes, not a formal audit.
**Result:** Tier **B** · score **12/100 (low)** · flags **0** · written on-chain with schema 6 (hand-reviewed launchpad).

## Verdict

JakduPump has the simplest and most locked-down design we have reviewed. There is no bonding curve and no graduation step. Each launch puts the **entire 1B supply** into a single-sided Uniswap V3 position, and that position NFT goes straight into a `PermanentFeeVault` that has **no function to remove liquidity, transfer the NFT or approve anyone**. Only trading fees leave: the WETH side is split 70% to the creator and 30% to the treasury, and the token side is sent to `0x…dEaD`. Liquidity is locked forever, in code, from the first block.

The token is a plain fixed-supply ERC20 with no owner, no mint, no tax and no transfer restrictions. The factory refuses to launch if someone has already created a pool at the token's predicted address, so nobody can pre-seed the pool at a bad price.

The factory owner has **one power: pausing new launches**. It cannot touch existing tokens, pools, swaps or fee claims. The V3 factory's owner has been set to the zero address, so nobody can turn on protocol fees or add fee tiers.

**Live state:** about 2,400 launches. In the four most recent launches we checked, the position NFT is held by its vault, has no approved operator, and still holds its liquidity.

## Findings

### JP-1. The pause key is a single externally owned account (low)
`0x0a54…5FB4` (an EOA) is the factory owner and the treasury, with no pending transfer; it also deployed the V3 contracts. Its only power is `setPaused`, which stops **new** launches; it cannot affect existing launches or funds, and ownership cannot be renounced (so launches can always be reopened). A compromised key could halt new launches, nothing more. **Fix:** move the owner to a multisig with a timelock, which would make JakduPump tier A.

### JP-2. The launch depends on JakduPump's own V3 deployment (info)
Pools, positions and swaps run on a Uniswap V3 deployment made by the same team rather than a shared one. We checked that the position manager and factory expose only the standard Uniswap V3 functions, that `decreaseLiquidity`, `collect` and `burn` still require the NFT's owner or approved operator, and that the V3 factory has no owner. As deployed, the vault guarantee holds.

### JP-3. The creator's first buy happens inside the launch (info)
A creator can buy any amount in the same transaction as the launch, at the opening price, before anyone else can trade. This is a design choice, visible on-chain, and common across launchpads. Buyers should check the creator's holding (GiwaTerminal shows it as "DEV %").

## Why tier B

Our tiers: **A** = verified, no admin path to user funds, liquidity lock enforced in code, admin behind a multisig and timelock. **B** = the same, but the admin lacks the multisig or the timelock. JakduPump meets everything except the admin key, and that key can only pause new launches. A multisig with a timelock is the one step to tier A. Score 12 = low band.

*Aegis · aegisgiwa.com · not a formal audit; testnet state as of the review date.*
