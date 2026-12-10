---
name: adform-standard-reports
description: >-
  Standard client reports for the Adform FLOW DSP, built with mcpStats. Produces 14 ready-made
  reports with fixed dimensions and metric settings: Display Performance, RTB Performance,
  Display Post Tracking, Campaign Delivery, Campaign in Time, Costs, Technical Performance,
  Campaign Geography, Search Engine Performance, Viewability Measurements, Engagements, Banner
  Heat Map, All Traffic Sources and Channels. Trigger on "build the display performance report",
  "standard report for campaign X", "costs report", "campaign geography report", "technical
  performance report", "viewability measurements report", "engagements report", "banner heat map",
  "traffic sources report", "channels report", "campaign delivery report", "campaign in time".
  For ad hoc breakdowns use adform-stats-performance; for pacing verdicts use adform-pacing-check.
  Read-only.
---

# Adform standard reports

Produces the 14 standard reports on request. Each report has fixed sheets (one dimension per
sheet) and a fixed set of metrics with fixed settings, so the same report gives the same
figures every time it is run. Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_validate` on every query before
`graphql_execute`. Keep calls sequential (~1–2s apart), one sheet per call.

Before running a report, settle two inputs:

- **Period.** `date` is required in every `mcpStats` filter. If the user gives no period, use
  the previous calendar month and say so.
- **Scope.** Filter by `campaign: { ids: [...] }` or `advertiser: { ids: [...] }`. Resolve names
  to IDs with adform-buyer-entity-resolver first. Without a scope the report covers every
  campaign the user can see.

---

## How the reports are built

- **One sheet, one call.** The primary sheet is marked in each report. To produce another
  sheet, swap the dimension block and keep the metrics and filter identical.
- **Leaves are column indexes.** In `columns { ... }` every leaf returns the index of its
  column in `rows`. Read `rows` positionally: dimensions first, in declaration order, then
  metrics.
- **Rates come back as fractions.** CTR, COV, viewable rate, win rate, measurable rate,
  new visits, bounce rate and the other percentage metrics return a fraction: `0.73` is 73%.
  Multiply by 100 before presenting. A rate above 1 across many rows is the sign a metric is
  already a percentage; check before converting it.
- **Aliases keep repeated metrics apart.** Where a report uses one metric twice with different
  settings (for example Tracked Ads and Unique Tracked Ads), the query aliases them.
- **Currency.** Reports with cost figures add `campaign { currencyName }` so every amount can be
  labelled. Never sum costs across currencies.
- **`totals`** sums every row of the result, not only the current page. Use it for the summary
  row.

COV (%) is Adform's conversion rate: conversions divided by clicks. Label the column
"COV (conversion rate, %)" so readers who know it as CVR recognise it.

If `graphql_execute` answers `Request dimension/metric combination is not valid`, the sheet's
dimension does not support one of the metrics. Report which sheet failed; do not swap in a
different metric.

---

## Performance evaluation

### 1. Display Performance

Sheets: Campaign Type `campaign { type }` · **Campaign `campaign { name id }` (primary)** ·
Media `media { name }` · Line Item `lineItem { name }` · Banner/Ad group `banner { name }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { name id } }
      metrics {
        trackedAds: impressions(adUniqueness: all, dataSource: adform)
        uniqueTrackedAds: impressions(adUniqueness: campaignUnique, dataSource: adform)
        viewImpressionsPercentIAB
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        conversions(conversionType: allConversionTypes, adInteraction: all, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        sales: salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Unique Tracked Ads · Viewable Rate (IAB, %) · Clicks · CTR (%) ·
Conversions · COV (%) · Sales

### 2. RTB Performance

Sheets: **Campaign `campaign { name id }` (primary)** · Line Item `lineItem { name }` ·
RTB Inventory Source `rtbInventorySource { name id }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { name id currencyName } }
      metrics {
        impressions(dataSource: adform, adUniqueness: all)
        cost(costDataSource: adform, costType: rtb)
        rtbWinRate(adUniqueness: all)
        ctr(dataSource: adform, adUniqueness: all)
        ecpm(dataSource: adform, adUniqueness: all, costType: rtb)
        ecpc(dataSource: adform, adUniqueness: all, costType: rtb)
        ecpa(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, costType: rtb)
        ecpmv(adUniqueness: all, costType: rtb)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · RTB Cost · Win Rate (%) · CTR (%) · eCPM · eCPC · eCPA · eCPMV.
All cost figures use `costType: rtb`; say so in the report.

### 3. Display Post Tracking

Sheets: **Campaign `campaign { name id }` (primary)** · Media `media { name }` ·
Line Item `lineItem { name }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { name id } }
      metrics {
        impressions(dataSource: adform, adUniqueness: all)
        clicks(adUniqueness: all)
        visits(adInteraction: all)
        leadsPostImpression: conversionsSpecs(adInteraction: postImpression, visitUniqueness: noRepeat)
        leadsPostClick: conversionsSpecs(adInteraction: postClick, visitUniqueness: noRepeat)
        salesPostImpression: salesSpecs(adInteraction: postImpression, visitUniqueness: noRepeat)
        salesPostClick: salesSpecs(adInteraction: postClick, visitUniqueness: noRepeat)
        ctr(adUniqueness: all, dataSource: adform)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Clicks · Visits · Leads P/I · Leads P/C · Sales P/I · Sales P/C · CTR (%)

### 4. Campaign Delivery

Sheet: **Line Item with Buy Type `lineItem { name buyType }` (primary)**

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { lineItem { name buyType } }
      metrics {
        booked(mpCalculationTime: reportingPeriod)
        delivered
        overdeliveredPercent(mpCalculationTime: reportingPeriod)
        ctr(adUniqueness: all)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Booked · Delivered · Over/Underdelivered (%) · CTR (%) · Conversions · Sales · COV (%)

Booked and Delivered are counted in the line item's buy type (impressions, clicks, days and so
on), so always show Buy Type beside them. RTB line items have no booked volume: they show 0
booked, and the over/underdelivery figure is not meaningful for them. Say so instead of
reporting it.

### 5. Campaign in Time

Sheets: **Week `date { week }` (primary)** · Month `date { month }` · Weekday `date { weekday }` ·
Date `date { date }` · Hour `date { hour }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { date { week } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
        viewImpressionsPercentIAB
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
      sort: [{ column: 0, direction: asc }]
    )
  }
}
```

Columns: Tracked Ads · Clicks · CTR (%) · Conversions · COV (%) · Sales · Viewable Rate (IAB, %).
For a period that spans a year boundary, use `date { yearWeek }` or `date { yearMonth }` so
weeks and months from different years do not merge.

### 6. Costs

Sheets: **Media `media { name }` (primary)** · Buy Type `lineItem { buyType }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { media { name } campaign { currencyName } }
      metrics {
        deliveredPercent(mpCalculationTime: total)
        cost(costType: maxCost)
        ecpm(adUniqueness: all, costType: maxCost, dataSource: adform)
        ecpc(adUniqueness: all, costType: maxCost, dataSource: adform)
        ecpa(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, costType: maxCost)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
        roi(costType: maxCost, visitUniqueness: noRepeat, adInteraction: all, costDataSource: adform)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
      sort: [{ column: 3, direction: desc }]
    )
  }
}
```

Columns: Delivered (%) · Cost · eCPM · eCPC · eCPA · Conversions · Sales · ROI (%).
Sort by Cost, highest first: the sort column is Cost's index (3 here, after the two dimension
columns and Delivered). All cost figures use `costType: maxCost`, which matches the Cost column
in FLOW standard reporting.

### 7. Technical Performance

Sheets: Device Type `deviceType { name }` · **Browser `browser { name }` (primary)** ·
Screen Resolution `screenSize { resolution }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { browser { name } }
      metrics {
        impressions(adUniqueness: all)
        clicks(adUniqueness: all)
        ctr(adUniqueness: all)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
        viewImpressionsPercentIAB
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Clicks · CTR (%) · Conversions · COV (%) · Sales · Viewable Rate (IAB, %)

### 8. Campaign Geography

Sheets: Continent `continent { name }` · **Country `country { name }` (primary)** ·
Region `region { name }` · City `city { name }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { country { name } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
        viewImpressionsPercentIAB
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Clicks · CTR (%) · Conversions · COV (%) · Sales · Viewable Rate (IAB, %)

### 9. Search Engine Performance

Filter: search campaigns only, `campaign: { types: [search] }`.

Sheets: **Campaign `campaign { name id }` (primary)** · Media `media { name }` ·
Ad group `banner { name }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { name id currencyName } }
      metrics {
        impressions(dataSource: se)
        clicks(dataSource: se)
        ctr(dataSource: se)
        seAvgCPC
        conversionsSpecs(adInteraction: all, visitUniqueness: noRepeat)
        seCPA(adInteraction: all, visitUniqueness: noRepeat)
      }
    }
    rows(
      filter: {
        date: { from: "2026-11-01", to: "2026-11-30" }
        advertiser: { ids: ["11111"] }
        campaign: { types: [search] }
      }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Clicks · CTR (%) · Avg. CPC · Conversions · eCPA. Impressions, clicks and
CTR come from the search engine (`dataSource: se`); conversions are tracked by Adform.

---

## Branding evaluation

### 10. Viewability Measurements

Sheets: Campaign Type `campaign { type }` · **Campaign `campaign { name id }` (primary)** ·
Media `media { name }` · Line Item `lineItem { name }`. Banner/Ad group `banner { name }` is
always added as a second dimension.

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { name id currencyName } banner { name } }
      metrics {
        impressions(adUniqueness: all)
        viewImpressionsPercentIAB
        avgViewabilityTime
        ecpmv(viewSettings: viewSettings1, adUniqueness: all, costType: maxCost)
        avgMouseoverTime
        measurableImpressionsPercent
        ctr
        cov
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Viewable Rate (IAB, %) · Avg. Viewability Time (sec) · eCPMV ·
Avg. Mouse Over Time (sec) · Measurable (%) · CTR (%) · COV (%)

### 11. Engagements

Sheets: **Banner `banner { name }` (primary)** · Tag `tag { name }`. Event `event { name }` is
always added as a second dimension.

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { banner { name } event { name } }
      metrics {
        events(eventType: all, adUniqueness: all)
        uniqueEvents: events(adUniqueness: bannerUnique, eventType: all)
        engagements(adUniqueness: all)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Events · Unique Events · Engagements. Engaging impressions, engagement rate, tracked
ads, clicks and CTR are not part of this report: they cannot be combined with the Event
dimension.

### 12. Banner Heat Map

Sheet: **Banner `banner { name type size }` (primary)**: banner name, with banner type and
banner size always added.

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { banner { name type size } }
      metrics {
        impressions(adUniqueness: all)
        mouseovers
        clicks(adUniqueness: all)
        conversionsSpecs(adInteraction: all, visitUniqueness: noRepeat)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
        viewImpressionsPercentIAB
        ctr
        cov
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Mouse Overs · Clicks · Conversions · Sales · Viewable Rate (IAB, %) ·
CTR (%) · COV (%)

---

## Traffic evaluation

### 13. All Traffic Sources

Sheets: **Referrer Type `referrer { type }` (primary)** · Campaign `campaign { name id }` ·
Media `media { name }` · Line Item `lineItem { name }` · Banner/Ad group `banner { name }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { referrer { type } }
      metrics {
        visits(adInteraction: all, pageCategory: allPages)
        newVisitsPercent(adInteraction: all)
        bounceRate(adInteraction: all)
        avgVisitDuration(adInteraction: all)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Visits · New Visits (%) · Bounce Rate (%) · Avg. Time on Site (sec) · Conversions ·
COV (%) · Sales. Referrer types are Direct Traffic, Referring Site, Natural Search, Campaign and
Social Media.

### 14. Channels

Sheets: Campaign Type `campaign { type }` · **Campaign `campaign { name id }` (primary)** ·
Media `media { name }` · Line Item `lineItem { name }` · Banner/Ad group `banner { name }`

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { name id } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        viewImpressionsPercentIAB
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        salesSpecs(adInteraction: all, visitUniqueness: noRepeat)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

Columns: Tracked Ads · Viewable Rate (IAB, %) · Clicks · CTR (%) · Conversions · COV (%) · Sales

---

## Presenting

- Title the report with its name, the period and the scope (advertiser or campaigns).
- One table per sheet, primary sheet first. Use the column names listed under each report.
- Convert every fractional rate to a percentage with one or two decimals.
- Put the `totals` row at the bottom of each table. Recompute nothing that `totals` already
  gives.
- Label every cost with its currency and state the cost type used (`rtb` for RTB Performance,
  `maxCost` for Costs and Viewability Measurements).
- When `totalRowCount` exceeds the page size, page with `offset` until every row is read, or say
  the table shows the top rows only.
- If a sheet returns no rows, say so. Never fill a table with estimated figures.
