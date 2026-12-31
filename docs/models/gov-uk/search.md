# GOV.UK Document Search API: pricing, parameters and code examples

`gov-uk/search` · data API · GOV.UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-uk%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search GOV.UK documents, consultations, and guidance by keyword, department, or date range. Retrieve document titles, paths, formats, and timestamps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-uk/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-uk/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-uk/search", {});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "gov-uk/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-uk/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Search words. Optional: without q the filters list documents newest first.  |
| `to` | string |  | Latest public timestamp, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `url` | string |  | A pasted GOV.UK finder URL instead of filters: https://www.gov.uk/search/all, /search/news-and-communications, /search/guidance-and-regulation, /search/policy-papers-and-consultations, /search/research-and-statistics,…  |
| `from` | string |  | Earliest public timestamp, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `limit` | number |  | Results per page, 1 to 50 (default 10).  |
| `order` | string |  | relevance (default with q; needs q), newest (default without q), oldest (by public timestamp, the last public change) or most_viewed.  |
| `taxon` | array |  | GOV.UK topic taxonomy content ids (the finder's level_one_taxon / level_two_taxon); matches the taxon and everything below it.  |
| `cursor` | string |  | next_cursor from an earlier call (a result offset). Pattern: ^[0-9]+$.  |
| `person` | array |  | Person slugs, e.g. keir-starmer (the people[] finder filter).  |
| `supergroup` | array |  | Content purpose supergroups (any of them), the groupings behind the GOV.UK finders: news_and_communications, guidance_and_regulation, policy_and_engagement (policy papers and consultations), research_and_statistics,…  |
| `organisation` | array |  | Organisation slugs (any of them), e.g. department-for-energy-security-and-net-zero, hm-revenue-customs, office-for-product-safety-and-standards. list_organisations returns slugs.  |
| `document_type` | array |  | GOV.UK document types to include (any of them), e.g. consultation_outcome, closed_consultation, open_consultation, guidance, detailed_guide, policy_paper, news_story, press_release, official_statistics, research,…  |
| `topical_event` | array |  | Topical event slugs.  |
| `world_location` | array |  | World location slugs, e.g. ukraine.  |

## Details

Searches and filters published documents across GOV.UK, including guidance, news, consultations, policy papers, and statistics. It accepts full-text keywords, document types, organisation slugs, content supergroups, date ranges, or direct GOV.UK finder URLs. Responses return document metadata such as titles, paths, descriptions, document formats, and publishing timestamps.

### Use cases

- Find recent consultation outcomes and policy papers published by a specific department.
- Monitor newly published or updated guidance since a specified date using public timestamp filters.
- Search for specific tax guidance pages and retrieve their paths to inspect via [gov-uk/get-page](get-page.md).
- Paginate through results extracted from a copied GOV.UK finder URL without browser interaction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-uk/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from an earlier call (a result offset). Pattern: ^[0-9]+$. |
| `document_type` | array<string> | No | GOV.UK document types to include (any of them), e.g. consultation_outcome, closed_consultation, open_consultation, guidance, detailed_guide, policy_paper, news_story, press_release, official_statistics, research, product_safety_alert_report_recall. An unknown type matches nothing. |
| `from` | string | No | Earliest public timestamp, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `limit` | number | No | Results per page, 1 to 50 (default 10). |
| `order` | string | No | relevance (default with q; needs q), newest (default without q), oldest (by public timestamp, the last public change) or most_viewed. |
| `organisation` | array<string> | No | Organisation slugs (any of them), e.g. department-for-energy-security-and-net-zero, hm-revenue-customs, office-for-product-safety-and-standards. list_organisations returns slugs. |
| `person` | array<string> | No | Person slugs, e.g. keir-starmer (the people[] finder filter). |
| `q` | string | No | Search words. Optional: without q the filters list documents newest first. |
| `supergroup` | array<string> | No | Content purpose supergroups (any of them), the groupings behind the GOV.UK finders: news_and_communications, guidance_and_regulation, policy_and_engagement (policy papers and consultations), research_and_statistics, transparency (transparency and FOI releases), services. |
| `taxon` | array<string> | No | GOV.UK topic taxonomy content ids (the finder's level_one_taxon / level_two_taxon); matches the taxon and everything below it. |
| `to` | string | No | Latest public timestamp, YYYY-MM-DD (inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `topical_event` | array<string> | No | Topical event slugs. |
| `url` | string | No | A pasted GOV.UK finder URL instead of filters: https://www.gov.uk/search/all, /search/news-and-communications, /search/guidance-and-regulation, /search/policy-papers-and-consultations, /search/research-and-statistics, /search/transparency-and-freedom-of-information-releases or /search/services, with or without .atom. Its keywords, organisations[], people[], world_locations[], topical_events[], level_one_taxon, content_store_document_type, public_timestamp[from]/[to] (dd/mm/yyyy or yyyy-mm-dd) and order are mapped to the Search API; combine only with limit and cursor. Pattern: ^https?://. |
| `world_location` | array<string> | No | World location slugs, e.g. ukraine. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "licence": "Open Government Licence v3.0 (most GOV.UK content; a page names any exception): https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "next_cursor": "10",
  "observed_at_ms": 1798437483717,
  "query": {
    "document_type": [],
    "finder": null,
    "from": null,
    "limit": 10,
    "offset": 0,
    "order": "newest",
    "organisation": [],
    "person": [],
    "q": null,
    "subgroup": [],
    "supergroup": [],
    "taxon": [],
    "to": null,
    "topical_event": [],
    "world_location": []
  },
  "results": [
    {
      "description": "Government ensured almost 62,000 homes and businesses were better protected from flooding, nearly 10,000 above target level",
      "document_type": "press_release",
      "organisations": [
        {
          "acronym": "Defra",
          "slug": "department-for-environment-food-rural-affairs",
          "title": "Department for Environment, Food & Rural Affairs"
        }
      ],
      "path": "/government/news/a-greener-and-more-resilient-britain-in-2026-new-bathing-waters-record-rooftop-solar-and-flood-defences",
      "public_timestamp": "2026-12-28T00:01:02Z",
      "rank": 1,
      "title": "A greener and more resilient Britain in 2026: New bathing waters, record rooftop solar and flood defences",
      "url": "https://www.gov.uk/government/news/a-greener-and-more-resilient-britain-in-2026-new-bathing-waters-record-rooftop-solar-and-flood-defences"
    }
  ],
  "source_url": "https://www.gov.uk/api/search.json",
  "total": 722074
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search result items returned in this response page. |
| `total` | The total number of documents matching the query across all pages. |
| `next_cursor` | The numeric offset string to pass into the cursor parameter to fetch the next page of results. |
| `results[].title` | The public title of the GOV.UK page or document. |
| `results[].description` | A short summary or snippet of the document contents. |
| `results[].document_type` | The GOV.UK content format classification, such as press_release, detailed_guide, or consultation_outcome. |
| `results[].public_timestamp` | The ISO 8601 timestamp of when the document was published or last updated publicly. |
| `results[].path` | The relative URL path on GOV.UK, starting with a forward slash. |
| `results[].organisations[].slug` | The identifier slug for the department or agency associated with the document, which can be looked up via [gov-uk/list-organisations](list-organisations.md). |

### Notes

- Page size is controlled with the limit parameter (1 to 50, default 10), and subsequent pages are fetched by passing next_cursor into the cursor parameter.
- Sorting by relevance requires providing search terms in q; otherwise, queries default to newest order based on public_timestamp.
- Passing a GOV.UK finder URL in the url parameter automatically maps existing web filters to the API query and should only be combined with limit and cursor.
- Date filters for from and to must be provided in YYYY-MM-DD format.
- Data comes from GOV.UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-uk/search.json`](../../../catalog/models/gov-uk/search.json) · Store page: https://www.sandbase.ai/model/gov-uk/search
