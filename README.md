# acat

acat helps Shopify merchants find products missing from search, catch incorrect AI recommendations and check that fixes keep working.

[Start here · MVP release checklist](https://github.com/DeepYV/acat/issues/46)

## Five features

1. **Compare product data** ([#68](https://github.com/DeepYV/acat/issues/68)). Find differences between Shopify, the search index and the shopping assistant’s feed.
2. **Find missing products** ([#69](https://github.com/DeepYV/acat/issues/69)). Show which eligible variants were missing from a shopper’s results and why they qualified.
3. **Check AI recommendations** ([#70](https://github.com/DeepYV/acat/issues/70)). Flag suggestions that contradict the shopper’s requirements. Mark missing evidence as unknown.
4. **Repair and verify** ([#71](https://github.com/DeepYV/acat/issues/71)). Show the evidence, get merchant approval and repeat the original search on each affected channel.
5. **Catch recurring failures** ([#72](https://github.com/DeepYV/acat/issues/72)). Alert the merchant when a verified fix stops working.

## Architecture

Shoppers keep using the store’s existing search, chat and checkout. acat runs in the background. If acat is unavailable, shopping continues and checks resume after recovery.

```mermaid
flowchart TD
    M[Merchant in Shopify Admin] --> UI[React dashboard]
    UI -->|Shopify session token| API[Go API]
    S[Shopify] -->|Signed webhooks| API
    F[Storefront and assistant] -->|Permitted events| API
    API -->|Verify access and save work| DB[(PostgreSQL)]
    DB <-->|Jobs and results| W[Go workers]
    W <-->|Sync and approved edits| S
    W <-->|Inspect and replay| P[Search and assistant APIs]
    W <-->|Redacted evidence and suggestions| AI[AI analysis]
```

**Merchant access.** The first authorized installation creates a store workspace and starts a catalogue import. No file upload is required. The Go API verifies the Shopify staff session, store membership and role on each request. Shoppers need no acat login. Background workers use separate store credentials held in a secret manager.

**Data and jobs.** PostgreSQL stores each store’s product versions, redacted requests, ranked results, findings, approvals and verification history. The API records accepted events and pending work together. Workers retry safely, ignore duplicate deliveries and reconcile the catalogue nightly. The dashboard reads progress and results through the API.

**Provider access.** Connect one search engine and one shopping assistant. Authorize each provider separately when needed. A storefront adapter supplies missing events where supported. Record whether each connection allows inspection, replay or edits. Mark inaccessible data as unknown. The AI can suggest a change but has no write credentials.

## How a repair works

A shopper asks for a 4K monitor under ₹25,000. A qualifying monitor is missing from the store filter. The assistant recommends a ₹32,000 model.

1. **Observe.** Capture the permitted request, filters, market, returned product IDs and prices. Save the original result for comparison.
2. **Diagnose.** Match the exact variant across systems. Shopify says 4K, but the search index lacks the resolution. Record the assistant’s budget violation separately.
3. **Review.** Show the merchant the evidence and the responsible system. Leave the correct Shopify record unchanged. Propose a mapping correction or create a manual task for the search owner.
4. **Apply.** For supported edits, a publisher approves the exact change. The worker checks the source version, stops on conflicts, saves the old value and verifies the write. Manual fixes enter the same verification process.
5. **Verify.** After indexing, repeat the filter and assistant request under comparable conditions. Check the intended variant and budget. If search passes but chat still fails, show partial recovery. Mark non-reproducible checks inconclusive.
6. **Monitor.** Repeat verified checks daily and after relevant updates. If the failure returns, reopen the finding and alert the merchant. Check stock and eligibility first. Allow rollback only while the published value and version still match.

## Implementation

The first release targets Shopify, one search provider and one shopping assistant. Start read-only. Merchants connect once and the catalogue syncs automatically. Shoppers need no account.

| Area | Plan |
| --- | --- |
| Setup · [#1](https://github.com/DeepYV/acat/issues/1) | React dashboard, Go API, background workers and automated tests |
| Database · [#55](https://github.com/DeepYV/acat/issues/55) | PostgreSQL, versioned migrations, sqlc and store-level data isolation |
| Authentication · [#48](https://github.com/DeepYV/acat/issues/48) | Shopify staff sign-in, role checks and immediate access revocation |
| Security · [#57](https://github.com/DeepYV/acat/issues/57) | Protected credentials, consent, deletion, backups and recovery |
| Catalogue · [#10](https://github.com/DeepYV/acat/issues/10) | Initial import, signed webhooks and daily reconciliation |
| Providers · [#73](https://github.com/DeepYV/acat/issues/73) | Connect search and chat, verify permissions and record coverage |

Track implementation and release evidence in [#46](https://github.com/DeepYV/acat/issues/46).
