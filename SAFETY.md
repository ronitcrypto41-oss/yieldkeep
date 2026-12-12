# YieldKeep: safety and limits

**Status: testnet demo (Base Sepolia). Unaudited. Do not use money you cannot afford to lose.**

This page is written from the vault contract code (`DAOTreasuryYieldManagerV4`, December 2026). It says what the code does, what it does not do, and what is still missing. It is not financial or legal advice.

## In one minute

- A treasury deposits USDC. The vault sends it to one yield protocol (Aave V3, through an adapter). When the treasury withdraws, it gets its USDC back plus the yield, minus the fee.
- The fee is **10% of profit only**. The deposit itself is never charged.
- **Nobody can pause withdrawals.** The owner cannot move a treasury's funds.
- It is **unaudited**. Treat it as a demo until an independent review is done.

## What the owner can and cannot do

The owner is set when the vault is deployed. For any real-money deployment it must be a multi-signature Safe. On testnet, you can check who it is by calling `owner()` on the contract.

**The owner can:**
- Pause and unpause **new deposits** only. Withdrawals keep working.
- Set the deposit cap (`0` means no cap, so the cap is a limit the owner chooses, not a fixed one).
- Change the fee wallet. This only changes who receives future fee shares.
- Transfer ownership in two steps (the new owner must accept).

**The owner cannot (there is no function for it in the code):**
- Withdraw or move a treasury's USDC or shares.
- Change the fee rate. 10% is fixed in the code.
- Change the USDC token or the yield protocol. Both are set at deployment and cannot be changed.
- Pause withdrawals.
- Create new shares.

If the owner key were stolen, the code would let the attacker pause deposits, change the cap, and redirect future fees. It would not let them take deposited funds.

## How the fee works

- 10% of each treasury's **profit only**. A treasury is measured against its own cost basis (what it deposited, plus gains that were already charged).
- A loss never creates a fee. A later recovery is not charged twice (high-water mark).
- The fee is settled on each treasury's own yearly date (365 days after its first deposit, then every 365 days) and always when that treasury withdraws.
- It is paid in vault shares moved to the fee wallet, so no USDC has to leave the yield protocol at settlement.
- Deposits never create a fee. The fee wallet itself is never charged a fee.
- Anyone can trigger a due settlement (for example, a keeper script).
- Any treasury can read its own numbers with `feeInfo(address)`: current value, cost basis, profit, fee due, what you keep, and the next settlement time.

## Limits built into the code

- One asset (USDC) and one yield protocol, fixed at deployment.
- No leverage, borrowing, swaps, or bridging inside the vault.
- A deposit cap the owner can set.
- Protection against a known share-price manipulation trick on the first deposit.
- If the yield protocol has lost everything but shares still exist, new deposits are blocked so nobody is diluted.
- Reentrancy protection on deposit, withdraw, harvest, and settle.
- Token transfers use OpenZeppelin's SafeERC20.
- Partial withdrawals round in the vault's favor, so the vault is never short.

## Risks

1. **Unaudited code.** There may be bugs. The repo has Foundry tests (including fuzz and invariant tests) and a reviewed Slither report, but none of that replaces an independent audit.
2. **Aave risk.** Smart contract risk, governance changes, market pauses, or bad debt in Aave can affect your money.
3. **Withdrawals depend on Aave liquidity.** The owner cannot pause withdrawals, but if Aave has little USDC available or pauses its USDC market, a withdrawal can fail until liquidity returns.
4. **USDC risk.** The issuer can freeze addresses, and USDC can lose its peg.
5. **Adapter risk.** The vault trusts the adapter's reported balance. The adapter is separate code. The Aave adapter is covered by fork tests only. The testnet demo uses a mock adapter. Any admin rights the adapter has must be reviewed separately.
6. **Owner key risk.** Use a multi-signature Safe and keep keys separate.
7. **Variable rates.** Aave's supply rate changes. Any yield number is an estimate, not a promise.
8. **Legal and tax treatment has not been reviewed.**

## Not done yet

- Independent security audit
- Base mainnet deployment
- Legal review
- A real treasury pilot
- Ethereum support (Base only for now)

## Check it yourself

- Code: https://github.com/ronitcrypto41-oss/yieldkeep
- Testnet vault: https://sepolia.basescan.org/address/0xC064A4E028E77803fA86125b44a4491061c131c2
- Testnet adapter: https://sepolia.basescan.org/address/0xD1F5615162594EDe5Ab79d824fE7C57729E51542
- Fee wallet (Safe): https://sepolia.basescan.org/address/0x08362158F8E4e2Df757B8818C2fa0e1410afB3fe
- On the vault's "Read contract" tab on Basescan: `owner()`, `FEE_BPS`, `depositCap`, `paused()`.
- Free read-only idle funds checker: https://yieldkeep-nine.vercel.app/report

## Report a problem

Please follow `SECURITY.md` in this repo. Private vulnerability reporting is enabled on GitHub.