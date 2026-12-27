# Sipiteno MCP Server (agent-prechecks)

[![Listed on MCP Collection](https://mcpcollection.com/badge/bot-sipi-agent-prechecks-sipiteno-mcp.svg)](https://mcpcollection.com/server/bot-sipi-agent-prechecks-sipiteno-mcp)

Remote MCP server: **`https://sipiteno.com/mcp`**

Pre-action checks for AI agents, pay per call, no API key. Pay-per-call checks your agent runs before it pays, signs, or ships: x402 endpoint preflight, EU VAT, IBAN and OFAC payee checks, sanctions screening, Base token and transaction safety, and package guard. Every tool has a free preview. Paid calls $0.001 to $1.50 in USDC via x402, MPP Tempo too. No API key, no account, no subscription. Payments settle on-chain, per call.

Live catalog: https://sipiteno.com/llms.txt
Discovery: https://sipiteno.com/.well-known/x402

Published in the [official MCP registry](https://registry.modelcontextprotocol.io) as `bot.sipi/agent-prechecks` (DNS-verified on sipi.bot). Also available as plain HTTP x402 APIs at [sipiteno.com/x402-catalog](https://sipiteno.com/x402-catalog).

## Connect in one line

```json
{
  "mcpServers": {
    "sipiteno": { "url": "https://sipiteno.com/mcp" }
  }
}
```

Streamable HTTP, stateless JSON-RPC. Unpaid call returns `PaymentRequired` with price metadata, retry with `_meta["x402/payment"]`, result in the same round trip.

## What agents actually buy

| Job | Tool | Price |
|---|---|---|
| One-word verdict before paying a new x402 seller: pay / pay_with_limits / do_not_pay | `x402_can_i_pay` | $0.003 |
| Full safety grade of a seller (payTo history, price drift, uptime, conformance) | `x402_seller_safety` | $0.002 |
| Guard a transaction or signature before the agent signs | `sign_or_stop` | $0.01 |
| Proof that a paid API call actually delivered | `x402_delivery_proof` | $0.005 |
| Citable search over Wikipedia, Crossref, OpenAlex | `source_search` | $0.005 |
| EU VAT number validation (is the VAT number registered in VIES; does not return a VAT rate) | `vat_check` | $0.01 |
| IBAN validation | `iban_check` | $0.005 |
| ECB currency conversion | `fx_rate` | $0.002 |
| UK company officers and persons with significant control | `uk_officers_psc` | $0.02 |

Start with `list_tools_pricing` (always free) for the full catalog with prices.

## Files

- `server.json`: MCP registry manifest (remote, streamable-http)
- `trust-tools.json`: the buyer-trust tool set with URLs and descriptions
- Catalog: `https://sipiteno.com/.well-known/x402` (live tools with prices)
- Full tool list: `https://sipiteno.com/llms.txt`

Signals, not guarantees.

## Agent API pages

- Setup for Claude, ChatGPT and Cursor: https://sipiteno.com/connect
- EU VAT number validation (VIES), $0.01 per call: https://sipiteno.com/eu-vat-number-validation-api
- IBAN validation, $0.005 per call: https://sipiteno.com/iban-validation-api
- OFAC sanctions screening, $0.005 per call: https://sipiteno.com/sanctions-screening-api
- llms.txt: https://sipiteno.com/llms.txt

Every route has a free preview (append `-preview`) that returns the same result with `charged:false`.

Contact: sales@sipiteno.com. Website: https://sipiteno.com
