---
name: adform-past-traffic
description: >-
  Past-traffic lookup for the Adform FLOW DSP. Use when a
  programmatic trader wants to know how much real traffic a piece of inventory recently saw —
  unique cookies and bid requests for specific domains, apps, deals, etc. Trigger on "how much traffic does domain X get",
  "what did this deal or app do recently", "past traffic for this inventory". For a CPM-versus-win-rate forecast use
  adform-bid-landscape; for plan-level reach use adform-reach-forecast. Read-only.
---

# Adform past traffic

How much real traffic did this inventory recently see? Returns unique cookies and bid requests
for domains, apps, deals, inventory sources, or line items. Use this to ground a forecast in
observed reality before targeting. Read-only.

IDs for geo/device/content filters can be resolved via adform-classifier-lookup.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_execute` to run queries. Use `graphql_introspect`
on `PastTrafficFilterInput` if you need to narrow results by geo or format. Keep calls
sequential (~1–2s apart).

---

## Domain past traffic

```graphql
{
  inventoryMarketplaceDomainPastTraffic(
    domains: ["bild.de", "spiegel.de"]
  ) {
    domain
    trafficCounts { cookies requests }
  }
}
```

## App past traffic

```graphql
{
  inventoryMarketplaceAppPastTraffic(
    apps: [{ id: "12345" }]
  ) {
    id
    trafficCounts { cookies requests }
  }
}
```

Each app is identified by its Adform app `id` only — the input takes no bundle ID or store.

## Deal past traffic

```graphql
{
  inventoryMarketplaceDealPastTraffic(
    deals: [{ inventoryId: 42, dealId: "12345" }]
  ) {
    dealId
    trafficCounts { cookies requests }
  }
}
```

## Inventory source past traffic

```graphql
{
  inventoryMarketplaceInventoryPastTraffic(inventoryIds: [42, 55]) {
    inventoryId
    trafficCounts { cookies requests }
  }
}
```

## RTB line item past traffic

```graphql
{
  rtbLineItemPastTraffic(
    lineItems: [{
      key: "li-88888"
      lineItem: {
        name: "Past traffic"
        campaignId: "3993873"
        placementId: "88888"
        periods: [{ start: "2026-07-01", end: "2026-07-31" }]
        pricing: { cpm: { price: 2.5 } }
        inventories: [{ id: "42", buyingType: openExchange }]
        targetings: [{ name: "All users" }]
        environments: [web]
      }
    }]
  ) {
    dateOfTraffic
    keyspaceVersion
    levels { key cookies availableImpressions }
  }
}
```

Each entry pairs a `key` of your choosing with a full `ForecastingRtbLineItemInput`, built
from the live line item the same way as in adform-bid-landscape. The query returns one object,
not a list; each entry in `levels` carries back the `key` you sent. Counts are for the single
day in `dateOfTraffic`.

## Deal plus line item past traffic

```graphql
{
  dealLineItemPastTraffic(
    inventorySourceId: "42"
    dealId: "12345"
    lineItemId: "99999"
  ) {
    levels { key name group availableImpressions }
  }
}
```

---

## Presenting

Report cookies and requests per inventory item and translate into something actionable: is there
enough volume to support the planned budget and impression target? Flag thin inventory. If the
trader then wants a deliverability or CPM estimate, use adform-reach-forecast or
adform-bid-landscape.
