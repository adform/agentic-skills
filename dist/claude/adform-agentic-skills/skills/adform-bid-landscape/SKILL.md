---
name: adform-bid-landscape
description: >-
  RTB bid-landscape forecast for the Adform FLOW DSP. Shows the CPM-versus-win-rate curve for an RTB line item —
  auction win share at each CPM and the reachable unique cookies and bid requests. Trigger on
  "what CPM do I need to win X percent of auctions", "bid landscape", "win rate at this CPM",
  "is my bid high enough", "how many cookies can this line item reach".
  For plan-level impressions and KPIs use adform-reach-forecast; for observed recent volume use
  adform-past-traffic. Read-only.
---

# Adform bid landscape

The CPM-versus-win-rate curve for an RTB line item: what share of auctions you win at each CPM,
plus reachable cookies and requests. Use this to answer "what CPM do I need to win X%". Read-only.

IDs for geo/device/content filters can be resolved via adform-classifier-lookup.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_execute(query, variables)` to run and
`graphql_validate` to check a query first. Always validate before executing. The queries below are
**illustrative examples** — if a field or input shape isn't shown, or a query fails validation,
discover the current schema with `graphql_search` (lighter, preferred) and fall back to
`graphql_introspect` one call at a time with ≥2s between calls for complex input types, enum
values, or union/interface resolution.

---

## Building the input

`rtbLineItemForecasting(lineItem: ForecastingRtbLineItemInput!)` needs a complete line-item
shape. Build it by reading the live line item first, then mirroring its targeting, inventory,
pricing, periods, and environments into the input.

## Method

1. Read the live line item using `rtbLineItem(id:)` (the `id` is the RTB setup ID from `rtbLineItems()`, not the placement ID) to get current targeting, inventory, and pricing. A line item ID from the user is the placement ID, so resolve it first (see "Resolve a line item ID" in adform-line-items)
2. Mirror the complete line item structure into the `ForecastingRtbLineItemInput` payload
3. Run `rtbLineItemForecasting` with the mirrored input
4. Pair the `bidlandscape.cpms` and `bidlandscape.winRates` arrays by index to read the CPM-vs-win-rate curve

## Inline execute examples

### Read the live line item

```graphql
{
  rtbLineItem(id: "99999") {
    id name environments orderId campaignId
    inventories { id buyingType deals { id bidPrice } }
    targetings { id name bidMultiplier }
    categories { contextual { providerId ids } }
  }
  contextualTargetingProviders { providers { id } }
}
```

Always include `contextualTargetingProviders { providers { id } }` in the same operation as
`rtbLineItem(id:)`, even if you change the other fields.

The forecasting input (`ForecastingRtbLineItemCategoriesInput`) accepts IAB and mobile categories
only. When `categories.contextual` is set, tell the user the forecast does not include contextual
targeting and will overstate reachable supply.

### Run the forecast

```graphql
{
  rtbLineItemForecasting(lineItem: {
    name: "Forecast"
    campaignId: "22222"
    placementId: "88888"          # the line item ID the trader sees, not the RTB setup ID
    periods: [{ start: "2026-07-01", end: "2026-07-31" }]
    pricing: { cpm: { price: 2.5 } }
    inventories: [{ id: "42", buyingType: openExchange }]
    targetings: [{ name: "All users" }]
    environments: [web]
    # mirror the rest of the targeting and inventory from the live line item
  }) {
    bidlandscape {
      cpms
      winRates
      currency
      exact { cpm winRate }
    }
    cookies
    requests
  }
}
```

`name`, `campaignId`, `placementId`, `periods`, `pricing`, `inventories`, `targetings` and
`environments` are all required. The values above are placeholders: fill each one from the
live line item.

`bidlandscape.cpms` and `bidlandscape.winRates` are parallel arrays — pair index N of `cpms`
with index N of `winRates` to read the curve. `bidlandscape.exact` gives the win rate at the
line item's own CPM. `cookies` and `requests` are the reachable unique cookies and bid
requests over the forecast period.

**Currency.** `bidlandscape.currency` is the currency of the `cpms` values;
`rtbLineItemForecasting` takes no `currencyCode` argument. Label every CPM figure with that
currency. If `currency` comes back empty, the values are in the parent campaign's currency —
resolve it from `campaigns { currency }` for the `campaignId` you passed. Never present a bare
CPM number, and never compare a CPM recommendation against a deal floor price without first
confirming both are in the same currency (deal `currencyCode` is independent — see
adform-inventory-deals).

---

## Presenting

Lead with the actionable answer: the bid cap needed to hit the trader's target win rate
(interpolate the curve), then show the full curve as context, and the reachable cookies and
requests for inventory sizing. State that forecasts are estimates and cross-check with
adform-past-traffic if volume looks unexpected.

**Important — check the pricing model first.** The bid landscape returns CPM values, but the
line item's buying type determines which cap the trader should adjust. Read the line item's
buying type before recommending a change. For example, a CPC line item has Max eCPC as the
primary cap and Max CPM as a safety ceiling — recommending a CPM increase when the eCPC is the
binding constraint will not help. See the pricing model table in adform-line-items.

---

## Supplementary: bid reason context via mcpStats

After sizing the CPM needed to win the target share of auctions, cross-check
with a mcpStats bid reason query. This shows whether current losses are
primarily price-driven (the bid landscape addresses this) or driven by other
factors (creative audit, targeting, budget) that a CPM increase alone will not
fix. Validated query:

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { bidReason { name } }
      metrics {
        rtbBids
        lostBids
        bidReasonCount
        impressions
        rtbWinRate
      }
    }
    rows(
      filter: {
        date: { from: "2026-06-01", to: "2026-06-30" }
        advertiser: { ids: ["11111"] }
      }
      paging: { offset: 0, limit: 50 }
      sort: [{ column: 0, direction: desc }]
    )
  }
}
```

If the dominant bid reason is price-floor-related, the bid landscape CPM
recommendation is the primary fix. If non-price reasons dominate, flag them
to the trader alongside the CPM recommendation so they are not surprised that
raising the bid alone does not resolve the win rate shortfall.

If the bid reason query fails at run time, use the loss rate by inventory source instead:

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { rtbInventorySource { name } }
      metrics { rtbBids rtbLostBids rtbLossRate rtbWinRate impressions }
    }
    rows(
      filter: {
        date: { from: "2026-06-01", to: "2026-06-30" }
        lineItem: { ids: ["67890"] }
      }
      paging: { offset: 0, limit: 50 }
      sort: [{ column: 1, direction: desc }]
    )
  }
}
```

`rtbLossRate` (lost bids ÷ bids, sampled) and `rtbWinRate` are fractions. A high loss rate
concentrated on one inventory source suggests that exchange's floor sits above the current bid,
which is the case the bid landscape addresses.
