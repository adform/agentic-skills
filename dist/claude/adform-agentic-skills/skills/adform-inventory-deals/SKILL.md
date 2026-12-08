---
name: adform-inventory-deals
description: >-
  Inventory and deal discovery for Adform FLOW DSP. Explore marketplace inventory sources, browse deals
  (private, preferred, open auction), inspect deal groups. Trigger on "what inventory is available",
  "show me deals", "open auctions", "deal groups", "past traffic for domain or deal", "traffic on bild.de".
  For audience marketplace use adform-audience-discovery; line-item wiring: adform-line-items;
  bid landscape: adform-bid-landscape. Read-only.
---

# Adform inventory and deals

Explore marketplace inventory sources, browse and search deals, inspect deal groups, and check
past traffic. Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_execute` to run queries. Use `graphql_search` to
look up field names; use `graphql_introspect` for complex nested types. Keep calls sequential
(~1–2s apart).

---

## 1. Browse marketplace deals

Always paginate. Do not request `inventorySources` in the same call as `marketplaceDeals`.
The deal `id` is composite: `{inventorySourceId}_{dealId}`.

```graphql
{
  buyerDealListItems(
    pagination: { offset: 0, limit: 50 }
  ) {
    buyerDeals {
      id dealId name type price currencyCode status startDate endDate
      inventorySource { id name }
      advertisers { totalCount allAdvertisers }
      healthIndications { status }
      assignedToLineItemsCount
    }
    totalCount
  }
}
```

### Search deals by keyword

```graphql
{
  buyerDealListItems(
    filters: [{ fieldName: "buyerDeal.searchPhrase", operation: contains, values: ["fashion"] }]
    pagination: { offset: 0, limit: 50 }
  ) {
    buyerDeals {
      id dealId name type price currencyCode status startDate endDate
      inventorySource { id name }
      healthIndications { status }
    }
    totalCount
  }
}
```

---

### Deal pricing

`price` is the deal's floor or fixed price, paired with `currencyCode` on the
same object — always report the two together and never print a bare number.

The deal's `currencyCode` describes the deal, and need not match the currency
of the campaign buying it. Do not compare a floor price against a campaign-side
eCPM without checking both currencies first, and convert explicitly via
`currencyRate` if you need to (see adform-geo-reference).

---

## 2. Browse inventory sources

Use pagination, with optional `filters` and `sortBy` on `inventorySource` fields such as
`inventorySource.name`.

```graphql
{
  inventoryMarketplaceListItems(
    pagination: { offset: 0, limit: 100 }
  ) {
    inventorySources { id name adExchange { id name } channels environments }
    hasMoreItems totalCount
  }
}
```

This query also accepts `currencyCode`, which defaults to **EUR** in the schema
(`currencyCode: CurrencyCode = "EUR"`). Leave it unset and state that figures
are in EUR rather than asking the user for a currency.

> `stats.ecpm` and `stats.ecpc` cannot be selected, sorted or filtered on
> inventory sources.

---

## 3. Open auctions and the marketplace deal catalogue

The schema has no open-auction search. Open-auction supply is bought through an inventory
source with `buyingType: openExchange`, so browse it with the inventory-source query in
section 2. Marketplace deals are `private` or `preferred` only; to browse the full deal
catalogue use `marketplaceDeals`. Do not request `inventorySources` in the same call.

```graphql
{
  inventoryMarketplaceListItems(
    pagination: { offset: 0, limit: 20 }
  ) {
    marketplaceDeals {
      id dealId name type price currencyCode
      inventorySource { id name }
      channels environments
    }
    hasMoreItems totalCount
  }
}
```

---

## 4. Deal groups

### List buyer deal groups

```graphql
{
  buyerDealGroups(
    filters: { advertiserIds: ["71883"] }
    pagination: { offset: 0, limit: 20 }
  ) {
    dealGroups { id name status dealIds { inventorySourceId dealId } }
    totalCount
  }
}
```

### Get deal group detail

```graphql
{ buyerDealGroup(id: "12345") { id name status dealIds { inventorySourceId dealId } } }
```

---

## 5. Past traffic

### Domain past traffic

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

### Deal past traffic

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

### Inventory source past traffic

```graphql
{
  inventoryMarketplaceInventoryPastTraffic(inventoryIds: [42, 55]) {
    inventoryId
    trafficCounts { cookies requests }
  }
}
```

### Deal + line item past traffic

```graphql
{
  dealLineItemPastTraffic(inventorySourceId: "42", dealId: "12345", lineItemId: "99999") {
    levels { key name group availableImpressions }
  }
}
```

---

## Common patterns

- **Inventory exploration**: browse inventory sources → search deals → check past traffic →
  note deal IDs for line-item assignment
- **Deal sizing**: past traffic to validate volume before targeting
- **Deal groups**: list groups, then get detail to see which deal IDs are bundled

## Presenting

Show deals in a table with name, type (private/preferred), inventory source, floor price,
currency, and status. For past traffic, show cookies and requests per item and flag thin
inventory where volume may not support the planned budget.

Never present floor prices from deals in different currencies in a single total or average.
For deal delivery and eCPM against actual spend use adform-deal-health-check; the cost metric
reference is in adform-stats-performance.
