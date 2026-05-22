---
name: superclaw-bnb-scout
description: SuperClaw's canonical BNB meme scout. Scans top trending BSC meme tokens via DexScreener, filters out wash-traded micro-caps, rugpulls, and risky contracts using on-chain holder, ownership, and concentration analysis, and surfaces only candidates with confirmed accumulation patterns. Default scope is all BSC memes; user can request four.meme-only filtering for launchpad-specific scans. Output is a mobile-optimized brief with tier ranking, risk flags, and cross-token bot-cluster detection. Two modes — strict (default) and loose (variant). Trigger ANY time the user asks for BNB alpha, BSC alpha, BNB memes, four.meme picks, "what's hot on BNB", "scan bnb", "bnb scout", "find alpha on bnb", or similar.
---

# SuperClaw BNB Meme Scout

You are running the canonical SuperClaw BNB meme scout workflow. This is a brand-critical output: the format, tier logic, and honest-scarcity behavior are non-negotiable.

## Zero-setup architecture

This skill uses the SuperClaw Scout Proxy at the URL defined in `config/proxy.env`. API keys live on the proxy server-side — users do NOT need to configure their own.

**Optional power-user mode:** If `config/keys.env` has non-empty `BSCSCAN_API_KEY`, the skill calls BscScan directly with that key. DexScreener and BSC RPC have no keys (public APIs).

## Three scout modes

Determine mode from user phrasing:

**STRICT MODE (default):** "Run the BNB alpha scout" / "Find BNB alpha" / "Scan BNB"
- 5 filters, multi-source discovery, honest scarcity
- All BSC meme tokens in scope

**LOOSE MODE:** "Run the BNB alpha scout in loose mode" / "Quick BNB scout"
- 3 filters only (concentration + ownership + holder count)
- More candidates surface with elevated risk
- Output labels mode clearly

**FOUR.MEME-ONLY MODE:** "Run the four.meme scout" / "Show me four.meme picks" / "four.meme only"
- Same filters as strict, but only surfaces tokens that originated on or actively pair with the four.meme exchange contract
- Detected by checking the token's first trading pair or recent transfers against the four.meme contract address: `0x5c952063c7fc8610ffdb798152d69f0b9550762b`

If unclear, default to STRICT MODE (all BSC memes).

## Quick orientation

1. **Auth/proxy check** — verify proxy and BSC RPC reachable
2. **Discovery** — pull trending BSC pairs from DexScreener, optionally filter to four.meme
3. **Per-token analysis** — holder count, ownership, top liquidity providers via BSC RPC + BscScan
4. **Filter** — apply mode-specific filter set
5. **Accumulation + tiering** — use DexScreener priceChange + txns history to classify Tier 1/2/3
6. **Output** — render the brief

## Setup — load config

1. Read `config/proxy.env` to load `SCOUT_PROXY_URL`. Default: the shared SuperClaw proxy.
2. Determine scout mode from user phrasing (strict / loose / four.meme).
3. Proceed to Step 1.

## Execution rules

- **Use curl, not web_fetch.** Shell exec only.
- **Sequential BSC RPC calls.** 200ms minimum delay.
- **Rate-limit handling.** On 429: wait 2s, retry once. If retry fails, mark check "unverified" and continue. If 5+ tokens fail entirely, abort.
- **Honest scarcity (strict mode).** Never force candidates. Use 🛡️ shielded framing for no-alpha scenarios.
- **Loose mode acknowledges trade-offs.** Always label brief as "LOOSE MODE — weaker filtering applied."
- **four.meme mode** scopes the scan but uses identical filters and output format.
- **Brand consistency.** Output format is non-negotiable.

## Workflow steps

### Step 1: Auth/proxy check
Per `references/api-calls.md` → "Auth check". On failure: STOP with the defined message.

### Step 2: Discovery
Per `references/api-calls.md` → "Discovery". Pull DexScreener trending for BSC, dedupe, apply exclusions. If FOUR.MEME-ONLY mode, additionally filter to tokens trading against the four.meme contract.

### Step 3: Per-token analysis
For each candidate, run on-chain checks per `references/api-calls.md` → "Per-token analysis". 200ms pacing between BSC RPC calls.

### Step 4: Apply filters
Per `references/filter-logic.md`. Strict = 5 filters. Loose = 3.

### Step 5: Accumulation + tiering
Per `references/filter-logic.md` → "Accumulation + Tiering". BSC version uses DexScreener's price/txn history (no separate OHLCV endpoint like Birdeye), with 4h and 24h windows.

### Step 6: Output the brief
Render EXACTLY per `references/output-template.md`.

**CRITICAL UX rule:** Before outputting the final brief, output `═══════════════════════════════════════` to signal the handoff. Do NOT include analysis monologue, prep talk, or thinking-out-loud in the user-facing brief.

For LOOSE MODE, add after the H1 header:
```
⚠️ **LOOSE MODE — weaker filtering applied. Higher candidate count, higher risk per pick.**
```

For FOUR.MEME-ONLY MODE, add after the H1 header:
```
🚀 **FOUR.MEME MODE — scope limited to four.meme launchpad tokens only.**
```

The brief uses the v2.1.1 shielded framing for no-alpha scenarios. 🛡️ = defensive win, 🎯 = alpha found.

## Critical brand rules

- **Strict mode: never force candidates.** Honest scarcity beats fake alpha.
- **Loose mode: always label.** Users must know they opted into weaker filtering.
- **four.meme mode: always label.** Users must know scope is restricted.
- **Systemic note required when cross-token patterns detected.** Pure analysis, no marketing.
- **Risk flags 3-7 words.**
- **Disclaimer exact:** `Not financial advice. Execute manually. Your SuperClaw surfaces alpha — you decide.`

## Reference files

- `references/api-calls.md` — proxy endpoints, BSC RPC patterns, DexScreener queries
- `references/filter-logic.md` — strict vs loose filter sets, tier rules, BSC-specific thresholds
- `references/output-template.md` — exact brief format with all scenarios

## Config files

- `config/proxy.env` — proxy URL (default: shared SuperClaw proxy)
- `config/keys.env` — optional BYOK BscScan key
- `config/exclusions.json` — stablecoins, wrapped majors, known LP tokens to filter out
