---
name: adform-reach-frequency
description: >-
  Delivered reach and frequency for the Adform FLOW DSP, from mcpStats. Reports how many unique
  people a campaign, order, line item or banner reached, how often each saw it, how impressions
  spread across frequency levels, and first-party ID delivery. Trigger on "how many people did we
  reach", "unique reach", "average frequency", "frequency distribution", "how often did people see
  the ad", "reach by week", "are we over-exposing users", "first-party ID reach", "reach per line
  item". For frequency cap settings use adform-frequency-cap-audit; for forecast reach before
  launch use adform-reach-forecast. Read-only.
---

# Adform reach and frequency

How many unique people did the campaign reach, and how often did each of them see it? Reports
delivered unique reach, average frequency and the frequency distribution from `mcpStats`.
Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_validate` before `graphql_execute`. Keep calls
sequential (~1–2s apart). `date` is required in every filter; if the user gives no period, use
the previous calendar month and say so. Resolve campaign or line item names to IDs with
adform-buyer-entity-resolver.

---

## The metrics

| Metric | What it is |
|---|---|
| `uniqueReach(reachUniqueness:)` | Unique visitors at the chosen level and time interval. Counted from third-party IDs, first-party IDs and ID Fusion relations (when ID Fusion reporting is enabled). |
| `uniqueReachPercent` | Unique reach as a share of addressable tracked ads: unique reach ÷ (tracked ads − non-addressable tracked ads). Returned as a fraction. |
| `avgFrequencyV2(reachUniqueness:)` | Average exposures per unique visitor: (tracked ads − non-addressable tracked ads) ÷ unique reach. |
| `nonAddressableTrackedAds` | Tracked ads with no identifier, so they cannot count towards reach. |
| `impressions` | Tracked ads, the base the reach figures are drawn from. |
| `clicksFirstParty`, `ctrFirstParty` | Clicks and CTR on first-party IDs. Data is limited to specific vendors and publishers. |

`reachUniqueness` sets the level and window that "unique" is counted over:

| Level | Whole period | Per month | Per week | Per day |
|---|---|---|---|---|
| Advertiser | `advertiserUnique` | | | |
| Campaign | `campaignUnique` | `campaignUniqueMonth` | `campaignUniqueWeek` | `campaignUniqueDay` |
| Order | `orderUnique` | | | |
| Line item | `lineItemUnique` | `lineItemUniqueMonth` | `lineItemUniqueWeek` | `lineItemUniqueDay` |
| Banner | `bannerUnique` | | | |

Match the level to the dimension: `campaignUnique` with a campaign breakdown,
`lineItemUnique` with a line item breakdown, and a weekly level with a weekly date dimension.

`avgFrequencycrossdevice`, `avgFrequencyFirstParty` and `impressionsFirstParty` are legacy
metrics. Use `uniqueReach` and `avgFrequencyV2`, which already include first-party IDs and ID
Fusion relations.

---

## 1. Reach and frequency by campaign

```graphql
{
  mcpStats {
    totalRowCount
    columns {
      dimensions { campaign { name id } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        uniqueReach(reachUniqueness: campaignUnique)
        uniqueReachPercent
        avgFrequencyV2(reachUniqueness: campaignUnique)
        nonAddressableTrackedAds
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

The figures reconcile: average frequency × unique reach = tracked ads − non-addressable tracked
ads. Use that as a check before presenting.

## 2. Reach and frequency by line item

```graphql
{
  mcpStats {
    totalRowCount
    columns {
      dimensions { lineItem { name id } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        uniqueReach(reachUniqueness: lineItemUnique)
        avgFrequencyV2(reachUniqueness: lineItemUnique)
        nonAddressableTrackedAds
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

## 3. Reach week by week

```graphql
{
  mcpStats {
    totalRowCount
    columns {
      dimensions { date { yearWeek } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        uniqueReach(reachUniqueness: campaignUniqueWeek)
        avgFrequencyV2(reachUniqueness: campaignUniqueWeek)
      }
    }
    rows(
      filter: { date: { from: "2026-10-01", to: "2026-11-30" }, campaign: { ids: ["12345"] } }
      paging: { offset: 0, limit: 100 }
      sort: [{ column: 0, direction: asc }]
    )
  }
}
```

Weekly reach is unique within each week. The same person reached in two weeks counts once in
each, so weekly figures do not add up to the campaign's reach. Take campaign reach for the whole
period from query 1.

## 4. Frequency distribution

How many impressions went to people who saw the campaign once, twice, three times and so on.

```graphql
{
  mcpStats {
    totalRowCount
    columns {
      dimensions { frequency { campaign } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        ctr(adUniqueness: all, dataSource: adform)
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

- Frequency values come back as strings ("0", "1", "2" …). Sort them numerically.
- Frequency **0** means the user does not accept cookies, so no frequency could be assigned.
  Report it separately, not as "seen zero times".
- For a line item distribution use `frequency { lineItem }` together with `lineItem { name id }`
  in the same query; the line item frequency only makes sense per line item.

---

## Rules

- **Never sum unique reach across rows or periods.** The same person can appear in several
  campaigns, line items or weeks. Report reach at the level you need with the matching
  `reachUniqueness`.
- **Rates are fractions.** `uniqueReachPercent` and `ctr` return `0.27` for 27%.
- **Frequency is exposures per reached person, not per impression.** An average frequency of 3.6
  means each reached person saw the ad 3.6 times on average.
- If `graphql_execute` answers `Request dimension/metric combination is not valid`, the dimension
  does not support one of the metrics (booked and delivered metrics, for example, cannot be split
  by country). Drop that metric and say so.

## Presenting

- **Reach summary:** table of campaign (or line item), tracked ads, unique reach, reach %,
  average frequency and non-addressable tracked ads, with the period and uniqueness level stated.
- **Weekly trend:** one row per week, oldest first, with weekly reach and frequency; note that
  weeks do not add up to the period total.
- **Distribution:** frequency level, impressions, share of impressions and CTR. Call out how much
  delivery went to people at high frequency, and compare against the line item caps from
  adform-frequency-cap-audit when the user asks about over-exposure.
