# Actor index: flight price API

The primary Actor for this skill, plus travel Actors worth chaining. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Flights | Current airfares by route as structured rows | `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search` | community | Pay per page (default 1 page per call, a few cents). price_insights gives lowest_price, price_level, typical_price_range when Google shows them. Poll on a schedule for monitoring. |

## Chain with other travel Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Hotel prices for the same trip | `johnvc/google-hotels-search-scraper` | Fare + stay budget in one report. |
| Cheapest destinations from a home airport | `johnvc/google-travel-explore-api` | Budget-first destination feed. |
| Full flight detail beyond fares | same Actor, see the Google Flights API skill | Booking links, multi-city, filters. |

## How to extend

1. Search candidates: `apify actors search "flight price" --json --limit 20 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --input --json 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
