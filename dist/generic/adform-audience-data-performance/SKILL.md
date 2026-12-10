---
name: adform-audience-data-performance
description: >-
  Audience data performance for the Adform FLOW DSP, from mcpStats. Shows how campaigns performed
  for each DMP data provider and audience segment used in RTB buying or in creatives, for each
  identity data provider, and for each RTB audience, next to the DMP data cost. Trigger on "which
  audience segments performed", "data provider performance", "is the third-party data worth it",
  "DMP data cost by segment", "segment performance", "audience performance", "which RTB audience
  drives conversions", "cost of audience data". For finding segments to buy use
  adform-audience-discovery; for stale or unused first-party segments use
  adform-segment-governance. Read-only.
---

# Adform audience data performance

Which audience data earned its cost? Breaks delivery and results down by DMP data provider,
DMP segment, identity data provider and RTB audience, next to the DMP data cost. Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_validate` before `graphql_execute`. Keep calls
sequential (~1–2s apart). `date` is required in every filter; if the user gives no period, use
the previous calendar month and say so. Resolve names to IDs with adform-buyer-entity-resolver.

---

## The dimensions

| Dimension | Groups data by |
|---|---|
| `dmpDspDataProvider { ids name }` | DMP data providers whose data was used in RTB to win the impression |
| `dmpDspSegment { ids name source }` | DMP audiences used (included or excluded) in RTB to win the impression; `source` is original, ID Fusion or audience extension |
| `dmpRotatorDataProvider { ids name }` | DMP data providers whose data was used in creatives to show the impression |
| `dmpRotatorSegment { ids name source }` | DMP segments used in creatives to show the impression |
| `crossDeviceDataProvider { name }` | Identity data providers whose algorithms connect identifiers of the same user |
| `rtbAudience { name }` | The RTB audience selected in the line item's targeting step |

Data cost metrics: `dmpDspDataCost` (DMP data spent to win impressions in RTB) and
`dmpRotatorsDataCost` (DMP data spent to show impressions in creatives).

Rows where the provider or segment reads `n/a` are impressions bought without DMP data. Keep
them in the table as the baseline to compare segments against.

---

## 1. RTB data providers and segments

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions {
        dmpDspDataProvider { name }
        dmpDspSegment { name source }
        campaign { currencyName }
      }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cost(costType: rtb)
        dmpDspDataCost
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
      sort: [{ column: 4, direction: desc }]
    )
  }
}
```

## 2. Data used in creatives

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions {
        dmpRotatorDataProvider { name }
        dmpRotatorSegment { name source }
        campaign { currencyName }
      }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        dmpRotatorsDataCost
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

## 3. RTB audiences

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { rtbAudience { name } campaign { currencyName } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
        cov(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, dataSource: adform)
        cost(costType: rtb)
        ecpa(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, costType: rtb)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

## 4. Identity data providers

```graphql
{
  mcpStats {
    totalRowCount
    columns {
      dimensions { crossDeviceDataProvider { name } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        conversionsSpecs(conversionType: allConversionTypes, adInteraction: all, visitUniqueness: noRepeat, pageCategory: allPages)
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

---

## Method

1. Run query 1 (and query 2 if the campaign uses data in creatives) for the period.
2. For each segment, derive data cost per thousand impressions: data cost ÷ impressions × 1000.
   Label it as derived.
3. Compare each segment's CTR, conversions and cost per conversion with the `n/a` baseline.
   A segment that costs data money but performs no better than the baseline is the main finding.
4. For segment names to IDs, or to check a segment's size and status, hand the segment to
   adform-targeting-segments or adform-segment-governance.

## Rules

- **Rates are fractions.** `ctr` and `cov` return `0.0012` for 0.12%. Multiply by 100.
- **Use `totals` for campaign totals.** Report rows as they come; do not add segment rows
  together to make an audience total.
- **Label every cost with its currency** from `campaign { currencyName }`, and state the cost
  type (`rtb`). Never sum costs across currencies.
- If `graphql_execute` answers `Request dimension/metric combination is not valid`, the dimension
  does not support one of the metrics. Drop that metric and say so.

## Presenting

Table per query: provider, segment, source, impressions, CTR (%), conversions, cost, data cost,
and data cost per thousand impressions. Put the `n/a` baseline row first, then segments sorted by
impressions. Lead with the segments whose data cost is highest relative to their results.
