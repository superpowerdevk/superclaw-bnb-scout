# SuperClaw BNB Meme Scout

The canonical SuperClaw skill for surfacing real alpha on BNB Chain memes — not just trending tokens.

## What it does

Scans top trending BSC meme tokens via DexScreener, filters out wash-traded micro-caps, rugpulls, and risky contracts using on-chain holder, ownership, and concentration analysis. Surfaces only candidates with confirmed accumulation patterns. Output is a mobile-optimized brief with tier ranking, risk flags, and cross-token bot-cluster detection.

**The difference from naive trending-token tools:**
- Filters out wash-trading and rugpull-pattern contracts *before* surfacing
- Detects coordinated wallet clusters and deployer farms across trending tokens
- Honest scarcity: when no clean alpha exists, says so instead of forcing 3 picks
- Supports four.meme-only mode for launchpad-specific scans

## Quick start

After install, run:

```
Run the BNB alpha scout.
```

No setup needed. Keys live server-side in the shared SuperClaw Scout Proxy.

### Three modes

**Strict mode (default):**
```
Run the BNB alpha scout.
```
5 filters, all trending BSC memes in scope. Surfaces only genuinely clean candidates.

**Loose mode (variant):**
```
Run the BNB alpha scout in loose mode.
```
3 filters only. More candidates with elevated risk per pick.

**four.meme-only mode:**
```
Run the four.meme scout.
```
Same strict filters, but scope is limited to tokens originating on or actively trading via the four.meme launchpad.

### Optional power-user mode

If you want to use your own BscScan API key (for higher rate limits):

```
/scout setup
```

DexScreener and BSC RPC are public — no keys needed for those.

## Installation

```bash
cp -r superclaw-bnb-scout ~/.openclaw/skills/
```

Or workspace-scoped:

```bash
cp -r superclaw-bnb-scout <your-project>/skills/
```

Or ask your OpenClaw agent:

```
Install the skill from https://github.com/superpowerdevk/superclaw-bnb-scout
```

## Output format

Every scout run produces:

1. **💎 BOTTOM LINE** — one-line verdict (🎯 alpha found / 🛡️ scout shielded you from X)
2. **⏭️ Next action** — what to do next
3. **📋 SCAN SUMMARY** — what survived filters and what didn't
4. **🎯 CANDIDATES** — top picks with tier, risk flags, opportunity, entry zone
5. **⚠️ SYSTEMIC NOTE** — cross-token pattern detection (if applicable)
6. **📊 EXECUTION STATUS** — proof-of-work table

## File structure

```
superclaw-bnb-scout/
├── SKILL.md                    # Main entry point
├── README.md                   # This file
├── references/
│   ├── api-calls.md            # DexScreener + BSC RPC + BscScan endpoints
│   ├── filter-logic.md         # Filter thresholds + tier rules + BSC-specific nuances
│   ├── output-template.md      # Exact brief format with examples
│   └── setup-flow.md           # Optional /scout setup for BYOK BscScan key
└── config/
    ├── proxy.env               # SuperClaw Scout Proxy URL
    ├── keys.env                # Optional BYOK BscScan key
    └── exclusions.json         # Stablecoins/wrappers/blue-chips to filter out
```

## Customization

- **Exclusion list:** edit `config/exclusions.json` to add stablecoins, wrappers, or known scam tokens
- **Filter thresholds:** edit `references/filter-logic.md` to adjust concentration cap, holder count floor, wash signature ratios
- **Output template:** edit `references/output-template.md` to adjust visual styling (brand-critical, change cautiously)

## Brand rules

These are non-negotiable:
- Never force candidates to fill a "top 3" slot. Honest scarcity beats fake alpha.
- Always include the systemic note when cross-token patterns are detected.
- Always label loose mode and four.meme-only mode in the output so users know the scope.
- The disclaimer is exact: `Not financial advice. Execute manually. Your SuperClaw surfaces alpha — you decide.`

---

🤖 Part of the SuperClaw skills ecosystem. The agent economy. Yours starts now.
