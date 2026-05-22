# /scout setup — BYOK BscScan Key (Optional)

This skill ships with zero-setup defaults. The shared SuperClaw proxy handles all BSC data via DexScreener (public, no key), BSC RPC (public), and a shared BscScan API key.

Users only need `/scout setup` if they want to use their own BscScan API key — for higher rate limits or to use a paid tier.

## When to use the setup flow

Trigger this flow if:
- User explicitly says `/scout setup`, `configure BNB scout`, `use my own key`
- User reports persistent rate limit errors on the shared proxy

## Setup flow

### Step 1: Greet and explain

```
👋 The BNB Meme Scout runs with zero setup by default — no keys needed.

You only need a BscScan key if you want higher rate limits or your own paid BscScan tier. The free tier (5 req/sec, 100k req/day) is plenty for most users.

Want to add your own BscScan key?
```

If user says no → end flow.
If user says yes → continue.

### Step 2: Guide to BscScan signup

```
🟨 BscScan key (1 minute):
1. Go to https://bscscan.com/myapikey
2. Sign up or log in (free)
3. Click "Add" → name it "superclaw" → save
4. Copy the API key

Paste the key here when you have it.
```

Wait for user response.

### Step 3: Validate and save

When user pastes a key, validate it:

```bash
curl -s "https://api.bscscan.com/api?module=stats&action=bnbprice&apikey=<USER_KEY>"
```

If response has `"status":"1"` → key is valid.
If response shows `"status":"0","message":"Invalid API Key"` → reject and ask for retry.

If valid, write to `config/keys.env`:

```bash
cat > config/keys.env << EOF
# SuperClaw BNB Meme Scout — user-configured key
# Set by /scout setup on $(date -u +"%Y-%m-%d %H:%M UTC")

BSCSCAN_API_KEY="<USER_KEY>"
EOF
```

Output:

```
✅ BscScan key configured and validated.

You're all set. Run the scout anytime with:
  Run the BNB alpha scout.

The skill will now use your key instead of the shared proxy for BscScan calls. To switch back to proxy mode, delete config/keys.env or empty the BSCSCAN_API_KEY value.
```

### Step 4: Offer immediate scout run

```
Want to run a scout right now to confirm everything works?
```

If yes → proceed to main scout workflow.
If no → end setup.

## Edge cases

### User wants to revert to proxy mode

```bash
cat > config/keys.env << 'EOF'
# SuperClaw BNB Meme Scout — credentials
BSCSCAN_API_KEY=""
EOF
```

Output: `✅ Reverted to shared proxy mode. The scout will now use SuperClaw's hosted BscScan key.`
