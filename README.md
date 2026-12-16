# Sipiteno MCP Server (agent-prechecks)

Remote MCP server: **`https://sipiteno.com/mcp`** — 601 paid tools for AI agents, priced per call in USDC on Base via x402 v2. No accounts, no API keys, no subscriptions. Payments settle on-chain, per call.

Published in the [official MCP registry](https://registry.modelcontextprotocol.io) as `bot.sipi/agent-prechecks` (DNS-verified on sipi.bot). Also available as plain HTTP x402 APIs at [sipiteno.com/x402-catalog](https://sipiteno.com/x402-catalog).

## Connect in one line

```json
{
  "mcpServers": {
    "sipiteno": { "url": "https://sipiteno.com/mcp" }
  }
}
```

Streamable HTTP, stateless JSON-RPC. Unpaid call → `PaymentRequired` with price metadata → retry with `_meta["x402/payment"]` → result in the same round trip.

## What agents actually buy

| Job | Tool | Price |
|---|---|---|
| One-word verdict before paying a new x402 seller: pay / pay_with_limits / do_not_pay | `x402_can_i_pay` | $0.003 |
| Full safety grade of a seller (payTo history, price drift, uptime, conformance) | `x402_seller_safety` | $0.002 |
| Guard a transaction or signature before the agent signs | `sign_or_stop` | $0.01 (20 free/day) |
| Proof that a paid API call actually delivered | `x402_delivery_proof` | $0.002 |
| Citable search over Wikipedia, Crossref, OpenAlex | `source_search` | $0.005 (20 free/day) |
| EU VAT rate, IBAN check, ECB FX, UK officers/PSC | `vat_check`, `iban_check`, `fx_rate`, `uk_officers_psc` | $0.002 |

Start with `list_tools_pricing` (always free) for the full catalog with prices.

## Proof of demand

273 settled payments from 10 unique payer wallets in one week, 3 wallets returned to pay again (Ontario Protocol payer ledger, 12 Dec 2026). Market context: ~$2.1M x402 volume / 30 days across 8.7M transactions (x402stats, Dec 2026) — treat headline volume with caution, a share comes from multi-seller agent wallets.

## Files

- `server.json` — MCP registry manifest (remote, streamable-http)
- `trust-tools.json` — the buyer-trust tool set with URLs and descriptions
- Catalog: `https://sipiteno.com/.well-known/x402` (all 601 tools with prices)

Signals, not guarantees.
