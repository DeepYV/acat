# acat

acat finds products missing from search, flags misleading AI recommendations, and helps stores fix catalogue errors and catch them when they return.

**Implementation plan** · [Release checklist](https://github.com/DeepYV/acat/issues/46) · [All issues](https://github.com/DeepYV/acat/issues)

Start with Shopify, one external search engine and one connected shopping assistant. The five features below define the MVP. Track verified progress in [#46](https://github.com/DeepYV/acat/issues/46).

## Five core features

| Feature | What the merchant sees | Implementation |
| --- | --- | --- |
| [#68](https://github.com/DeepYV/acat/issues/68) Compare product data | Where the same variant differs across the store, search index and assistant feed. Show evidence and flag data we cannot inspect. | [#73](https://github.com/DeepYV/acat/issues/73), [#74](https://github.com/DeepYV/acat/issues/74) |
| [#69](https://github.com/DeepYV/acat/issues/69) Find missing products | Which eligible products a shopper should have seen, which results we checked and why each product qualifies. | [#75](https://github.com/DeepYV/acat/issues/75) |
| [#70](https://github.com/DeepYV/acat/issues/70) Check AI recommendations | Which suggestions violate a shopper’s price, size, availability or other explicit requirements. Keep uncertain claims separate. | [#76](https://github.com/DeepYV/acat/issues/76) |
| [#71](https://github.com/DeepYV/acat/issues/71) Repair and verify | Which system needs a change, who approved it and whether the product appeared when we repeated the request on each affected channel. | [#77](https://github.com/DeepYV/acat/issues/77) |
| [#72](https://github.com/DeepYV/acat/issues/72) Catch recurring failures | When a previously fixed problem returns, what changed since the last successful check and who should investigate. | [#78](https://github.com/DeepYV/acat/issues/78) |

## Example

A shopper asks for a 4K monitor under ₹25,000. The store has one in stock. The search filter misses it, and the assistant recommends a ₹32,000 model.

acat checks the exact variants and finds that the store has the correct resolution but the search index is missing it. It flags the assistant’s budget violation separately. The merchant can route the mapping fix to the integration owner and repeat both checks. If search recovers but the assistant still exceeds the budget, the issue stays partially resolved. A later feed update that breaks the filter reopens the original finding.

## Build order

1. **Prove access early.** Run [#73](https://github.com/DeepYV/acat/issues/73) alongside the foundation in [#1](https://github.com/DeepYV/acat/issues/1)–[#7](https://github.com/DeepYV/acat/issues/7). Record exactly which provider data can be read, changed and replayed. Missing access means unknown.
2. **Start read-only.** Sync automatically ([#8](https://github.com/DeepYV/acat/issues/8)–[#13](https://github.com/DeepYV/acat/issues/13)). Capture permitted requests ([#14](https://github.com/DeepYV/acat/issues/14)–[#18](https://github.com/DeepYV/acat/issues/18)) and establish field ownership and live baselines ([#23](https://github.com/DeepYV/acat/issues/23)–[#26](https://github.com/DeepYV/acat/issues/26)). Build [#74](https://github.com/DeepYV/acat/issues/74)–[#76](https://github.com/DeepYV/acat/issues/76) against merchant-reviewed examples.
3. **Publish safely.** Reuse evidence, approval, conflict protection and rollback ([#27](https://github.com/DeepYV/acat/issues/27)–[#33](https://github.com/DeepYV/acat/issues/33), [#44](https://github.com/DeepYV/acat/issues/44), [#45](https://github.com/DeepYV/acat/issues/45)). Build [#77](https://github.com/DeepYV/acat/issues/77) and [#78](https://github.com/DeepYV/acat/issues/78). Provide a manual task when a safe write is unavailable.
4. **Verify on a real configuration.** Run [#35](https://github.com/DeepYV/acat/issues/35), attach evidence to [#46](https://github.com/DeepYV/acat/issues/46) and publish the supported provider combination. Extend to WooCommerce ([#36](https://github.com/DeepYV/acat/issues/36)–[#39](https://github.com/DeepYV/acat/issues/39)) and custom stores ([#40](https://github.com/DeepYV/acat/issues/40)–[#43](https://github.com/DeepYV/acat/issues/43)) after the Shopify checks pass.

## Supporting analytics

Search demand and coverage ([#21](https://github.com/DeepYV/acat/issues/21), [#22](https://github.com/DeepYV/acat/issues/22), [#34](https://github.com/DeepYV/acat/issues/34)) help merchants prioritize problems. Order and refund tracking ([#19](https://github.com/DeepYV/acat/issues/19), [#20](https://github.com/DeepYV/acat/issues/20)) is optional. The five features work without order access. When enabled, count each attributed order once. Historical sales do not establish the revenue caused by a fix.

Only authorized integrations expose shopper prompts. An external AI referral cannot reveal the private conversation. Keep results outside the inspected window distinct from confirmed index omissions.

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

Use issue dependencies alongside the five core features. New issue numbers do not imply later priority. The release decision lives in [#46](https://github.com/DeepYV/acat/issues/46).

| Stage | Required work |
| --- | --- |
| Foundation | [#2](https://github.com/DeepYV/acat/issues/2), [#3](https://github.com/DeepYV/acat/issues/3), [#55](https://github.com/DeepYV/acat/issues/55) for isolation, roles and migrations. [#6](https://github.com/DeepYV/acat/issues/6), [#58](https://github.com/DeepYV/acat/issues/58), [#59](https://github.com/DeepYV/acat/issues/59) for durable work and tenant fairness. |
| Shopify onboarding | [#47](https://github.com/DeepYV/acat/issues/47), [#48](https://github.com/DeepYV/acat/issues/48), [#50](https://github.com/DeepYV/acat/issues/50), [#51](https://github.com/DeepYV/acat/issues/51), [#52](https://github.com/DeepYV/acat/issues/52), [#53](https://github.com/DeepYV/acat/issues/53), [#54](https://github.com/DeepYV/acat/issues/54) for workspace creation, identity, membership and recovery. |
| Data protection | [#56](https://github.com/DeepYV/acat/issues/56) and [#57](https://github.com/DeepYV/acat/issues/57) before live shopper collection. |
| Release verification | [#60](https://github.com/DeepYV/acat/issues/60), [#61](https://github.com/DeepYV/acat/issues/61), [#62](https://github.com/DeepYV/acat/issues/62), [#63](https://github.com/DeepYV/acat/issues/63) for accurate summaries, observability, restore drills and load tests. Complete these alongside [#35](https://github.com/DeepYV/acat/issues/35) and the feature checks in [#46](https://github.com/DeepYV/acat/issues/46). Benchmark targets are unverified until measured. |
| Standalone stores | [#49](https://github.com/DeepYV/acat/issues/49) before standalone access. Test with [#36](https://github.com/DeepYV/acat/issues/36) and [#40](https://github.com/DeepYV/acat/issues/40). |
| Commercial rollout | [#64](https://github.com/DeepYV/acat/issues/64) for usage limits, then [#65](https://github.com/DeepYV/acat/issues/65) for subscriptions. Keep billing optional during pilots. |
| Delegated support | [#66](https://github.com/DeepYV/acat/issues/66) before granting support staff access. |
