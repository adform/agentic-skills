---
name: adform-segment-governance
description: >-
  First-party segment governance audit for the Adform FLOW DSP. Audit DMP and first-party segments for an advertiser — find stale or
  unused segments, review sizes, and validate segment builder. Trigger on "segment governance", "stale segments",
  "unused first-party segments", "segment builder rule validation", "audit our DMP segments". For segment browsing and taxonomy
  use adform-targeting-segments; for marketplace audiences use adform-audience-discovery. Read-only.
---

# Adform segment governance

Two governance jobs over first-party segments: enumerate segments with sizes and flag stale or
unused ones; inspect segment builder rules and flag logic weaknesses. Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_execute` to run queries. Use `graphql_introspect`
on `BuyerAudienceListItem` and `BuyerAudience` to discover available fields including size and
composition. Keep calls sequential (~1–2s apart).

---

## Step 1 — List buyer audiences for an advertiser

```graphql
{
  buyerAudienceListItems(
    filters: [{ fieldName: "buyerAudience.advertisers.advertiserIds", operation: intersects, values: ["11111"] }]
    pagination: { offset: 0, limit: 100 }
  ) {
    buyerAudiences {
      id name status
      composition { uidTotalCount }
      stats { campaigns impressions lastImpressionDate }
      createdAt
    }
    totalCount
  }
}
```

## Step 2 — Get audience detail including builder rule

```graphql
{
  buyerAudience(id: "12345") {
    audience {
      id name status
      ttl frequency idFusion lookalike
      rule { expression recalculable }
      createdAt updatedAt
    }
  }
}
```

---

## Identifying stale and unused segments

- **Zero `uidTotalCount`**: audience has no reach — either the rule is too narrow or data has
  expired
- **`lastImpressionDate` older than 30 days** (or null): segment has not contributed to recent
  delivery — check whether it is referenced in any active line item's targeting
- **`status` inactive**: segment is disabled

To check whether a segment is referenced by active line items, search for its ID in line item
targeting. Cross-reference using adform-line-items.

### Delivery evidence from stats

`mcpStats` shows which DMP segments were actually used to win impressions in RTB, with their
impressions and data cost:

```graphql
{
  mcpStats {
    totalRowCount
    columns {
      dimensions { dmpDspSegment { ids name source } campaign { currencyName } }
      metrics {
        impressions(adUniqueness: all, dataSource: adform)
        clicks(adUniqueness: all, dataSource: adform)
        dmpDspDataCost
      }
    }
    rows(
      filter: { date: { from: "2026-11-01", to: "2026-11-30" }, advertiser: { ids: ["11111"] } }
      paging: { offset: 0, limit: 200 }
    )
  }
}
```

A segment that appears here delivered in the period. A segment from Step 1 that is missing here
had no RTB delivery in the period, which supports a stale or unused finding. Rows reading `n/a`
are impressions bought without DMP data. `source` says whether the segment was used as built
(original), through ID Fusion or through audience extension. For performance by segment, use
adform-audience-data-performance.

## Identifying rule weaknesses

Inspect `rule.expression` for:
- No recency window — a segment that includes any historical event with no time limit grows
  stale quickly
- Single broad event trigger with no additional AND conditions
- Missing OR/AND structure that would be needed to build a meaningful audience

---

## Presenting

Two tables. Usage: segment name, status, reach (`uidTotalCount`), last impression date,
impressions and data cost in the period (from stats), referenced in active targeting (yes or
no). Rule audit: segment name, rule summary, issue found.
Lead with high-reach segments that are unused, and any segment with an invalid or logic-weak
rule that may be wasting data spend.
