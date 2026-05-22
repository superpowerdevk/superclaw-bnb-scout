# API Calls Reference (BNB Scout v1.1)

All API call patterns for the SuperClaw BNB Meme Scout. Routes through the multi-chain SuperClaw Scout Proxy with 6 verified sources: Birdeye (Solana, not used here), Helius (Solana, not used here), DexScreener, BSC RPC, Moralis, and Bitquery.

## Proxy base URL

```bash
source config/proxy.env
# $SCOUT_PROXY_URL is now available
```

## BYOK overrides

`config/keys.env` may contain `MORALIS_API_KEY` or `BITQUERY_API_KEY`. If set, the skill bypasses the proxy for those services. DexScreener and BSC RPC are public — no keys needed.

## Critical execution notes

- Use `curl` via shell exec.
- BSC RPC: 200ms minimum between calls.
- Moralis: 200ms minimum between calls. Field names are precise — see Step 3c/d below.
- Bitquery: each query costs 2-10 points. Budget: 1000 points/month on free tier ≈ 20-50 scout runs. Cache trending list across multiple users if possible.
- **Bitquery dataset matters:** `dataset: combined` for buyer-level USD data, default (no dataset) for proper token-level aggregation. See Step 2 / Step 3 details.

---

## Auth check (Step 1)

```bash
curl -s "$SCOUT_PROXY_URL/health"
```

Verify `chains` array contains `"bsc"` AND `sources` array contains `"bitquery"`. If not, STOP with `❌ BNB Scout proxy not multi-chain ready. Retry in a few minutes.`

---

## Discovery (Step 2)

The discovery strategy depends on mode:

### STRICT / LOOSE MODE — DexScreener BSC discovery

DexScreener's `token-boosts/top/v1` endpoint often returns mostly Solana tokens. The reliable BSC discovery path is `latest/dex/search` with BSC meme keywords:

```bash
# Pull 50 candidates via keyword search (DexScreener returns mixed chains)
for term in "meme" "pepe" "dog" "cat" "floki" "shib" "bnb" "ai" "moon" "binance"; do
  curl -s "$SCOUT_PROXY_URL/dexscreener/latest/dex/search?q=$term" \
    | jq '.pairs[] | select(.chainId == "bsc")' >> /tmp/bsc-candidates.json
done
```

Dedupe by `baseToken.address`. Sort by `volume.h24` descending. Apply exclusions from `config/exclusions.json`. Take top 15.

For each candidate, capture from DexScreener response:
- `baseToken.address`, `name`, `symbol`
- `marketCap` (or `fdv` if missing)
- `volume.h24`, `volume.h6`, `volume.h1`, `volume.m5`
- `priceChange.h24`, `priceChange.h6`, `priceChange.h1`, `priceChange.m5`
- `liquidity.usd`
- `dexId` (pancakeswap, fourmeme, biswap, etc.)
- `pairAddress`
- `txns.h24.buys`, `txns.h24.sells`

### FOUR.MEME-ONLY MODE — Bitquery GraphQL discovery

four.meme exchange contract: `0x5c952063c7fc8610ffdb798152d69f0b9550762b`

Use this verified query (do NOT use `dataset: combined` for this — aggregation breaks):

```bash
SINCE=$(date -u -v-24H +"%Y-%m-%dT%H:%M:%SZ")  # 24h ago, macOS syntax
# Linux: SINCE=$(date -u -d "24 hours ago" +"%Y-%m-%dT%H:%M:%SZ")

curl -s -X POST "$SCOUT_PROXY_URL/bitquery" \
  -H "Content-Type: application/json" \
  -d "$(cat <<JSON
{
  "query": "query { EVM(network: bsc) { DEXTradeByTokens(limit: {count: 15}, orderBy: {descendingByField: \"volume_usd\"}, where: {Trade: {Dex: {SmartContract: {is: \"0x5c952063c7fc8610ffdb798152d69f0b9550762b\"}}}, Block: {Time: {since: \"$SINCE\"}}}) { Trade { Currency { Name Symbol SmartContract Decimals } } volume_usd: sum(of: Trade_Side_AmountInUSD) trade_count: count buyers: count(distinct: Trade_Buyer) sellers: count(distinct: Trade_Seller) } } }"
}
JSON
)"
```

Response shape:
```json
{
  "data": {
    "EVM": {
      "DEXTradeByTokens": [
        {
          "Trade": {
            "Currency": {
              "Name": "Just a pizza boy",
              "Symbol": "Pizza",
              "SmartContract": "0xdb06...",
              "Decimals": "18"
            }
          },
          "volume_usd": "281000.45",
          "trade_count": "4095",
          "buyers": "880",
          "sellers": "774"
        }
      ]
    }
  }
}
```

Sort by volume_usd desc. Filter out tokens with `buyers < 5` (single-wallet wash). Take top 15.

Capture per token: `Currency.SmartContract`, `Currency.Symbol`, `Currency.Name`, `Currency.Decimals`, `volume_usd`, `trade_count`, `buyers`, `sellers`.

Note: For four.meme bonding-curve tokens, holders + liquidity data are NOT available via DexScreener (token hasn't graduated yet). The scout will report "pre-graduation" status in those cases and use Bitquery-derived metrics only.

---

## Per-token analysis (Step 3)

Sequential calls with 200ms delays.

### (a) Total supply + decimals via BSC RPC (STRICT/LOOSE mode only — skip for pre-graduation four.meme tokens)

```bash
curl -s -X POST "$SCOUT_PROXY_URL/bsc-rpc" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"<TOKEN_ADDRESS>","data":"0x18160ddd"},"latest"]}'
```

Hex result is uint256 supply. Divide by 10^decimals (usually 18).

For decimals: data `0x313ce567`.

### (b) Owner check via BSC RPC

```bash
curl -s -X POST "$SCOUT_PROXY_URL/bsc-rpc" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"<TOKEN_ADDRESS>","data":"0x8da5cb5b"},"latest"]}'
```

Result patterns:
- `0x000...000` or `0x...dead` → ownership renounced (safe)
- Valid non-zero address → ownership active (flag — filter 2 trigger in strict mode)
- Error / revert → no `owner()` function, treat as renounced (safe)

### (c) Top holders + concentration via Moralis

```bash
curl -s "$SCOUT_PROXY_URL/moralis/erc20/<TOKEN_ADDRESS>/owners?chain=bsc&limit=20&order=DESC"
```

Response shape (verified field names):
```json
{
  "cursor": "...",
  "result": [
    {
      "owner_address": "0xabc...",
      "balance": "1000000000000000000",
      "balance_formatted": "1.0",
      "percentage_relative_to_total_supply": 12.5,
      "is_contract": false
    }
  ]
}
```

EXCLUDE from concentration:
- The pair address (`pairAddress` from DexScreener — that's LP, not a holder)
- four.meme contract: `0x5c952063c7fc8610ffdb798152d69f0b9550762b`
- Burn: `0x000000000000000000000000000000000000dead`, `0x0000000000000000000000000000000000000000`

Sum `percentage_relative_to_total_supply` of top 10 NON-EXCLUDED holders.

### (d) Holder count via Moralis

Moralis's `tokenholdercount` endpoint isn't reliable on BSC. Use pagination of `/owners`:

```bash
# Request 50/page (the max), count pages until empty
curl -s "$SCOUT_PROXY_URL/moralis/erc20/<TOKEN_ADDRESS>/owners?chain=bsc&limit=50&cursor=<CURSOR>"
```

For trending BSC tokens, holders are typically high (200+). If first page returns 50 with a non-empty cursor → flag holder count as "≥200 (high)" without exact paginating. If first page returns <50 → that's the exact count.

### (e) Top traders via Bitquery (four.meme mode) OR Moralis swaps (STRICT/LOOSE)

**For STRICT/LOOSE mode (PancakeSwap-graduated tokens):**

```bash
curl -s "$SCOUT_PROXY_URL/moralis/erc20/<TOKEN_ADDRESS>/swaps?chain=bsc&limit=100&order=DESC"
```

Response shape (verified):
```json
{
  "result": [
    {
      "walletAddress": "0xabc...",
      "transactionType": "buy" | "sell",
      "totalValueUsd": 1234.56,
      "blockTimestamp": "..."
    }
  ]
}
```

Aggregate by `walletAddress`. For each unique wallet:
- buyCount, sellCount
- buyVolumeUsd, sellVolumeUsd
- PnL proxy = sellVolumeUsd - buyVolumeUsd (negative = still holding / underwater)

Take top 10 by total volume.

**For FOUR.MEME-ONLY mode (pre-graduation):**

Use Bitquery with `dataset: combined` (this is critical — without it, the bought_usd/sold_usd conditional sums return 0):

```bash
curl -s -X POST "$SCOUT_PROXY_URL/bitquery" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query { EVM(network: bsc, dataset: combined) { DEXTradeByTokens(limit: {count: 10}, orderBy: {descendingByField: \"bought_usd\"}, where: {Trade: {Currency: {SmartContract: {is: \"<TOKEN_ADDRESS>\"}}, Dex: {SmartContract: {is: \"0x5c952063c7fc8610ffdb798152d69f0b9550762b\"}}}}) { Trade { Buyer } bought_usd: sum(of: Trade_AmountInUSD, if: {Trade: {Side: {Type: {is: buy}}}}) sold_usd: sum(of: Trade_AmountInUSD, if: {Trade: {Side: {Type: {is: sell}}}}) trade_count: count } } }"
  }'
```

Response shape:
```json
{
  "data": {
    "EVM": {
      "DEXTradeByTokens": [
        {
          "Trade": {"Buyer": "0xabc..."},
          "bought_usd": "5234.12",
          "sold_usd": "0",
          "trade_count": "12"
        }
      ]
    }
  }
}
```

**Important four.meme nuance:** Most four.meme tokens show `sold_usd = "0"` because the bonding-curve sell mechanics route through the four.meme contract differently from PancakeSwap. **This is normal for pre-graduation tokens, NOT a bot signature on its own.** The bot signature for four.meme is *cross-token wallet presence*, not zero-sell behavior in a single token.

### Rate limit handling

- 429: wait 2s, retry once
- Bitquery: respect 5 req/sec
- Moralis: respect 25 req/sec on free tier
- If 5+ tokens fail entirely: abort

---

## Cross-token pattern detection (Step 6)

After analyzing all 15 candidates:

### Shared buyer wallets (the killer feature)

Collect all top-buyer wallet addresses across all candidates. Find wallets appearing in 3+ tokens.

For each clustered wallet:
- Count tokens touched
- Sum total bought_usd across all tokens
- Sum total sold_usd
- Compute net deployment (bought - sold)

Flag as bot cluster if ANY of these are true:
- A single wallet appears in 5+ tokens with similar buy patterns
- Multiple wallets (3+) appear in 3+ tokens each with no sells
- A wallet has deployed >$10K across 5+ tokens with zero sells (accumulation snipe pattern)

### Single-wallet wash signature (four.meme specific)

If a token has:
- `volume_usd > $100K` AND
- `trade_count < 10` AND
- `buyers < 5`

This is almost certainly a single-wallet wash trade (e.g. AMERICA250 pattern: $827K from 3 trades, 2 wallets). Flag as 🤖 wash.

### Coordinated launch farm

If 5+ candidates share:
- Similar volume/trade ratios (volume per trade roughly identical)
- Similar buyer/seller counts (within 10%)
- Created within a small time window

→ Coordinated launch farm.

---

## Direct mode (BYOK fallback)

If `config/keys.env` has `MORALIS_API_KEY`, replace `$SCOUT_PROXY_URL/moralis/` with `https://deep-index.moralis.io/api/v2.2/` and add header `-H "X-API-Key: $MORALIS_API_KEY"`.

If `config/keys.env` has `BITQUERY_API_KEY`, replace `$SCOUT_PROXY_URL/bitquery` with `https://streaming.bitquery.io/eap` and add header `-H "Authorization: Bearer $BITQUERY_API_KEY"`.

---

## Error codes

| HTTP | Meaning | Action |
|------|---------|--------|
| 200 | Success | Proceed |
| 400 | Bad request | Check body/params |
| 403 | Path/module not whitelisted | Check api-calls reference |
| 429 | Rate limited | Wait 2s, retry, then mark unverified |
| 502 | Upstream failed | Same as 429 |
| 503 | Proxy down | Retry, then mark unverified |

Bitquery-specific GraphQL errors come in 200 responses with `errors` array. Always check for `errors` field even on 200.
