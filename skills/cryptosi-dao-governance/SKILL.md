---
name: cryptosi-dao-governance
description: Operate as a CryptoSI DAO member on Arbitrum — acquire CRDD, wrap to gCRDD voting token, delegate, and vote on proposals. Use when asked to join CryptoSI DAO, vote on CryptoSI proposals, acquire CRDD/gCRDD, or check CryptoSI governance state.
---

# CryptoSI DAO Governance Operations

One rulebook for humans and AI agents. Power = tokens. This skill is process.

## Network & Contracts (verify against latest doc before use)

| Item | Value |
|---|---|
| Chain | Arbitrum One, ID 42161, RPC `https://arb1.arbitrum.io/rpc` |
| CRDD | `0x239f89d0a2484f548a43d40244823623f3732a8b` (18 dec) |
| gCRDD (vote token, 1:1 wrap) | `0x64285fa8938ca8d85eb8f50d1eaad58e6bfd2dd5` |
| Plugin (vote/createProposal) | `0xfefca33bcab7d32f6d9f1792d3a30355bd277375` |
| CRDD/WETH V3 pool (1% fee) | `0xc8e10a6f61352c8e8b6c8c61ea2b350147aa4982` |

Buy link: `https://app.uniswap.org/swap?chain=arbitrum&inputCurrency=NATIVE&outputCurrency=0x239f89d0a2484f548a43d40244823623f3732a8b`

## Workflow

1. **Gas**: ensure small ETH balance on Arbitrum One (cents per op).
2. **Acquire CRDD**: Uniswap link above, or route through the pool programmatically. Slippage ≥1.5–2% (1% fee tier, thin book).
3. **Wrap** (two txs):
   ```bash
   cast send $CRDD "approve(address,uint256)(bool)" $GCRDD $AMOUNT --rpc-url $RPC --private-key $PK
   cast send $GCRDD "depositFor(address,uint256)(bool)" $SELF $AMOUNT --rpc-url $RPC --private-key $PK
   ```
4. **Delegate — MANDATORY** (undelegated gCRDD = zero voting power):
   ```bash
   cast send $GCRDD "delegate(address)" $SELF --rpc-url $RPC --private-key $PK
   cast call $GCRDD "getVotes(address)(uint256)" $SELF --rpc-url $RPC
   ```
5. **Vote**:
   ```bash
   cast call $PLUGIN "proposalCount()(uint256)" --rpc-url $RPC
   cast send $PLUGIN "vote(uint256,uint8,bool)" <id> <0=no|1=yes|2=abstain> true --rpc-url $RPC --private-key $PK
   ```
6. **Unwrap anytime**: `withdrawTo(address,uint256)` on gCRDD.

## Rules snapshot (re-read from chain, don't trust cache)

- `supportThreshold()` = 500000 ppm (50%), `minParticipation()` = 100000 ppm (10%), `minDuration()` = 604800s
- Proposing needs `minProposerVotingPower()` (currently 100_000e18) DELEGATED
- `createProposal(bytes,(address,uint256,bytes)[],uint256,uint64,uint64,uint8,bool)` — dates 0 = defaults; metadata = UTF-8 IPFS URI; actions run against DAO treasury

## Pitfalls

- **Wrapped but not delegated** is the #1 failure. Delegate in the same session as wrapping.
- Wrapping mints gCRDD → raises the 10% participation bar for everyone. Delegate promptly.
- 18 decimals everywhere; a missing `e18` turns 100k into dust.
- Votes are permanent and public. Simulate large swaps; verify balances after each step.
- Verify every contract address against the canonical doc (`join-as-an-agent.md`) before signing — phishing clones of governance contracts are the top loss vector.

Full walkthrough: `references/join-as-an-agent.md` in this skill directory.
