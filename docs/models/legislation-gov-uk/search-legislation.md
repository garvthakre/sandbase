# legislation.gov.uk Search Legislation API: pricing, parameters and code examples

`legislation-gov-uk/search-legislation` · data API · legislation.gov.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legislation-gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legislation-gov-uk%2Fsearch-legislation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find the `type`/`year`/`number` of an Act or instrument by title or subject words before calling `get_contents`, `get_provision` or `list_changes`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-uk%2Fsearch-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-uk%2Fsearch-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legislation-gov-uk/search-legislation"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legislation-gov-uk/search-legislation', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legislation-gov-uk/search-legislation", {});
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
	result, err := c.Run(ctx, "legislation-gov-uk/search-legislation", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legislation-gov-uk/search-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 20 results; the continuation cursor is the next page number.  |
| `sort` | string |  | `published` orders by publication date, newest first (the site's What's New listing). Omit for the site's default relevance/title order.  |
| `text` | string |  | Full-text search words, e.g. `nationally significant infrastructure project`.  |
| `type` | string |  | Legislation type code (`ukpga`, `ukla`, `asp`, `asc`, `anaw`, `nia`, `uksi`, `wsi`, `ssi`, `nisr`, `eur`, `eudn`, `eudr`, ...) or family: `all`, `primary`, `secondary`, `primary+secondary` (default). Pattern:…  |
| `year` | number |  | Calendar year of the legislation.  |
| `title` | string |  | Words that must appear in the title, e.g. `Planning Act`.  |

## Details

This API searches and lists United Kingdom legislation, returning metadata such as document identifiers, titles, summaries, publication timestamps, and resource URLs. It accepts optional filters including title keywords, full-text terms, calendar year, legislation type or family code, and sort order. Results are returned in batches of 20 items per page.

### Use cases

- Locate the type, year, and reference number of an Act of Parliament using title keywords.
- Monitor newly issued UK legislation by sorting results by publication date without query text.
- Filter secondary legislation enacted within a specific calendar year.
- Retrieve table-of-contents and XML data URLs for legislation matching full-text legal search terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legislation-gov-uk/search-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 20 results; the continuation cursor is the next page number. |
| `sort` | string | No | `published` orders by publication date, newest first (the site's What's New listing). Omit for the site's default relevance/title order. |
| `text` | string | No | Full-text search words, e.g. `nationally significant infrastructure project`. |
| `title` | string | No | Words that must appear in the title, e.g. `Planning Act`. |
| `type` | string | No | Legislation type code (`ukpga`, `ukla`, `asp`, `asc`, `anaw`, `nia`, `uksi`, `wsi`, `ssi`, `nisr`, `eur`, `eudn`, `eudr`, ...) or family: `all`, `primary`, `secondary`, `primary+secondary` (default). Pattern: ^[a-z]{2,9}(\+[a-z]{2,9})?$. |
| `year` | number | No | Calendar year of the legislation. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items_per_page": 20,
  "observed_at_ms": 1798436824874,
  "page": 1,
  "query": {
    "sort": null,
    "text": null,
    "title": null,
    "type": "primary+secondary",
    "year": null
  },
  "results": [
    {
      "categories": [],
      "contents_url": "http://www.legislation.gov.uk/ukpga/2026/31/contents",
      "data_xml_url": "http://www.legislation.gov.uk/ukpga/2026/31/2026-12-14/data.xml",
      "document_class": "UnitedKingdomPublicGeneralAct",
      "id_uri": "http://www.legislation.gov.uk/id/ukpga/2026/31",
      "identifier": "ukpga/2026/31",
      "isbn": "9780105703358",
      "latest_version_url": "http://www.legislation.gov.uk/ukpga/2026/31/2026-12-14",
      "number": "31",
      "published": "2026-12-16T11:39:09.617668Z",
      "summary": "An Act to continue the Armed Forces Act 2006; to amend that Act and other enactments relating to the armed forces; to make provision about the reserve forces...",
      "title": "Armed Forces Act 2026",
      "type": "ukpga",
      "updated": "2026-12-22T14:15:37Z",
      "year": 2026
    }
  ],
  "source_url": "https://www.legislation.gov.uk/primary+secondary/data.feed",
  "start_index": 1,
  "total_results": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of the returned search results. |
| `items_per_page` | The maximum number of items returned in a single page, fixed at 20. |
| `results[].identifier` | The standard legislation identifier string composed of type, year, and number. |
| `results[].title` | The official title of the legislative document. |
| `results[].summary` | The long-title summary describing the purpose and scope of the legislation. |
| `results[].type` | The legislation type code, such as ukpga for UK Public General Acts or uksi for Statutory Instruments. |
| `results[].year` | The calendar year associated with the legislation as an integer. |
| `results[].number` | The official sequential legislation number assigned within that year, represented as a string. |
| `results[].published` | The ISO 8601 UTC timestamp indicating when the legislation was first published online. |
| `results[].contents_url` | The web URL pointing to the table of contents for the item. |

### Notes

- Results are paginated at 20 items per page using the 1-based `page` parameter.
- Setting `sort` to `published` orders items newest first; omitting it applies the default title and relevance sorting.
- Searches with zero matches return an HTTP 200 with an empty `results` array rather than an error.
- Identifiers obtained here can be passed directly to [legislation-gov-uk/get-contents](get-contents.md) or legislation-gov-uk/get-provision.
- Data comes from legislation.gov.uk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legislation-gov-uk/search-legislation.json`](../../../catalog/models/legislation-gov-uk/search-legislation.json) · Store page: https://www.sandbase.ai/model/legislation-gov-uk/search-legislation
