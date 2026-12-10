---
name: adform-campaign-performance
description: >-
  Campaign performance overview for Adform FLOW DSP. Portfolio-level view of campaigns
  including spend, pacing, projected delivery, budget deviation, and — via mcpStats —
  actual performance metrics such as CTR, viewability rate, video completion, eCPM, and
  booked versus delivered. For delivery health issues use adform-delivery-health; for full
  dimensional reporting use adform-stats-performance; for the ready-made standard reports
  use adform-standard-reports; for unique reach and frequency use adform-reach-frequency.
---

# Campaign Delivery Overview

Portfolio-level campaign delivery metrics including spend, pacing, projected delivery, and budget
deviation across all campaigns for an advertiser.

## Metrics availability

**Delivery indications** (from `campaignDeliveryIndications`):
- Current spend and budget utilization
- Pacing status and delivery projections
- Budget deviation and flight progress
- Delivery schedule status

**Performance metrics** (from `mcpStats`):
- Impressions, clicks, CTR, eCPM, cost
- Viewability rate (IAB), viewable impressions
- Video completion rate, video starts
- Conversions, eCPA, sales
- Booked versus delivered units and over- or under-delivery percentage, per line item
- Breakdowns by country, device, environment and inventory source

For a portfolio-level delivery sweep use the delivery indications pattern below.
For performance metrics add an `mcpStats` call scoped to the same advertiser and
date range — see adform-stats-performance for the full query reference.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_execute` to run queries. Use `graphql_search` to
look up field names; use `graphql_introspect` for complex nested types. Keep calls sequential
(~1–2s apart).

## The pattern

1. Resolve the advertiser: `advertisers(search: "name")` → get advertiser ID
2. List campaigns: `campaigns(advertisers: "$advertiserId")` → get all campaign IDs and names
3. Pull delivery per campaign: `campaignDeliveryIndications(id:)` — one call per campaign
4. Assemble, sort, and present client-side

---

## Step 1 — List campaigns

```graphql
{
  campaigns(
    advertisers: "11111"
    limit: 50
    offset: 0
  ) {
    campaigns { id name status startDate endDate budget currency }
    totalCount
  }
}
```

## Step 2 — Campaign delivery indications

Run once per campaign ID. Returns the active budget flight state.

```graphql
{
  campaignDeliveryIndications(id: "12345") {
    status
    goalType
    effectiveFlightTotalGoal
    effectiveFlightCurrentDelivery
    effectiveFlightProjectedDelivery
    effectiveFlightRemainingDelivery
    effectiveFlightDeviationPercentage
    effectiveFlightTotalCost
    effectiveFlightDailyCost
    effectiveBudgetFlightStartDate
    effectiveBudgetFlightEndDate
  }
}
```

No data from these lookups does not mean the campaign has no delivery. See "When campaign or
order delivery returns no data" in adform-pacing-check.

**Field reference**
- `goalType`: `Money` | `Impressions` | `Clicks` | `Unlimited`
- `status`: `Active` | `ScheduleGap` | `Finished`
- `effectiveFlightDeviationPercentage` — negative = under-delivering; positive = over-delivering
- `effectiveFlightTotalCost` — monetary spend regardless of goalType

Delivery-indication costs carry **no currency field and no `costType`
argument** — they are expressed in the campaign's own currency. Take the
currency from `campaigns { currency }` in Step 1 and label every figure with
it. These are not `mcpStats` metrics, so the `costType` guidance does not
apply to them; do not reconcile them line-for-line against an `mcpStats`
`cost` figure without first establishing which `costType` the latter used.

## Step 3 — Daily trend (optional)

For a day-by-day spend view across multiple campaigns (max 30-day window):

```graphql
{
  campaignDailyDeliveryIndications(
    ids: ["12345", "67890", "24680"]
    from: "2026-06-01"
    until: "2026-06-11"
  ) {
    id
    deliveryDate
    deliveryIndications {
      effectiveFlightTotalCost
      effectiveFlightDailyCost
      effectiveFlightDeviationPercentage
      status
    }
  }
}
```

## Step 4 — Performance metrics per campaign (mcpStats)

Retrieve CTR, viewability, and cost efficiency metrics for the same campaign
set and date range. Validated query:

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { date { date } campaign { id name currencyName } }
      metrics {
        impressions
        clicks
        ctr
        cost(costType: rtb)
        ecpm(costType: rtb)
        viewImpressionsIab
        viewImpressionsPercentIAB
        videoCompleteCount
        videoCompletionRate
        conversions
      }
    }
    rows(
      filter: {
        date: { from: "2026-06-01", to: "2026-06-30" }
        campaign: { ids: ["12345"] }
      }
      paging: { offset: 0, limit: 100 }
      sort: [{ column: 0, direction: asc }]
    )
  }
}
```

Merge the mcpStats result with delivery indications client-side using campaign
ID as the join key. `campaign { name }` labels each row, so no separate name
lookup is needed for the performance table. Rates such as `ctr` and
`viewImpressionsPercentIAB` come back as fractions (`0.73` is 73%).

> **Cost reporting rules.** `cost` and the eCP* metrics take a `costType`
> argument with no documented default, and `mcpStats` returns costs in campaign
> currency only. Always select `campaign { currencyName }`, always label the
> currency, and always state which `costType` you applied — `rtb` above. Never
> sum costs across campaigns in different currencies. `mcpStats` accepts at
> most 10 metrics per query. See the canonical cost reference in
> adform-stats-performance.

---

## Presenting

Table with one row per campaign: name, goal type, flight dates, budget goal, current spend,
projected spend, deviation %, and status. Include an account totals row. Flag campaigns with
deviation below −20% as under-delivering and above +10% as approaching overspend. Sort by
deviation ascending to surface the largest gaps first.

For creative trafficking checks use adform-creative-discrepancy-audit. For detailed reporting
use adform-reporting.
