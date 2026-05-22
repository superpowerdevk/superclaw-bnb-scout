# Filter Logic & Tier Rules (BNB Scout v1.1)

Filter thresholds and BSC-specific patterns. Strict / loose / four.meme-only mode logic.

## Filter sets by mode

### STRICT MODE (default, all BSC memes) — apply ALL 5 filters

Filter OUT any token where:

1. **Concentration:** Top 10 non-LP-non-burn-non-fourmeme holders > 40% of supply
2. **Open ownership:** `owner()` returns non-zero non-dead address AND contract appears to have callable mint/burn
3. **Low holders:** Fewer than 200 holders
4. **Wash signature:** 24h vol > 10x MC AND `priceChange.h24` between -5% and +5%
5. **Reverse momentum cluster:** h1 buys/sells split within 5% (e.g. 50/50) AND priceChange.h1 within ±2%

### LOOSE MODE — apply only filters 1-3

Skip 4 and 5. More candidates surface with elevated risk.

### FOUR.MEME-ONLY MODE

Different filter set — bonding-curve mechanics don't fit STRICT filter assumptions:

1. **Single-wallet wash:** `trade_count < 10` AND `buyers < 5` AND `volume_usd > $50K` → out (AMERICA250 pattern)
2. **Bot-only cluster:** ALL 10 top buyers are addresses that appear in 5+ other four.meme tokens with no sells → out (bot farm)
3. **Buyer/seller imbalance:** If `sellers == 0` AND `buyers > 50` → flag as bonding-curve normal, NOT excluded (this is expected)
4. **Below-graduation threshold:** volume_usd < $5K → out (unlikely to graduate, low-confidence pick)

four.meme tokens skip concentration / ownership / holder count filters because:
- Concentration: pre-graduation tokens have the four.meme contract as the largest holder by design
- Ownership: many four.meme tokens use a shared template with the launchpad's owner pattern
- Holder count: pre-graduation tokens often have <200 holders by definition — this is normal

## Filter rationale

### Filter 1 (Concentration) — BSC-specific exclusions

EXCLUDE from concentration calc:
- Pair address (LP)
- Burn (`...dead`, zero address)
- four.meme contract: `0x5c952063c7fc8610ffdb798152d69f0b9550762b`
- PancakeSwap MasterChef contract: `0x73feaa1eE314F8c655E354234017bE2193C9E24E`

Why: a token where LP holds 40% is fine (liquidity). A token where one EOA holds 40% is a rug waiting to happen.

### Filter 2 (Open ownership)

`owner()` returns:
- `0x0000...0000` or `0x...dead` → renounced
- Non-zero address → flag, check source for mint/burn capability
- Reverts → no owner function (safe by default)

### Filter 3 (Low holders)

< 200 = thin organic interest. Skip for four.meme pre-graduation tokens (they're new by design).

### Filter 4 (Wash signature, STRICT only)

Volume way out of proportion to market cap with no price movement = wash. Threshold 10x is conservative; high-momentum tokens can hit 3-5x organically.

### Filter 5 (Reverse momentum cluster, STRICT only)

Recent buys ≈ sells AND flat price = coordinated wash.

## Unverified data

Keep tokens with missing data. Mark which checks were unverified. Don't auto-filter on missing data.

---

## Accumulation + Tiering (Step 5)

### STRICT / LOOSE — DexScreener priceChange + volume substitute for candles

Volume rising proxy:
- `volume.h1 * 6 >= 1.2 * volume.h6` → volume rising ✅

Higher lows proxy (all four must be true):
- `priceChange.h24 > 0`
- `priceChange.h6 > 0`
- `priceChange.h1 > -3`
- `priceChange.m5 > -2`

### FOUR.MEME-ONLY — Bitquery trade activity substitutes for price action

Volume rising proxy:
- Compare recent (last 2h) trade_count vs window average. If recent count > 1.5x window average → rising.

Higher buyers proxy:
- If `buyers / sellers` ratio in 24h window > 1.2 AND total buyers > 50 → growing organic interest.

### Tier assignment

| Tier | Vol rising | Higher lows / growing buyers | Action |
|------|-----------|------------------------------|--------|
| TIER 1 | ✅ | ✅ | 🥇🥈🥉 top 3 |
| TIER 2 | ❌ | ✅ | 👀 watchlist |
| TIER 3 | ✅ | ❌ | EXCLUDE |
| TIER 3 | ❌ | ❌ | EXCLUDE |

---

## Cross-token pattern detection (Step 6)

### Shared buyer wallets (the killer feature)

Aggregate all "Buyer" addresses across all candidates' top-trader/buyer lists. Find addresses in 3+ tokens.

For each clustered wallet:
- Count tokens touched
- Total bought_usd / sold_usd across tokens
- Net deployment

Flag bot cluster if ANY:
- Single wallet in 5+ tokens with similar buy patterns
- 3+ wallets each in 3+ tokens with no sells
- A wallet has deployed >$10K across 5+ tokens with zero sells

### Single-wallet wash (four.meme specific)

If `volume_usd > $100K` AND `trade_count < 10` AND `buyers < 5`:
- 🤖 single-wallet wash — flag in risks AND exclude in four.meme mode

### Coordinated launch farm

5+ tokens with near-identical volume/trade ratios AND similar buyer/seller counts (within 10%) → flag as launch farm.

---

## Stats to compute for BOTTOM LINE

Before rendering:
- `TOTAL_DISCOVERED`
- `TIER_1_COUNT`, `TIER_2_COUNT`
- `FAILED_FILTER_COUNT`
- `BOT_WALLETS` — wallet clusters
- `BOT_TOKENS` — tokens touched by clusters
- `SINGLE_WASH_COUNT` — tokens that hit the single-wallet wash signature (four.meme mode)

These power the v2.1.1 shielded BOTTOM LINE scenarios in `output-template.md`.

## four.meme-specific scenarios

For FOUR.MEME-ONLY mode, the shielded scenarios get one additional flavor:

**G — 0/0 in four.meme mode, multiple single-wallet washes detected:**
> `🛡️ Scout caught [SINGLE_WASH_COUNT] single-wallet wash trades in the four.meme top 15 — including tokens with $X+ volume from <5 wallets. No real launches with organic momentum right now. Re-run when natural buying returns.`

This goes alongside the existing A-F scenarios from output-template.md.
