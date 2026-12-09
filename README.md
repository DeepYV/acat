# acat

acat helps Shopify merchants find products missing from search, catch incorrect AI recommendations and check that fixes keep working.

[Start here · MVP release checklist](https://github.com/DeepYV/acat/issues/46)

## Five features

1. **Compare product data** ([#68](https://github.com/DeepYV/acat/issues/68)). Find differences between Shopify, the search index and the shopping assistant’s feed.
2. **Find missing products** ([#69](https://github.com/DeepYV/acat/issues/69)). Show which eligible variants were missing from a shopper’s results and why they qualified.
3. **Check AI recommendations** ([#70](https://github.com/DeepYV/acat/issues/70)). Flag suggestions that contradict the shopper’s requirements. Mark missing evidence as unknown.
4. **Repair and verify** ([#71](https://github.com/DeepYV/acat/issues/71)). Show the evidence, get merchant approval and repeat the original search on each affected channel.
5. **Catch recurring failures** ([#72](https://github.com/DeepYV/acat/issues/72)). Alert the merchant when a verified fix stops working.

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
