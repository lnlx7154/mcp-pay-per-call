# Pay per call MCP server: prepaid balance or per-call USDC, what one call really costs, and the header mistake that hands your token to the provider (billing models compared)

A pay per call MCP server sells individual tool calls instead of a seat or a monthly plan. Prices across this category run from **0.01 USDC** for an image resize to **$1.30** for a hundred rows of Instagram leads, and the gap comes from four different billing models, not from four different markups on the same thing.

Which model you pick decides three things you'll live with: how your client authenticates, where the spending ceiling sits, and who holds the provider's credential. treg takes the prepaid-balance route and pushes it furthest: one token, more than 4,200 catalogued provider endpoints, credentials injected on treg's side, and the real upstream request relayed back to you verbatim.

> **Most teams:** if your agent needs several unrelated providers (SEO data, contact enrichment, posting, ad data), treg is the shortest path. One token replaces a folder of API keys, and you fund a balance instead of signing a transfer per call. Teams arriving through a partner link get **$5 in bonus credit** once their paid top-ups reach $10; treg can change or end that offer at any time.
> 👉 [See what's in treg's catalog and how top-ups work](https://go.treg.to/frvps)

## What treg sells, and what you're actually choosing between

treg publishes no monthly price tiers. Billing is metered, and there are three ways to pay for a call.

| Option | How it bills | Who it suits | Price | Start |
| --- | --- | --- | --- | --- |
| Prepaid balance | Metered per call at the provider's own rate, deducted from your balance | Teams that need many providers without per-provider signups | The provider's published rate for that call | [Open a prepaid balance](https://go.treg.to/frvps) |
| Your own provider key | **Not metered** — treg uses your key for that provider and skips the charge | Teams already paying for a provider directly | Whatever you already pay that provider | [Connect treg with your existing keys](https://go.treg.to/frvps) |
| Enterprise SSO subscription | Subscription, quoted per organisation | Companies that need SSO on the account | Not published | [Ask about the enterprise plan](https://go.treg.to/frvps) |

The second row is the one people miss. If your team already holds a key for a provider in the catalog, treg uses it, and that call **does not touch your prepaid balance**. You keep the provider relationship and its invoice, and treg becomes the routing layer plus the catalog rather than the payer.

The catalog itself is the product. Searching works by task instead of by vendor: `GET /catalog/search?q=backlinks` returns whoever can do that job, and `/catalog/platforms/{slug}` lines competing providers up side by side with measured success rate, speed and price. That comparison is the part most directories skip.

It stops short of doing the work for you. treg compares providers but **does not route between them automatically and does not fail over**. If one provider starts returning errors at 2am, your agent gets the error, not a silent substitution to a backup. Multi-provider redundancy is something you build on top.

## The token, the header, and the 178-versus-4,200 gap

Authentication splits by surface, and this trips people up on the first afternoon.

REST calls carry `X-Treg-Token: <token>`. `Authorization: Bearer` authenticates **only the MCP endpoint**; on REST it is ignored and returns `401 not authenticated`. So a client that works fine against `/mcp` with a Bearer header will fail against the REST base URL until you switch to the `X-Treg-Token` header.

The sharper edge is on `/call/`. A call there is a genuine proxy: you make the provider's own request, with the provider's own path and parameters, and treg injects the credential server-side before relaying it. It also relays **your** headers upstream like any other header, which means putting your treg token in `Authorization: Bearer` on a `/call/` request forwards that token to the third-party provider. Use `X-Treg-Token` for treg, and keep the Bearer header out of relayed requests.

Then there's the number that matters when you plan coverage. The API reference documents **178 operations**. The catalog carries **more than 4,200 provider endpoints**. Those aren't in conflict; they describe two different products. The 178 documented operations are typed, described, and safe to hand to an agent as named tools. The rest are reachable by prefixing an endpoint id with `/call/` and sending the provider's real request. Structured tools for the common jobs, raw relay for the long tail.

Because nothing is modelled, an upstream API change doesn't break treg's version of it, and your agent never holds the provider secret. That's the design argument, and it holds up as long as your agent can construct a correct upstream request in the first place.

## How a call actually moves, in both families

There are two payment patterns in this category, and your client has to support the one you choose.

**The x402 pattern.** The agent calls a tool. The server answers `HTTP 402 Payment Required` with the price attached. The client signs a USDC transfer and retries. The server verifies and settles through a facilitator and returns the result. Settlement runs on **Base mainnet USDC** and **Solana mainnet USDC** in the implementations that support both. Bacon Services MCP pays from your own wallet on Base, with no ETH needed since the payment is an EIP-3009 signed authorisation and the facilitator covers gas. Social Intel MCP settles through the **CDP facilitator** as primary and **PayAI** as fallback, and accepts either chain. On the client side you need a library that speaks the protocol: `x402-httpx` for Python, `agentcash`, or the TypeScript `x402` package.

**The token-and-balance pattern.** No 402 round trip. You send a request with `X-Treg-Token`, treg checks the endpoint against the catalog, injects the provider credential, relays the call, and meters it against your prepaid balance at the provider's rate. Any HTTP client can do this, which is why treg also ships a CLI, an `/llms.txt` for coding agents, a `/skill.md` guide covering calls, prices, errors and retries, and an MCP endpoint for clients that want native tools.

The practical difference: x402 gives you per-call cryptographic spending limits with no account anywhere. The balance model gives you one credential and no wallet, at the cost of holding money with a third party before you spend it.

## Where the spending actually stops

This is the section most write-ups reduce to "it has a spending limit". The two families control money in completely different places.

Bacon Services MCP keeps the tightest controls of anything here, all enforced locally before a signature exists. Three layers: `BACON_MAX_PER_CALL` at **0.50 USDC**, `BACON_MAX_PER_SESSION` at **1.00**, and `BACON_MAX_PER_DAY` at **5.00** over a rolling 24 hours. The daily total lives in a local ledger shared by every process, so restarting the server or running two copies doesn't open a fresh budget. The key stays on your machine, and it never enters a log, the ledger, or a tool argument. Two rules are easy to overlook: a repeat request for the same content within **10 minutes** returns the earlier result free, and if the outcome of a payment is genuinely unknown, the result gives you a request id and **that amount keeps counting against your limits**. Only a refusal that happens before the charge returns the money to your budget, with the message "You have not been charged".

LemonCake's `pay-per-call-mcp` is coarser. A session-level spend cap and a `kill_switch` that halts further charges, and that's the toolkit. Social Intel MCP documents no client-side limit at all; the ceiling is whatever your x402 client library enforces.

treg's ceiling is structural. Your balance is the maximum you can lose, and there is no loop that can sign a second payment you didn't budget for. The control surface is reporting rather than capping: `/activity` filters by `limit`, `before` and **`api_key_id`**, so separate keys for separate agents give you per-agent spend you can actually read. What treg won't do is stop an agent that is making valid calls quickly, short of the balance running out.

## How the paid MCP servers compare

| Implementation | How you pay | Per-call price | Spending controls | Free option |
| --- | --- | --- | --- | --- |
| **treg** | Prepaid balance, one token; own provider key for unmetered calls | The provider's own rate | Balance is the ceiling; per-key activity feed | Catalog browsing needs no token |
| Bacon Services MCP | Own wallet, USDC on Base via x402, signed locally per call | **0.01 to 0.05 USDC** across 8 paid tools (catalog dated 2026-10-17) | Per-call 0.50, per-session 1.00, rolling 24h 5.00 USDC, shared local ledger, optional per-payment confirmation | `list_services`, `quote`, `wallet_status`; free repeats within 10 minutes |
| LemonCake `pay-per-call-mcp` (v0.5.2) | Hosted balance, minimum **$5** top-up, Buyer JWT in the environment | Set by the upstream API being called | Session spend limit plus `kill_switch` | Demo Mode runs against real APIs with no charge |
| Social Intel MCP | x402 per call, Base or Solana USDC | **$0.50** for 1–20 leads, **$0.80** at 50, **$1.30** at 100 | None documented; depends on the x402 client | `demo=true` returns 3 rows, capped at 5 requests per IP per hour, served from cache |

There's a fourth shape worth knowing about because it changes the cost of experimenting: fully simulated servers such as `agent-pay-mcp`, which meter calls with signed single-use credentials and a double-spend check and never touch a chain or real money. If your goal this week is to prove the billing loop works inside your client, that route costs nothing and settles nothing.

The 0.01-to-1.30 spread is real and it isn't a pricing trick. Bacon's tools are single-purpose operations on one image or one page. Social Intel's single tool returns up to 100 profiled records with contact fields. treg sits at whatever the underlying provider charges, which for keyword, backlink and SERP data is the provider's own per-call rate rather than a subscription.

## Picking by the job in front of you

**One narrow paid operation, one buyer.** An x402 server with your own wallet is the most direct option, and its per-call limits are the strictest thing in the category. You need a client that can sign, and a funded wallet, and you're done.

**Many providers behind one agent.** This is treg's case. SEO data, enrichment, posting, ad data, all answering to a single `X-Treg-Token`, with credentials never landing on your machine and a bill you can filter by key. Start with the 178 documented operations as named tools and reach for `/call/` only when the task isn't covered.

**Image or page work at single-digit cents.** Bacon's catalog runs **0.01 USDC** for `optimize_image`, `image_palette`, `page_metadata` and `clean_svg`, **0.03** for `brand_from_url`, and **0.05** for `remove_background`, `accessibility_check` and `vectorize_image`. A logo cleanup job costs five cents, and if you call the same thing twice inside ten minutes the second call is free.

**Creator or influencer lists.** Social Intel prices by row count: **$0.50** up to 20 leads, then a cent per extra row up to $1.30 at 100. Run `demo=true` first to check that your filters return the right kind of account before spending anything, and remember the demo reads from cache, not the live source.

## Traps worth knowing before money moves

Bacon returns signed download links for `remove_background`, `optimize_image` and `vectorize_image` that expire in **24 hours**, so a batch job that queues results for later processing needs to fetch promptly or use `save_to`. Images cap at **8 MB**, and a JSON result over **256 KB** isn't displayed at all, which matters for large cleaned SVGs. `vectorize_image` on a photograph produces an SVG **larger than the original file**; it's built for logos and icons. `brand_from_url` doesn't execute JavaScript, so a client-rendered site gives you partial data. `accessibility_check` runs axe-core and explicitly is **not a certification** of WCAG or ADA conformance.

On the treg side, the three things that cost people time are the Bearer-versus-`X-Treg-Token` split between the MCP endpoint and REST, sending the token as a relayed header on `/call/`, and expecting the catalog comparison to fail over for you. It won't. Also read the endpoint coverage carefully: 178 documented operations is a much smaller set than 4,200 endpoints, and the long tail expects you to know the provider's request shape.

With LemonCake, live mode starts at a **$5** top-up and a Buyer JWT from the dashboard, so there's no way to spend two dollars while testing. With Social Intel, the free preview is capped at **5 requests per IP per hour** and 3 rows, which is enough to validate filters and not enough to build a dataset.

## The rule

One paid tool, one provider, one buyer, and a client that can sign: use an x402 server with your own wallet, because nothing else here enforces a **0.50 USDC** per-call ceiling out of the box.

Several providers, one agent, no appetite for holding private keys in MCP configs: use treg, put your existing provider keys in where you have them so those calls stay unmetered, and keep one API key per agent so `/activity` tells you who spent what.

Just proving the flow: use a simulated server and spend nothing.

Two things to confirm before you fund anything. First, does your client actually speak the payment method — an x402 library for on-chain calls, a plain header for a balance-based one. Second, does the wallet or balance hold only what you'd shrug off losing, because every model here lets a fast agent drain it up to the ceiling you set.

👉 [Start with treg's catalog and put a balance behind one token](https://go.treg.to/frvps)
