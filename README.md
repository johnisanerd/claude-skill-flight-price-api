# claude-skill-flight-price-api

A [Claude and agent skill](https://agentskills.io/specification) that collects current airfares by route, powered by the [Google Flights Actor](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

One call takes a route and date and returns structured fare rows plus route-level price insights (lowest price, price level, typical range). Compare fares across dates or airports, export a dataset, or poll a route on a schedule with bounded per-call cost. Current quotes, honestly framed: no forecasts, no reservations.

## Install

```bash
npx skills add johnisanerd/claude-skill-flight-price-api
```

The skill lives in the `apify-flight-price-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Flights API](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-google-flights-api](https://github.com/johnisanerd/claude-skill-google-flights-api)
