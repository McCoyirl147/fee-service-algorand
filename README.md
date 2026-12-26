# Algorand Intelligence API

[![Live API](https://img.shields.io/badge/API-live-2dd4bf)](https://2.29.111.151/algo-api/healthz)
[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-38bdf8)](https://mccoyirl147.github.io/fee-service-algorand/)
[![Mainnet App](https://img.shields.io/badge/mainnet%20app-3780553713-black)](https://lora.algokit.io/mainnet/application/3780553713)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**Pay-per-call Algorand ASA audits and wallet risk scoring. No accounts, no API keys.**

On-chain intelligence for developers and autonomous AI agents: audit any Algorand Standard Asset (controls, holder concentration, 0–100 risk score) or pull wallet intelligence, and pay per call in ALGO using a transaction ID.

- **Docs:** https://mccoyirl147.github.io/fee-service-algorand/
- **Base URL:** `https://2.29.111.151/algo-api`
- **Mainnet App ID:** [`3780553713`](https://lora.algokit.io/mainnet/application/3780553713)
- **Payment wallet (app creator):** `BEBIBQQWRD2EQ7ZNG37QU5TKO4ET3QWTTXH3FQJDLODOKJHC3FDF3WWUQQ`

## Quickstart

### curl

```bash
# Free preview: audit USDC (asset 31566704)
curl -s https://2.29.111.151/algo-api/v1/asa-audit/31566704

# Wallet intelligence
curl -s https://2.29.111.151/algo-api/v1/wallet-intel/BEBIBQQWRD2EQ7ZNG37QU5TKO4ET3QWTTXH3FQJDLODOKJHC3FDF3WWUQQ

# Paid call after the free preview
curl -s -H "X-Algo-Txid: YOUR_CONFIRMED_PAYMENT_TXID" \
  https://2.29.111.151/algo-api/v1/asa-audit/31566704
```

### Python

```python
import requests

BASE = "https://2.29.111.151/algo-api"

r = requests.get(f"{BASE}/v1/asa-audit/31566704", timeout=20)
if r.status_code == 402:
    print("Payment required:", r.json())
else:
    print(r.json())

# Paid call with a confirmed payment txid
r = requests.get(
    f"{BASE}/v1/wallet-intel/BEBIBQQWRD2EQ7ZNG37QU5TKO4ET3QWTTXH3FQJDLODOKJHC3FDF3WWUQQ",
    headers={"X-Algo-Txid": "YOUR_CONFIRMED_PAYMENT_TXID"},
    timeout=20,
)
print(r.status_code, r.headers.get("X-Credits-Remaining"))
```

## Endpoints

| Endpoint | Cost | Returns |
| --- | --- | --- |
| `GET /v1/asa-audit/{asset_id}` | Free preview, then paid | ASA name, unit, supply, decimals, clawback / freeze / manager / reserve flags, top-10 holder concentration, creator holdings, 0–100 risk score |
| `GET /v1/wallet-intel/{address}` | Free preview, then paid | ALGO balance, min balance, opted-in ASA count, created apps/assets, last 10 transactions |
| `GET /healthz` | Free | Status, app ID, verified transactions, total ALGO received |
| `GET /llms.txt` | Free | Agent discovery guide |
| `GET /openapi.json` | Free | OpenAPI 3 spec |

## Pricing

| Plan | Price | Calls |
| --- | --- | --- |
| Free preview | Free | 3 calls per day per IP |
| Pay per call | 0.1 ALGO | 1 call |
| Bundle | 1 ALGO | 15 calls |

### How to pay

1. Send ALGO on Algorand mainnet to `BEBIBQQWRD2EQ7ZNG37QU5TKO4ET3QWTTXH3FQJDLODOKJHC3FDF3WWUQQ`.
2. Wait for confirmation.
3. Call an endpoint with header `X-Algo-Txid: <txid>` (or `?txid=<txid>`).
4. Reuse the same txid until its credits run out (`X-Credits-Remaining`). Each txid is verified on-chain and credited once (replay protection).

A payment is accepted when it is a confirmed mainnet payment to the creator wallet of at least 100,000 microAlgos, or an application call to `3780553713` grouped with such a payment. When payment is required, the API returns HTTP `402` with JSON payment instructions.

## AI-agent integration

Agents can discover the API without a human:

```bash
curl -s https://2.29.111.151/algo-api/llms.txt
curl -s https://2.29.111.151/algo-api/openapi.json
```

`/llms.txt` describes pricing, the payment flow and every endpoint. On HTTP `402`, the response body gives the creator address, app ID and minimum amount so an agent with a wallet can pay and retry with `X-Algo-Txid`. CORS is open (`Access-Control-Allow-Origin: *`).

## Repository contents

This repo also holds the **FeeService** smart contract (Algorand Python / PuyaPy, built with AlgoKit) deployed as mainnet app `3780553713`. Callers pay the creator directly; the API accepts those payments as well as plain payments to the creator.

| File | Purpose |
| --- | --- |
| `contract.py` | FeeService contract source |
| `FeeService.arc56.json` | ARC-56 app spec |
| `FeeService.approval.teal`, `FeeService.clear.teal` | Compiled TEAL |
| `deploy_config.py` | AlgoKit deploy script |
| `fee_service_test.py` | Unit tests (algopy_testing) |
| `docs/index.html` | GitHub Pages landing page |

## Disclaimer

Software and data only. Risk scores and asset or wallet data are informational and are **not financial, investment or trading advice**. The contract has not been audited. On-chain payments are final. Use at your own risk.

## License

MIT
