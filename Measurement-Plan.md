# Measurement and Conversion Tracking Plan

## Before launch
- Install Google tag / configure Google Tag Manager as appropriate.
- Link Google Ads with GA4 where relevant.
- Configure ecommerce events and verify event parameters.
- Mark `purchase` as the primary conversion action.
- Treat `add_to_cart` and `begin_checkout` as secondary diagnostic actions unless the business has a deliberate alternative objective.
- Pass transaction ID and purchase value/currency correctly; avoid duplicate purchase events.
- Test using Tag Assistant / GA4 DebugView and complete a test checkout if possible.
- Publish a clear privacy policy and consent experience appropriate to applicable laws and platform requirements.

## Suggested event map
| Event | Trigger | Use |
|---|---|---|
| view_item_list | Collection listing viewed | Product discovery |
| select_item | Product clicked | Product interest |
| view_item | Product page viewed | Product consideration |
| add_to_cart | Item added to cart | Shopping intent |
| begin_checkout | Checkout started | Checkout intent |
| purchase | Order completed | Primary sales conversion |

## Reporting cadence
- Daily during first 3 days: spend, disapprovals, tracking, broken links.
- Weekly: search terms, CTR, CPC, conversion rate, CPA, product/device/location splits.
- Monthly: purchases, revenue, ROAS, budget allocation and test learnings.

## Reporting template
| Date range | Spend | Impressions | Clicks | CTR | Purchases | Revenue | CPA | ROAS | Key learning |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| To be filled after campaign launch | | | | | | | | | |
