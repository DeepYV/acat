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
