# ONS Content Search API: pricing, parameters and code examples

`ons-gov-uk/search` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the CDID and dataset of a series ("CPI annual rate" -> D7G7 in MM23), to resolve a CDID to its page, or to list bulletins and datasets on a subject.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/search", "query": "CPI annual rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/search', {'query': 'CPI annual rate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/search", {
  "query": "CPI annual rate"
});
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
	result, err := c.Run(ctx, "ons-gov-uk/search", sandbase.Params{
		"query": "CPI annual rate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cdid` | string |  | Restrict to time series with this 4-character series code (case-insensitive). Pattern: ^[A-Za-z0-9]{2,8}$.  |
| `sort` | string |  | Sort.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Free-text query (series title words, CDID, subject). Optional when a filter is given.  |
| `topic` | string |  | Restrict to one topic id (the ids in the `topics` facet, e.g. 1245). Pattern: ^[0-9]{1,8}$.  |
| `offset` | number |  | Zero-based offset; pass `next_offset` from the previous page.  |
| `dataset_id` | string |  | Restrict to time series of this dataset code (MM23, PN2, LMS ...). Pattern: ^[A-Za-z0-9]{2,12}$.  |
| `uri_prefix` | string |  | Restrict to pages under this website path, e.g. /economy/inflationandpriceindices. Pattern: ^/[A-Za-z0-9/_-]{0,200}$.  |
| `content_type` | string |  | Restrict to one content type (the index's own type names).  |

## Details

Searches the Office for National Statistics (ONS) content index for time series, releases, datasets, bulletins, and ad hoc publications. It accepts free-text keywords or precise identifiers like series CDIDs, dataset IDs, and topic codes. Returned items include titles, publication paths, and identifiers needed to retrieve underlying data.

### Use cases

- Identify the CDID and dataset code for specific economic measures like the annual CPI rate.
- Locate the direct ONS website URI for statistical releases or ad hoc data tables.
- Filter content under a specific taxonomy path, such as inflation and price indices.
- Analyze content volume and distribution across topics and publication formats using facet counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "CPI annual rate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cdid` | string | No | Restrict to time series with this 4-character series code (case-insensitive). Pattern: ^[A-Za-z0-9]{2,8}$. |
| `content_type` | string | No | Restrict to one content type (the index's own type names). |
| `dataset_id` | string | No | Restrict to time series of this dataset code (MM23, PN2, LMS ...). Pattern: ^[A-Za-z0-9]{2,12}$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Zero-based offset; pass `next_offset` from the previous page. |
| `query` | string | No | Free-text query (series title words, CDID, subject). Optional when a filter is given. |
| `sort` | string | No | Sort. |
| `topic` | string | No | Restrict to one topic id (the ids in the `topics` facet, e.g. 1245). Pattern: ^[0-9]{1,8}$. |
| `uri_prefix` | string | No | Restrict to pages under this website path, e.g. /economy/inflationandpriceindices. Pattern: ^/[A-Za-z0-9/_-]{0,200}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_types": [
    {
      "count": 4566,
      "type": "timeseries"
    }
  ],
  "count": 7725,
  "distinct_items_count": 7221,
  "items": [
    {
      "cdid": null,
      "dataset_id": null,
      "edition": null,
      "finalised": null,
      "keywords": [],
      "published": null,
      "release_date": "2024-05-21T23:00:00.000Z",
      "summary": null,
      "title": "Contributions of housing components to the annual CPI inflation rate, January 2015 to April 2024 (percentage points)",
      "topics": [
        "1245"
      ],
      "type": "static_adhoc",
      "uri": "/economy/inflationandpriceindices/adhocs/2085contributionsofhousingcomponentstotheannualcpiinflationratejanuary2015toapril2024percentagepoints",
      "url": "https://www.ons.gov.uk/economy/inflationandpriceindices/adhocs/2085contributionsofhousingcomponentstotheannualcpiinflationratejanuary2015toapril2024percentag..."
    }
  ],
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798477828487,
  "offset": 0,
  "query": "CPI annual rate",
  "source_url": "https://api.beta.ons.gov.uk/v1/search?q=CPI+annual+rate&sort=relevance&limit=10&offset=0&highlight=false",
  "topics": [
    {
      "count": 4459,
      "id": "1245"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching content items found across all types. |
| `content_types[].type` | Identifier for the publication type, such as 'timeseries', 'release', or 'static_adhoc'. |
| `content_types[].count` | Number of matching results that share this specific content type. |
| `items[].title` | Title or headline of the matching document or series. |
| `items[].cdid` | Four-character ONS series identifier code, or null if the item is not a time series. |
| `items[].dataset_id` | Identifier code for the parent dataset (e.g., 'MM23'), or null for non-series content. |
| `items[].release_date` | Publication or scheduled release timestamp formatted in ISO 8601 UTC. |
| `items[].uri` | Relative website path for the item on the ONS website. |
| `topics[].id` | Numeric topic identifier category associated with the search matches. |
| `next_offset` | Integer offset value to supply in subsequent requests for pagination. |

### Notes

- Pagination uses zero-based indexing via `offset` and `limit`; pass `next_offset` from the response to fetch the next page.
- Time series results return `cdid` and `dataset_id` values, which can be passed directly to [ons-gov-uk/timeseries](timeseries.md) or [ons-gov-uk/observation](observation.md) to fetch data points.
- Queries can be scoped without text using filters such as `cdid` (2–8 characters), `topic`, or a `uri_prefix` starting with a slash.
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/search.json`](../../../catalog/models/ons-gov-uk/search.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/search
