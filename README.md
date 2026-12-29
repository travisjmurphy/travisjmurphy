# Travis Murphy

Founder of [Automation Agent Labs](https://tzuloud.substack.com/). I build data tools for AI agents and the people who use them: Apify Actors, MCP servers, x402 services, and small apps that turn raw data into something useful.

- **[Apify Store](https://apify.com/loudtzu):** Published 88 public Actors used by 175 users, with a 99% successful-run rate as of November 27, 2026.
- **[x402](https://www.x402scan.com/server/37639bd2-fafe-4012-922a-93b5d9d2d883):** Shipped mainnet services with nine hosts accepted by x402scan, including Token Cards.
- **[Price Ledger MCP](https://github.com/travisjmurphy/price-ledger-mcp):** Built an MCP server for querying historical prices across seven Canadian and U.S. series.

## Live x402 data APIs

Thirty-eight new hosted APIs, with 208 verified x402 payment method/routes (all 208 listed on x402scan), published December 28–29, 2026. These expose machine-readable x402 v2 payment requirements on Base mainnet (USDC), OpenAPI and MCP discovery. The payment challenges and public discovery routes have been checked; an actual paid production settlement is still unverified.

| Service | Live endpoint | Per request |
| --- | --- | --- |
| U.S. tariffs and duties | [API](https://us-usitc-hts-tariffs-duties-live.loudtzu.workers.dev/) · [OpenAPI](https://us-usitc-hts-tariffs-duties-live.loudtzu.workers.dev/openapi.json) | $0.004 |
| Base contract safety | [API](https://x402-base-contract-safety-oracle.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/a5d9afdf-7d2a-4e94-8708-1dd2870373a1) | $0.002–$0.003 |
| U.S. housing price index | [API](https://us-fhfa-housing-price-index-live.loudtzu.workers.dev/) · [OpenAPI](https://us-fhfa-housing-price-index-live.loudtzu.workers.dev/openapi.json) | $0.004 |
| World Bank macro indicators | [API](https://global-world-bank-macro-indicators-live.loudtzu.workers.dev/) · [OpenAPI](https://global-world-bank-macro-indicators-live.loudtzu.workers.dev/openapi.json) | $0.004 |
| FDA enforcement recalls | [API](https://us-fda-drug-food-recalls-live.loudtzu.workers.dev/) · [OpenAPI](https://us-fda-drug-food-recalls-live.loudtzu.workers.dev/openapi.json) | $0.004 |
| Federal Register regulations | [API](https://us-federal-register-regulations-live.loudtzu.workers.dev/) · [OpenAPI](https://us-federal-register-regulations-live.loudtzu.workers.dev/openapi.json) | $0.004 |
| NHTSA vehicle recalls and safety | [API](https://us-nhtsa-vehicle-recalls-safety-live.loudtzu.workers.dev/) · [OpenAPI](https://us-nhtsa-vehicle-recalls-safety-live.loudtzu.workers.dev/openapi.json) | $0.004 |
| CPSC consumer product recalls | [API](https://us-cpsc-product-recalls-safety-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/e6bff5b2-a6c8-41c4-8284-8dc7601857c0) | $0.004 |
| U.S. Treasury reference rates | [API](https://us-treasury-macro-rates-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/ee2b7023-93d1-46e0-b8a4-e8eee1532977) | $0.004 |
| USGS earthquake monitoring | [API](https://usgs-earthquakes-natural-hazards-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/305ab0c7-f5bd-4dc4-b502-275b2cf87c69) | $0.004 |
| Bank of Canada rates, yields and FX | [API](https://ca-bank-of-canada-valet-macro-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/fe295b3d-e956-4538-b19b-3bee3a82b6fa) | $0.004 |
| Statistics Canada CPI, labour and GDP | [API](https://ca-statcan-economic-indicators-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/9223f87d-7ff9-4f2d-86b8-e7268c7e4ff1) | $0.004 |
| CFPB aggregate consumer complaints | [API](https://us-cfpb-consumer-complaints-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/d020d402-4c57-4a29-a36d-8385a3254540) | $0.004 |
| FDIC bank institutions and failures | [API](https://us-fdic-bank-health-failures-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/c6bc16eb-545d-4c3a-ba65-7614d0de5da9) | $0.004 |
| U.S. federal contracts and grants | [API](https://us-federal-contracts-grants-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/18243b76-0c38-41e3-8fbb-394c1aabb449) | $0.004 |
| GLEIF legal entity intelligence | [API](https://global-gleif-lei-corporate-entities-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/9153b9ae-bdd4-46ff-aea1-73343dded0f6) | $0.004 |
| UK economic indicators | [API](https://uk-ons-economic-macro-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/f3a72347-8a01-45ad-b230-64637aff3a01) | $0.004 |
| U.S. airport delays and aviation weather | [API](https://us-aviation-airport-status-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/002e4dda-aa66-4450-9d17-301e46aa0fe1) | $0.004 |
| CFTC futures positioning | [API](https://us-cftc-cot-futures-positioning-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/6dcf6b38-95da-4c0a-bacf-9c56a7e60156) | $0.004 |
| NOAA weather and drought | [API](https://us-noaa-climate-storms-drought-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/35e1288b-0a3d-4c57-b0a7-37fecd46a226) | $0.004 |
| Base USDC nonce checks | [API](https://x402-base-usdc-nonce-inspector.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/d8d11a59-77ba-497a-bdfb-3d99ffcc2568) | $0.002 |
| Base ERC-20 allowance audit | [API](https://x402-base-erc20-allowance-audit.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/d9c318e0-21b2-458c-b0cf-0a3d30026f4d) | $0.002 |
| Base gas and L1 fee estimates | [API](https://x402-base-gas-l1-fee-oracle.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/fc92096e-e116-46e9-82c6-2bf31da1cc95) | $0.002 |
| Batch token metadata | [API](https://x402-base-token-metadata-inspector.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/15ce7973-fae5-4e08-9e0f-c93bdc8eca0b) | $0.002 |
| Australian inflation, GDP and labour | [API](https://au-abs-rba-economic-macro-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/82e1b2c7-f605-423d-a710-61b6df002933) | $0.004 |
| Wikimedia pageview trends | [API](https://global-wikimedia-pageviews-trends-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/cb730116-0a72-49eb-9aa4-c160d4e49871) | $0.002 |
| U.S. freight and aviation statistics | [API](https://us-dot-bts-aviation-freight-stats-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/0a77870f-7aa7-4941-82df-403457ef18f1) | $0.004 |
| NY Fed SOFR, repo and liquidity | [API](https://us-nyfed-sofr-repo-liquidity-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/2090236c-073b-457c-98a7-12dc3171b978) | $0.002 |
| Base transaction receipt verifier | [API](https://x402-base-tx-receipt-verifier.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/06d0958d-0cd6-4636-b49d-abb74992550c) | $0.002 |
| Base Basename lookup | [API](https://x402-base-basename-resolver.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/9a2ac03f-d6be-4732-9c41-85ebe215ee0c) | $0.002 |
| CVE / CISA KEV / EPSS advisory facts | [API](https://cve-kev-epss-security-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/eec843b7-d2c2-489d-833d-8e35c50ac083) | $0.004 |
| OECD leading economic indicators | [API](https://global-oecd-leading-indicators-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/34bbf72e-ad07-4611-8c53-845de47dd8b1) | $0.004 |
| CMS hospital quality metrics | [API](https://us-cms-hospital-quality-medicare-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/ad9a79c6-376a-4754-8eba-c11c087c64c5) | $0.004 |
| EPA water and Superfund compliance data | [API](https://us-epa-water-superfund-compliance-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/cbc96d91-1135-4fde-8722-8f2ebeb32fcf) | $0.004 |
| FEMA disaster and funding data | [API](https://us-fema-disasters-emergency-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/7e0e8970-bde9-4b22-b29b-a62ab7979577) | $0.004 |
| Recent Base USDC authorization-event checker | [API](https://x402-base-usdc-receipt-oracle.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/5d12dbd2-943d-4bd0-b8ec-11d0da19b6d3) | $0.004 |
| ClinicalTrials.gov study registry intelligence | [API](https://us-clinical-trials-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/1faa6332-abba-4d38-8b3e-6db781f14eaa) | $0.004 |
| CDC public aggregate health surveillance | [API](https://us-cdc-public-health-surveillance-live.loudtzu.workers.dev/) · [x402scan](https://x402scan.com/server/8c6c88f9-bbef-41cf-9601-618149a3a274) | $0.004 |

**[Canada Pay-Check](https://canada-pay-check.loudtzu.workers.dev/)** — Canadian counterparty data checks at $0.01 per lookup / $0.005 per batch item. Live data refreshed December 29, 2026; both unpaid payment challenges verified.

## Featured

**[loudtzu-actors-mcp](https://github.com/travisjmurphy/loudtzu-actors-mcp)** — An MCP server that gives AI agents 9 Canadian open-data and retail-price tools (building permits, federal corporations, recalls, charities, funding programs, plus Best Buy Canada, Loblaw banners, Shopify and WooCommerce). It runs on the caller's own Apify account.

[GitHub](https://github.com/travisjmurphy/loudtzu-actors-mcp) · [npm](https://www.npmjs.com/package/loudtzu-actors-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.travisjmurphy/loudtzu-actors-mcp)

**[automation-portfolio](https://github.com/travisjmurphy/automation-portfolio)** — Working browser demos and case studies, including Shopify catalogue diffs, a transcript clip planner, a Canadian permit explorer, and a documented Make lead-intake pilot.

| Demo | What it does |
| --- | --- |
| [Shopify Snapshot Compare](https://travis-shopify-snapshot-compare.divineburl2.chatgpt.site) | Find product and variant changes between catalogue exports, then download a comparison report. |
| [Transcript Clip Planner](https://travis-transcript-clip-planner.divineburl2.chatgpt.site) | Turn an SRT/VTT transcript into an ordered clip plan with timestamps, hooks, B-roll ideas, and editor notes. |
| [Canadian Permit Explorer](https://travis-canadian-permit-explorer.divineburl2.chatgpt.site) | Search and filter building-permit exports while keeping the source, licence, and coverage limits visible. |

The demos run in the browser with sample data. No account or API key is required.

## Open-source projects and contributions

- [x402-foundation/x402 #4285](https://github.com/x402-foundation/x402/pull/4285) — x402-safe-wallet utilities-list submission.
- [punkpeye/awesome-mcp-servers #19415](https://github.com/punkpeye/awesome-mcp-servers/pull/19415) — loudtzu-actors-mcp directory submission.

## How I work

My background is in copywriting, research, and video production. I use Codex, Grok Bot, and other AI tools to help build, test, and document projects, and I focus on TypeScript, APIs, and workflow automation that solve a specific problem and show how they work.
