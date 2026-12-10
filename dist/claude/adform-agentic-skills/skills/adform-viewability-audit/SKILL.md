---
name: adform-viewability-audit
description: >-
  Viewability settings consistency audit for the Adform FLOW DSP.
  Confirm viewability measurement is consistent across an advertiser's campaigns and flag deviations
  that would make reporting inconsistent. Trigger on "viewability audit",
  "are viewability settings consistent", "check measurement standard", "viewability config across
  campaigns", "viewability override check". For general advertiser settings use
  adform-entity-browsing; for campaign config use adform-campaign-management. Read-only.
---

# Adform viewability settings audit

Reads the viewability capping configuration on campaigns and line items, compares it against
the agreed standard, and flags deviations or line-level overrides. Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_execute` to run queries. Use `graphql_introspect`
on `CampaignRtbSettings`, `RtbCappingSettings`, and `ViewabilitySettings` to discover the
current field shapes for viewability sub-objects. Keep calls sequential (~1–2s apart).

In the Adform GraphQL API, viewability is modelled as a capping setting — `type` and `duration` in
milliseconds — on `CampaignRtbSettings.capping[]` and on `RtbLineItem.impressionCappings[]`.
If your organisation tracks a viewability provider or percentage threshold separately, use
`graphql_search` with the terms "viewability" and "provider" to discover where those fields live.

---

## Step 1 — List campaigns

```graphql
{
  campaigns(
    advertisers: "11111"
    status: Active
    offset: 0
    limit: 20
  ) {
    campaigns { id name status type subType advertiserId }
    totalCount
  }
}
```

## Step 2 — Get viewability capping per campaign

```graphql
{
  campaignRtbSettings(id: "22222") {
    capping {
      type
      impressions
      period { type duration }
      viewability { type duration }
    }
  }
}
```

## Step 3 — Spot-check line-level overrides

The `id` is the RTB setup ID returned by `rtbLineItems()`, not the placement ID. A line item ID
from the user is the placement ID, so resolve it first (see "Resolve a line item ID" in
adform-line-items).

```graphql
{
  rtbLineItem(id: "99999") {
    id name
    impressionCappings { frequency { impressions } }
    categories { contextual { providerId ids } }
  }
  contextualTargetingProviders { providers { id } }
}
```

Always include `contextualTargetingProviders { providers { id } }` in the same operation as
`rtbLineItem(id:)`, even if you change the other fields.

Use `graphql_introspect` on `RtbLineItemCapping` to discover viewability-related capping
fields on individual line items.

## Step 4 — Actual viewability metrics via mcpStats

Settings audit (Steps 1–3) confirms what viewability configuration is in place.
Use mcpStats to pull the actual measured viewability numbers for the same
advertiser and period, so the audit report can show both "what is configured"
and "what was actually measured". Validated query:

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { id } }
      metrics {
        impressions
        viewImpressionsIab
        viewImpressionsPercentIAB
        measurableImpressions
        measurableImpressionsPercent
        undeterminedImpressions
        avgViewabilityTime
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

### Measured viewability by environment and creative type

IAB viewability metrics are MRC-accredited only when reported with the Ad Creative Type
dimension, so break measured viewability down by `adCreativeType` and `environmentType` before
comparing campaigns:

```graphql
{
  mcpStats {
    totalRowCount
    totals
    columns {
      dimensions { campaign { id name } adCreativeType { name } environmentType { name } }
      metrics {
        eligibleImpressions
        measurableRate
        impressionDistributionViewablePctIAB
        impressionDistributionNonViewablePctIAB
        impressionDistributionUndeterminedPct
        viewImpressionsPercentIAB
        avgViewabilityTime
      }
    }
    rows(
      filter: {
        date: { from: "2026-06-01", to: "2026-06-30" }
        advertiser: { ids: ["11111"] }
      }
      paging: { offset: 0, limit: 100 }
    )
  }
}
```

- Every rate comes back as a fraction: `0.73` is 73%.
- The viewable, non-viewable and undetermined distribution shares split eligible impressions, so
  a high undetermined share means low measurement coverage rather than poor placement.
- Custom1 and Custom2 versions of these metrics (`impressionDistributionViewablePctCustom1` and
  so on) use the custom thresholds set in the campaign's Ad Viewability Settings.
- `verifiedImpressions` and `blockedImpressionsPercent` add the net impressions counted and the
  share blocked by brand safety.

Join the mcpStats result to the campaign list from Step 1 using campaign ID. A
campaign with deviating viewability settings (flagged in Step 2) should also
show a materially different `viewImpressionsPercentIAB` in mcpStats — use this
to quantify the reporting impact of the misconfiguration.

---

## Method

1. Establish the baseline `type` and `duration` — from the brief, or the most common
   configuration across campaigns as the de-facto standard
2. For each campaign, read the viewability capping; flag any campaign whose type or duration
   differs from the baseline, or that has no viewability capping where one is expected
3. Spot-check line items for overrides that diverge from the campaign or baseline standard

## Presenting

Consistency table: campaign, viewability type, duration (ms), and a settings
verdict — MATCHES, DEVIATES, or NONE. Below the settings table, include a
measured viewability table from mcpStats: campaign, impressions, viewable
impressions (IAB), viewability rate %, measurable %, and avg viewability time,
then the breakdown by creative type and environment.

Cross-reference the two tables: campaigns with deviating settings should be
expected to show divergent measured rates — flag the delta as the business
impact. Lead with deviations and missing measurement. Note any line-level
overrides separately. Recommend aligning to the agreed standard.
