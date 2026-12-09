# acat

An e-commerce layer that connects shopper searches and AI shopping prompts to catalogue repairs, verifies live search results and tracks conversions and attributed sales.

**Project status** — Implementation plan. Start with [#1](https://github.com/DeepYV/acat/issues/1). Track release readiness in [#46](https://github.com/DeepYV/acat/issues/46). An open checklist item still needs verification.

## How it works

Merchants connect their store once and authorize their search or assistant provider when needed. Background workers sync product changes, collect permitted events and match searches to products and orders. The store continues serving search and checkout independently.

For example, a monitor description may confirm 4K while its resolution filter field is empty. The system checks the exact model and filter mapping, proposes the correction and shows its source. A merchant approves the edit before publication. The system then repeats the same live filter and checks whether that monitor appears.

## Required Shopify MVP

| Feature | Release check | Issues |
| --- | --- | --- |
| Automatic catalogue synchronization | Install without files. Change inventory and delete an item. Confirm a missed event is repaired within 24 hours. | [#8](https://github.com/DeepYV/acat/issues/8)–[#13](https://github.com/DeepYV/acat/issues/13) |
| Traditional and conversational search analytics | Run one keyword and one third-party prompt journey for the same visitor. Show both channels, one combined shopper and correct conversion denominators. | [#14](https://github.com/DeepYV/acat/issues/14)–[#18](https://github.com/DeepYV/acat/issues/18), [#21](https://github.com/DeepYV/acat/issues/21), [#22](https://github.com/DeepYV/acat/issues/22) |
| Identify missing product attributes | Find an eligible monitor missing a mapped resolution. Explain why stock and mapping failures are excluded. | [#23](https://github.com/DeepYV/acat/issues/23)–[#26](https://github.com/DeepYV/acat/issues/26) |
| Evidence-backed AI catalogue repair | Produce a typed 4K proposal with a verifiable exact-variant quote. Reject contradictory or invented evidence. | [#27](https://github.com/DeepYV/acat/issues/27), [#28](https://github.com/DeepYV/acat/issues/28) |
| Merchant approval and publishing | Approve and publish separately, confirm readback, reject stale edits and demonstrate guarded rollback. | [#3](https://github.com/DeepYV/acat/issues/3), [#28](https://github.com/DeepYV/acat/issues/28)–[#30](https://github.com/DeepYV/acat/issues/30), [#33](https://github.com/DeepYV/acat/issues/33), [#44](https://github.com/DeepYV/acat/issues/44) |
| Live search replay and regression testing | Show the exact SKU entering the live top ten. Remove it on staging and confirm the scheduled alert and rollout pause. | [#24](https://github.com/DeepYV/acat/issues/24), [#30](https://github.com/DeepYV/acat/issues/30)–[#34](https://github.com/DeepYV/acat/issues/34), [#45](https://github.com/DeepYV/acat/issues/45) |
| Search-to-revenue attribution | Link a paid order to one eligible click, reconcile a partial refund once and show unmatched orders. Keep incremental lift unavailable. | [#18](https://github.com/DeepYV/acat/issues/18)–[#22](https://github.com/DeepYV/acat/issues/22), [#34](https://github.com/DeepYV/acat/issues/34) |

## Engineering plan

Use React for merchant review, Go for APIs and workers, PostgreSQL with sqlc for store-scoped records, Temporal for durable jobs and object storage for versioned evidence. Keep commerce, search, tracking and publishing connectors independent.

- [#1](https://github.com/DeepYV/acat/issues/1)–[#7](https://github.com/DeepYV/acat/issues/7) establish the foundation.
- [#8](https://github.com/DeepYV/acat/issues/8)–[#34](https://github.com/DeepYV/acat/issues/34) implement the Shopify workflows. Include the merchant screens in [#44](https://github.com/DeepYV/acat/issues/44) and [#45](https://github.com/DeepYV/acat/issues/45).
- Run [#35](https://github.com/DeepYV/acat/issues/35) and close [#46](https://github.com/DeepYV/acat/issues/46) only after all seven checks pass.
- Extend to WooCommerce in [#36](https://github.com/DeepYV/acat/issues/36)–[#39](https://github.com/DeepYV/acat/issues/39) and custom stores in [#40](https://github.com/DeepYV/acat/issues/40)–[#43](https://github.com/DeepYV/acat/issues/43).

## Reporting limits

Only authorized on-site assistant events expose prompt text. External AI referrals are a separate acquisition source. Show missing data as unavailable. Count each attributed order once. A controlled experiment is required to estimate incremental revenue.


## Merchant access and onboarding

The first release runs inside Shopify Admin. Verify the staff session on every request. Create the workspace once after authorization. Start the initial import automatically and let the merchant leave while it runs. Default to read-only access. Request separate permissions for orders, assistants and publishing only when the merchant enables those features. Reconnect the existing installation after authorization expires.

Standalone stores use managed Google or email-link sign-in. A merchant can own several stores and invite staff to specific stores. Reviewers approve evidence. Publishers authorize changes. Shoppers never need an account. Tracking depends on consent and source coverage.

## Production data flow

1. A Go API authenticates requests and commits accepted events and pending work together in PostgreSQL. The storefront serves search and checkout independently.
2. Temporal workers process each operation idempotently. Give each store bounded concurrency and retry budgets. Separate sync, analytics, model calls and verification so one slow provider cannot block other stores.
3. PostgreSQL holds tenant-scoped records and reporting summaries. Object storage holds versioned evidence. A secret manager holds provider credentials. Start with one modular application and independently scalable workers. Use measured bottlenecks to decide when to split storage or services.
4. The merchant's configured catalogue source owns product facts. Store enough version history to detect conflicts and support guarded rollback. Keep write receipts and live verification results separate.

### What to retain

| Records | Purpose and limits |
| --- | --- |
| Organizations, memberships, stores and connections | Resolve access from verified identity. Never trust a client-supplied store ID alone. |
| Products, variants, stock and mappings | Keep current records while connected. Default product history to 12 months. |
| Permitted search, prompt and click events | Use pseudonymous identifiers and redact before persistence. Default raw event retention to 30 days. |
| Orders, adjustments and attribution | Keep only necessary references, amounts, currency and item IDs. Exclude customer contact, address and payment details. Bound linkage retention to the documented reporting and refund window. |
| Aggregates, evidence, approvals and receipts | Default aggregates to 12 months. Define expiry for evidence and audit records. Show unavailable when exact counts or safe rollback cannot be reconstructed. |

Shorter required limits take precedence. Distinguish logout, store disconnect, staff removal and organization deletion. Apply deletion through backups on restore before reopening access.

## Delivery dependencies

Use issue dependencies alongside the original feature list. New issue numbers do not imply later priority. The release decision lives in [#46](https://github.com/DeepYV/acat/issues/46).

| Stage | Required work |
| --- | --- |
| Foundation | [#2](https://github.com/DeepYV/acat/issues/2), [#3](https://github.com/DeepYV/acat/issues/3), [#55](https://github.com/DeepYV/acat/issues/55) for isolation, roles and migrations. [#6](https://github.com/DeepYV/acat/issues/6), [#58](https://github.com/DeepYV/acat/issues/58), [#59](https://github.com/DeepYV/acat/issues/59) for durable work and tenant fairness. |
| Shopify onboarding | [#47](https://github.com/DeepYV/acat/issues/47), [#48](https://github.com/DeepYV/acat/issues/48), [#50](https://github.com/DeepYV/acat/issues/50), [#51](https://github.com/DeepYV/acat/issues/51), [#52](https://github.com/DeepYV/acat/issues/52), [#53](https://github.com/DeepYV/acat/issues/53), [#54](https://github.com/DeepYV/acat/issues/54) for workspace creation, identity, membership and recovery. |
| Data protection | [#56](https://github.com/DeepYV/acat/issues/56) and [#57](https://github.com/DeepYV/acat/issues/57) before live shopper collection. |
| Release verification | [#60](https://github.com/DeepYV/acat/issues/60), [#61](https://github.com/DeepYV/acat/issues/61), [#62](https://github.com/DeepYV/acat/issues/62), [#63](https://github.com/DeepYV/acat/issues/63) for accurate summaries, observability, restore drills and load tests. Complete these alongside [#35](https://github.com/DeepYV/acat/issues/35) and the feature checks in [#46](https://github.com/DeepYV/acat/issues/46). Benchmark targets are unverified until measured. |
| Standalone stores | [#49](https://github.com/DeepYV/acat/issues/49) before standalone access. Test with [#36](https://github.com/DeepYV/acat/issues/36) and [#40](https://github.com/DeepYV/acat/issues/40). |
| Commercial rollout | [#64](https://github.com/DeepYV/acat/issues/64) for usage limits, then [#65](https://github.com/DeepYV/acat/issues/65) for subscriptions. Keep billing optional during pilots. |
| Delegated support | [#66](https://github.com/DeepYV/acat/issues/66) before granting support staff access. |
