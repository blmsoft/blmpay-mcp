# BLMPay MCP Server

> **API v1 retired:** The final cutoff was **10 December 2026 at 23:59 EAT**. Use API v2 with HMAC signing for all integrations.

Official BLMPay MCP server, version 0.3.0.

The server exposes BLMPay API v2 as MCP tools so AI coding clients can inspect balances, payments, payouts, webhooks and API capabilities without inventing endpoints. Write/financial tools exist but are disabled by default.

## Important security defaults

- `BLMPAY_MCP_ALLOW_WRITES=0` by default.
- Remote MCP endpoint requires its own `BLMPAY_MCP_ACCESS_TOKEN`.
- BLMPay public API key stays server-side in `BLMPAY_API_KEY`.
- BLMPay HMAC secret stays server-side in `BLMPAY_API_SECRET`.
- Never expose a live merchant API key in a desktop/mobile app or public repo.
- For a domain-bound BLMPay API key, set `BLMPAY_INTEGRATION_ORIGIN` to the same HTTPS integration URL saved on that key. The MCP server automatically sends it as `X-BLMPay-Origin` on every BLMPay API request.

Example:

```env
BLMPAY_API_KEY=bp_live_xxxxxxxxxxxxxxxxx
BLMPAY_API_SECRET=bps_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
BLMPAY_API_VERSION=v2
BLMPAY_API_BASE_URL=https://pay.blmtec.co.tz/api/v2
BLMPAY_INTEGRATION_ORIGIN=https://mcp.example.com
BLMPAY_MCP_ALLOW_WRITES=0
BLMPAY_MCP_ACCESS_TOKEN=<replace-with-an-independent-long-random-secret>
```

A mismatched domain can be rejected by BLMPay with `403 integration_domain_not_allowed`. Domain restriction remains a secondary security layer alongside HMAC signing.

## Run

```bash
npm install
cp .env.example .env
# Edit .env to supply your server-side v2 credentials and MCP access token.
node --env-file=.env src/http.js
```

`--env-file` requires Node.js 20.6 or newer. If your process manager already injects these environment variables, use `npm start` instead. Clients authenticate to the MCP endpoint with `Authorization: Bearer <BLMPAY_MCP_ACCESS_TOKEN>`. That token is distinct from the BLMPay key and HMAC secret; the MCP server signs the upstream BLMPay requests itself.

Remote endpoint defaults to `http://127.0.0.1:3000/mcp`. Put it behind HTTPS/reverse proxy when exposed publicly.

## Shared hosting

MCP itself does not require an AI model API. It only translates MCP tool calls to BLMPay API requests. However, this Node server needs a Node-capable long-running runtime. If your cPanel/shared host does not support Node applications, deploy this small service on a VPS or another Node host while keeping the main BLMPay PHP production server unchanged.

## Financial write tools

Read tools work with `BLMPAY_MCP_ALLOW_WRITES=0`. Payment creation, payouts, webhook changes and USDT write operations require `BLMPAY_MCP_ALLOW_WRITES=1`. Enable writes only in an explicitly trusted environment and keep idempotency keys enabled for payment/payout creation.

OpenAPI: https://github.com/blmsoft/blmpay-openapi
PHP SDK: https://github.com/blmsoft/blmpay-sdk-php
Node SDK: https://github.com/blmsoft/blmpay-sdk-node
Flutter SDK: https://github.com/blmsoft/blmpay-sdk-flutter

Powered by BLMSoft.


## Migrating from legacy v1

Set `BLMPAY_API_VERSION=v2` and `BLMPAY_API_BASE_URL=https://pay.blmtec.co.tz/api/v2`. Provide the v2 key and HMAC secret; the legacy v1 option in the client does not make retired production credentials work.

## Static and Dynamic Outbound IP (API v2)

Choose Static Outbound IP for fixed server IPs, or Dynamic Outbound IP for approved serverless backends such as Supabase Edge Functions. Dynamic IP access requires Super Admin approval, API v2 HMAC credentials, and the approved HTTPS integration origin. Collection operations require the corresponding approved `collection:read` or `collection:create` scope. Do not use dynamic credentials for payouts, recipient lookup, USDT withdrawals or account-wide webhook administration. Confirm USDT deposit eligibility with BLMPay before integrating it; the API server enforces the scopes on the specific key. Manage withdrawals through the BLMPay dashboard. Keep HMAC secrets on your backend, never in browser or mobile app code.

Send `Authorization: BLMPay-HMAC <public_key>`, `X-BLMPay-Timestamp`, `X-BLMPay-Nonce`, and `X-BLMPay-Signature` over HTTPS. For a domain-bound server-to-server key, send `X-BLMPay-Origin` with the approved HTTPS integration URL; for Dynamic IP keys, this header is mandatory. Do not follow redirects for signed requests: sign the exact transmitted path, query and raw UTF-8 body. If hmac_required occurs despite sending Authorization, check reverse proxy / Apache / PHP header forwarding; never switch to Bearer or disable TLS verification to work around it.
