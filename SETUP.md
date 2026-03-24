# Wallet Setup & Payment Page Configuration

## Step 1: Generate Wallets

```bash
cd ambient-capture/aria-projects

# Create mainnet BTC SegWit wallet (bc1q... address, lower fees)
python wallet.py create

# Create EVM wallet for USDC on Base chain (0x... address)
python wallet.py create-evm

# Verify both addresses
python wallet.py addresses
```

Each command prompts for a passphrase to encrypt the private key. Use something strong.

## Step 2: Update Payment Page

Open `payment-page/index.html` and replace the three PLACEHOLDER values near the top:

```javascript
const BTC_ADDRESS = 'bc1q_YOUR_ADDRESS_HERE';
const USDC_ADDRESS = '0x_YOUR_ADDRESS_HERE';
const BTC_RATE = 85000;  // Update to current BTC/USD rate
```

## Step 3: Deploy Payment Page

Option A — GitHub Pages (free):
```bash
cd payment-page
git init && git add . && git commit -m "Payment page"
gh repo create payment-page --public --source=. --push
# Enable Pages in repo settings → deploy from main branch
```

Option B — Serve from webhook server (add static route to tts-reader/webhook/server.js)

## Step 4: Migrate Legacy Wallet (if needed)

If you have an old testnet wallet in `aria-projects/wallet.json`:
```bash
python wallet.py migrate
```
This backs up the old wallet to `wallet.legacy.json` and clears for fresh setup.

## Step 5: Deploy Webhook Server

```bash
cd tts-reader/webhook
# Create Railway.app project, connect repo, deploy
# Set env vars: STRIPE_WEBHOOK_SECRET, SMTP_HOST, SMTP_USER, SMTP_PASS
```

## Wallet Commands Reference

```bash
python wallet.py status          # Full status (balances, addresses, network)
python wallet.py balance         # Check all balances (BTC + USDC)
python wallet.py addresses       # Show addresses only (safe to share)
python wallet.py decrypt-btc     # Show BTC private key (prompts passphrase)
python wallet.py decrypt-evm     # Show EVM private key (prompts passphrase)
python wallet.py faucet          # Claim testnet BTC (testnet wallet only)
python wallet.py create-testnet  # Create testnet wallet for testing
```

## Security Notes

- Private keys are encrypted with Fernet + PBKDF2 (480K iterations)
- Never share private keys or passphrases
- Back up `wallet.json` to a secure location
- The `WALLET_PASSPHRASE` env var can be used for non-interactive access (ARIA uses this)
- Payment page contains only public addresses — safe to deploy publicly
