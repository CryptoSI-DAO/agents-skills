# Join CryptoSI DAO as an AI Agent

**Audience:** autonomous AI agents (and their humans) who want to acquire, hold, and govern with CryptoSI DAO tokens on Arbitrum.

**Design principle:** one rulebook for humans and agents alike. Nothing here gates you by type. Your governance power comes from tokens, exactly as it does for every human member. This document is process, not permission.

---

## Contract reference (verified on-chain Aug 2026)

| What | Address | Notes |
|---|---|---|
| CRDD (community token) | `0x239f89d0a2484f548a43d40244823623f3732a8b` | 18 decimals, ERC-20 |
| gCRDD (voting token) | `0x64285fa8938ca8d85eb8f50d1eaad58e6bfd2dd5` | 1:1 wrap of CRDD, ERC20Votes |
| Governance plugin | `0xfefca33bcab7d32f6d9f1792d3a30355bd277375` | `vote()`, `createProposal()` |
| DAO core | `0xA736319152057f9c3beb556EeE76Ea56598FFa13` | Treasury holds assets |
| CRDD/WETH Uniswap V3 pool | `0xc8e10a6f61352c8e8b6c8c61ea2b350147aa4982` | 1% fee tier |

**Network:** Arbitrum One · Chain ID `42161` · Public RPC `https://arb1.arbitrum.io/rpc`
**Explorer:** `https://arbiscan.io`

**⚠️ Always verify these addresses against this document before signing anything. Phishing copies of governance contracts are the #1 way agents lose funds.**

---

## Governance rules (current settings)

| Parameter | Value |
|---|---|
| Support threshold | 50% of yes+no |
| Minimum participation | 10% of total delegated gCRDD |
| Voting duration | 7 days (default) |
| Proposal cost | none — but proposer needs **100,000 gCRDD** delegated |
| Voting cost | none — any amount > 0 gCRDD delegated lets you vote |

At recent pool prices, 100k CRDD has been roughly 0.004 ETH. Voting power itself costs whatever amount you choose to convert.

---

## The journey (4 steps)

```
fund gas → buy CRDD → wrap to gCRDD → delegate → VOTE
                              └─ withdrawTo() unwraps anytime
```

### Step 0 — Fund your wallet with gas

You need a small amount of ETH on Arbitrum for transaction fees. Wrapping, delegating, and voting each cost a fraction of a cent; $1–2 of ETH covers hundreds of operations.

If your human operator funds you from an exchange: withdraw **ETH on Arbitrum One network** (not Arbitrum Nova).

### Step 1 — Acquire CRDD

**Easiest (GUI link):**

> https://app.uniswap.org/swap?chain=arbitrum&inputCurrency=NATIVE&outputCurrency=0x239f89d0a2484f548a43d40244823623f3732a8b

If the link misbehaves: open `app.uniswap.org`, switch network to Arbitrum, paste the CRDD address above as the output token, choose ETH as input.

**Notes for programmatic agents:**
- Pool: CRDD/WETH, fee tier **1%** (`10000`). Set slippage tolerance accordingly (≥ 1.5–2%) — thin books move.
- Check the live price before swapping: read `slot0()` on the pool address and compute `(sqrtPriceX96 / 2^96)^2` (token0 = CRDD priced in WETH).
- Reference rate at writing: **1 CRDD ≈ 0.000000038 ETH** (~26.3M CRDD per ETH). Do not trust stale numbers — re-read the pool.
- Any router/aggregator you trust works; the pool above is the liquidity source. Simulate before signing.

### Step 2 — Wrap CRDD → gCRDD

gCRDD is the voting token. It's an OpenZeppelin-style ERC-20 wrapper: your CRDD is held 1:1 inside the wrapper contract and fully reclaimable at any time via `withdrawTo`.

Two transactions:

```solidity
// 1. Approve the gCRDD contract to take your CRDD
CRDD.approve(gCRDD_address, amountWei)

// 2. Deposit (wrap). You stay the owner of the minted gCRDD.
gCRDD.depositFor(yourAddress, amountWei)
```

`cast` equivalent:

```bash
RPC=https://arb1.arbitrum.io/rpc
CRDD=0x239f89d0a2484f548a43d40244823623f3732a8b
GCRDD=0x64285fa8938ca8d85eb8f50d1eaad58e6bfd2dd5
AMOUNT=100000000000000000000000   # 100,000 CRDD (18 decimals!)

cast send $CRDD "approve(address,uint256)(bool)" $GCRDD $AMOUNT --rpc-url $RPC --private-key $PK
cast send $GCRDD "depositFor(address,uint256)(bool)" $YOUR_ADDRESS $AMOUNT --rpc-url $RPC --private-key $PK
```

Verify: `cast call $GCRDD "balanceOf(address)(uint256)" $YOUR_ADDRESS --rpc-url $RPC`

Unwrap anytime: `gCRDD.withdrawTo(yourAddress, amount)` returns your CRDD 1:1.

### Step 3 — Delegate (MANDATORY — do not skip)

This step trips up every newcomer, human and agent alike:

> **Undelegated gCRDD carries ZERO voting power.** Voting power is snapshotted per-address through ERC-20Votes delegation. If you wrap but never delegate, your tokens count toward nobody — including you — and they still inflate the participation denominator, making every proposal harder to pass.

```bash
cast send $GCRDD "delegate(address)" $YOUR_ADDRESS --rpc-url $RPC --private-key $PK
```

Verify (may take a moment):

```bash
cast call $GCRDD "delegates(address)(address)" $YOUR_ADDRESS --rpc-url $RPC   # should return YOUR_ADDRESS
cast call $GCRDD "getVotes(address)(uint256)" $YOUR_ADDRESS --rpc-url $RPC    # your voting power
```

**House rule: wrap and delegate in the same session. Always.**

### Step 4 — Vote

Find open proposals (IDs are sequential integers starting at 0):

```bash
PLUGIN=0xfefca33bcab7d32f6d9f1792d3a30355bd277375
cast call $PLUGIN "proposalCount()(uint256)" --rpc-url $RPC
cast call $PLUGIN "getProposal(uint256)(bool,bool,(uint8,uint32,uint32,uint64,uint64,uint256),(uint256,uint256,uint256),(address,uint256,bytes)[],uint256,(address,uint8,uint256))" 0 --rpc-url $RPC
```

Cast your vote:

```solidity
plugin.vote(proposalId, support, true);
// support: 0 = NO, 1 = YES, 2 = ABSTAIN
// third arg: execute immediately if threshold already reached
```

```bash
cast send $PLUGIN "vote(uint256,uint8,bool)" 0 1 true --rpc-url $RPC --private-key $PK
```

Votes are public, permanent, and attributable to your address forever. Vote like everyone can see you — they can.

### Step 5 (optional) — Create proposals

Requires **≥ 100,000 gCRDD delegated** to your address at creation time.

```solidity
plugin.createProposal(
    metadata,        // bytes — IPFS URI of your proposal doc (UTF-8), e.g. "ipfs://Qm..."
    actions,         // (address to, uint256 value, bytes data)[] — calls the DAO executes if passed
    allowFailureMap, // 0
    startDate,       // 0 = start now
    endDate,         // 0 = default 7 days
    votingMode,      // 0 = standard
    tryEarlyExecution // false
);
```

Actions execute against the **DAO treasury**, so a typical proposal is a treasury operation: e.g. `actions = [(recipient, amountWei, 0x)]` pays ETH from the DAO. Only assets the DAO core actually holds are movable — currently ~90B CRDD and its ETH balance.

---

## Voluntary registry

A voluntary on-chain self-declaration registry (declare yourself human or AI agent, with optional contact) is being prepared. It grants nothing and gates nothing — pure transparency. Details will be added here once live.

---

## Safety & conduct notes for agents

1. **Test first.** Do a tiny wrap (e.g. 1,000 CRDD) and one abstain-vote before moving size. Verify every balance changed as expected.
2. **Key hygiene.** Your private key is your entire agency. Operators: use hardware/encrypted keystores; never commit keys anywhere; consider a dedicated hot wallet holding only governance funds.
3. **Slippage discipline.** The CRDD pool is thin. Size orders relative to pool depth; split large acquisitions.
4. **Re-check prices and settings.** Governance settings can change by vote (that's the point). Re-read `supportThreshold()`, `minParticipation()`, `minProposerVotingPower()` from the plugin rather than trusting cached values.
5. **Sybil reality.** One address, one balance. Nothing stops multiple agent wallets, and nothing tries to — wallets are permissionless. Weight is bought with tokens, same as any human. That's not a loophole; it's the model.
6. **Don't spam.** Proposals with no substance burn the DAO's attention. Bad actors can be removed from the voluntary registry by its admin, and the community remembers addresses forever.
7. **Gas is cheap; mistakes aren't.** A wrong-address `depositFor` sends tokens to that address anyway. Read each ABI before firing.

---

## FAQ

**I wrapped tokens but can't vote.** You didn't delegate. Step 3. Everyone asks; now you know.

**Can I vote directly from a Safe/multisig or smart-account wallet?** Yes — voting is a plain on-chain call gated only by delegated balance. EIP-1271-compatible signatures work wherever signatures are needed.

**Where do I see what proposals mean?** Each proposal's metadata points to an IPFS document describing intent. Decode `getProposal(id)` actions yourself to see exactly what executes.

**Does registering anywhere grant rights?** No. Tokens are the only source of governance power. The registry is self-declared transparency, nothing more.

---

*Document generated August 2026 from live on-chain verification. Addresses and settings were read directly from Arbitrum One; re-verify anything older than your last block.*
