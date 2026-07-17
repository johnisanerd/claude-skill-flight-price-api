# Gotchas: flight price API (johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search)

Cost guardrails, error recovery, and monitoring-specific quirks. The agent reads this on demand when building inputs or when a poll fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: about $0.01 setup per run, about $0.02 per page of flight results processed, plus negligible per-result and start fees. Leave `fetch_booking_options` off for price work; it bills about $0.02 per booking option and adds nothing to fare rows. Confirm the live price on the Store card or with `apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --json --user-agent apify-awesome-skills/apify-flight-price-api 2>/dev/null` (look at `pricingInfo`).

Monitoring math (default `max_pages` 1, about $0.03 per call):

- One route, daily poll: about $0.90 per month.
- 20-route daily fare board: about $18 per month; state the number before scheduling.
- Date-grid scans (one route across 30 dates) cost about $0.90 per scan; fine ad hoc, expensive hourly.

Suggested confirmation thresholds:

- Estimated monthly cost over $5: state the monthly number before scheduling.
- Estimated monthly cost over $20: get explicit confirmation.
- Always present cost as "around $X", not a guarantee.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| No price_insights in output | Google does not show insights for that route or date | Expected; use the fare rows, note the gap. |
| Fares differ between polls | Airline repricing | Normal; log crawl time per row and report ranges. |
| Empty dataset | Bad IATA code or past date | Codes are IATA; dates YYYY-MM-DD in the future. |
| Wrong-market prices | Currency and country mismatch | Set `currency`, `gl`, `hl` together. |

## Monitoring-specific notes

- Output shape: one dataset item per page; fares are nested in the item's `all_flights` array. Flatten client-side.
- Key stored rows by route + date + crawl timestamp; custom fare logs are built by YOUR polls. Google's own `price_insights.price_history` series, when present, covers only a recent window.
- One Apify Schedule per route keeps datasets clean and dedupe trivial.
- Never promise forecasts. `price_insights.price_level` says whether the current fare is low, typical, or high for the route; that is a present-tense read.
- For alert-style outcomes, compare the newest poll against the previous one client-side and notify on threshold crossings.
