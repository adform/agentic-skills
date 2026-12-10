---
name: adform-targeting-templates
description: >-
  Targeting template finder, reader and audit for the Adform FLOW DSP. Lists and searches the
  agency's saved targeting templates by name, owner, advertiser, status and sharing level, reads
  what one template targets (locations, hyperlocal areas, languages, devices, connection types,
  ISPs, mobile carriers, IP ranges, audiences, campaign retargeting, tracking points, bid
  multiplier), audits template hygiene, and covers domain templates and which ones an RTB line
  item uses. Trigger on "show targeting template 12345", "what does this template target", "find
  our retargeting templates", "list targeting templates", "which templates are public",
  "inactive templates", "domain templates", "which domain template does this line item use". For
  line item targeting itself use adform-line-items; for targeting lists and segments use
  adform-targeting-segments. Read-only.
---

# Adform targeting templates

Find, read and audit the agency's saved targeting templates, plus domain templates. Read-only.

## Connection & tooling

Runs on the Adform GraphQL MCP. Use `graphql_validate` before `graphql_execute`. Keep calls
sequential (~1–2s apart). Use `graphql_introspect` on `TargetingTemplateContent` before selecting
a content section not shown below.

---

## 1. List and search targeting templates

```graphql
{
  agencyListItems(pagination: { offset: 0, limit: 100 }) {
    templates {
      id
      name
      type
      status
      sharingMode
      comments
      updatedAt
      owner { id name }
      advertisers { allAdvertisers advertiserIds totalCount displayValues }
    }
    totalCount
    hasMoreItems
  }
}
```

- `status` is `Active` or `Inactive`. `sharingMode` is `Public`, `View` or `Private`.
- `advertisers.allAdvertisers: true` means every advertiser in the agency can use the template.
- To search by name, add
  `filters: [{ fieldName: "template.searchPhrase", operation: contains, values: ["retargeting"] }]`,
  the same search pattern the other list items use. If a filtered call returns nothing, run the
  unfiltered list and match names yourself before telling the user nothing was found.
- An empty `templates` list with `totalCount: 0` means the user can see no templates in this
  agency. Say so plainly.

## 2. Read one template

Template IDs come from the list above or from the user.

```graphql
{
  targetingTemplate(id: "12345") {
    id
    name
    status
    visibility
    comment
    advertisers
    createdBy { subjectId }
    updatedBy { subjectId }
    createdAt
    updatedAt
    content {
      bidMultiplier
      locations {
        targetingMode
        locations { countryIds regionIds cityIds dmaRegionIds }
        zipCodes { targetingMode codes }
      }
      hyperlocal { locations { address latitude longitude radiusInMeters notes } }
      languages { targetingMode languages }
      devices {
        targetingMode
        types { id }
        vendors { id }
        models { id }
        platforms { id minVersion maxVersion }
        browsers { id minVersion maxVersion }
      }
      connectionTypes { targetingMode types }
      ipRanges { targetingMode id }
      internetServiceProviders { targetingMode ids }
      mobileCarriers { targetingMode ids }
      deviceAndCookieIdentifier { targetingMode id }
      campaigns {
        clicked { targetingMode matchingMode ids retargeting { intervalType amount timeUnit } }
        engaged { targetingMode matchingMode ids engagementTypes retargeting { intervalType amount timeUnit } }
      }
      trackingPoints {
        targetingMode
        matchingMode
        trackingPointIds
        trackingPointFilterIds
        retargeting { intervalType amount timeUnit }
      }
      audiences { targetingMode segments { id sources } }
    }
  }
}
```

Reading the content:

- Every section carries a `targetingMode`: `include`, `exclude`, `includeAll` or `excludeAll`.
  A section that is `null` or absent is not targeted.
- `visibility` is `public`, `view` or `private`; `status` is `active` or `inactive`.
- `matchingMode` on campaign and tracking point retargeting is `any` or `all`.
- `retargeting.intervalType` is `atAnyTime`, `duringLast` or `moreThan`, with `amount` and
  `timeUnit` (`days` or `hours`): "visited during the last 30 days".
- `createdBy` and `updatedBy` give a subject ID, not a name. The owner's name is on the list
  item from query 1.

Turn the IDs into names before presenting:

| IDs | Resolve with |
|---|---|
| Countries, regions, cities, DMA regions, languages, device types, browsers, operating systems, ISPs, mobile carriers | adform-classifier-lookup or adform-geo-reference |
| Audience segments | adform-targeting-segments |
| Tracking points and tracking point filters | adform-tracking-tags |
| Retargeted campaigns | adform-entity-browsing |

If the call fails with `FORBIDDEN` and `insufficientScope`, the user's access does not include
the targeting template permission. Tell the user and stop; do not retry.

## 3. Domain templates

```graphql
{
  domainTemplates(active: true, pagination: { offset: 0, limit: 100 }) {
    domainTemplates { id name type active dateUpdated itemCount }
  }
}
```

Add `includeContent: true` and select `content { domains }` to list a template's domains, or
pass `id: ["12345"]` to read specific templates.

## 4. Which domain templates an RTB line item uses

The `id` is the RTB setup ID returned by `rtbLineItems()`, not the placement ID. Resolve a line
item ID from the user first (see "Resolve a line item ID" in adform-line-items).

```graphql
{
  rtbLineItem(id: "99999") {
    id
    name
    domains {
      includeRule { templateIds rtbTargetingListId }
      excludeRule { templateIds rtbTargetingListId }
    }
  }
}
```

Match `templateIds` against the domain templates from query 3.

---

## Audit

Run query 1, then flag:

| Finding | Rule |
|---|---|
| Inactive | `status: Inactive`; candidates for clean-up |
| Shared widely | `sharingMode: Public`; confirm it is meant to be visible to everyone |
| No advertiser access | `allAdvertisers: false` and `advertisers.totalCount: 0`; nobody can apply it |
| Not maintained | `updatedAt` more than 180 days ago, unless the user sets another threshold |

## Limits

- Nothing links a line item back to the targeting template it was built from, so the skill cannot
  list which line items use a targeting template. Domain templates are the exception (query 4).
- Templates cannot be created or edited here.

## Presenting

- **List:** table of name, status, sharing, owner, advertisers (or "all advertisers") and last
  updated, newest first.
- **One template:** a short summary line, then one row per targeted section with its mode and the
  resolved names, for example "Locations · include · Denmark, Sweden".
- **Audit:** one table per finding, with the template name, owner and the value that triggered it.
