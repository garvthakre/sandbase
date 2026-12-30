# BIS Data Portal bulk statistics Search API: pricing, parameters and code examples

`data-bis/search` · data API · BIS Data Portal bulk statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bis-data-portal-bulk-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-bis%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find series keys by words ('commercial property prices Switzerland') or browse a topic's series (query '*' with topic CPP).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-bis/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-bis/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-bis/search", {});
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
	result, err := c.Run(ctx, "data-bis/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-bis/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page.  |
| `query` | string |  | Search words; '*' matches everything.  |
| `topic` | string |  | Topic (category) id filter, e.g. RPP or CPP. Pattern: ^[A-Za-z0-9_]{1,32}$.  |
| `page_size` | number |  | Items per page, 1 to 100. The portal's own minimum is 3; smaller pages are cut from a larger portal page.  |

## Details

This API searches Bank for International Settlements (BIS) Data Portal series titles using free-text queries and an optional topic filter. It accepts a JSON body with search terms, a topic identifier, and pagination arguments, returning a list of series with their identifiers, coverage dates, reporting frequencies, and latest values. It is used to discover specific dataflow and series keys before retrieving observation data.

### Use cases

- Locate series keys for specific macroeconomic indicators using keyword searches such as 'commercial property prices Switzerland'.
- List all indexed statistical series under a specific category by passing a wildcard query with a topic filter like 'CPP' or 'CBPOL'.
- Check the latest recorded value and observation period for a country's policy rates or property indices.
- Verify the start and end date ranges for statistical time series before extracting full observation histories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-bis/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 0-based page. |
| `page_size` | number | No | Items per page, 1 to 100. The portal's own minimum is 3; smaller pages are cut from a larger portal page. |
| `query` | string | No | Search words; '*' matches everything. |
| `topic` | string | No | Topic (category) id filter, e.g. RPP or CPP. Pattern: ^[A-Za-z0-9_]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "country": "Brazil",
      "country_code": "BR",
      "dataflow_id": "WS_CBPOL",
      "end_date": "2026-12-21",
      "end_value": "13.75",
      "frequency": "D",
      "last_updated": "2026-12-22T08:48:33.149Z",
      "portal_dataflow_id": "BIS,WS_CBPOL,1.0",
      "series_key": "D.BR",
      "source_url": "https://data.bis.org/topics/CBPOL/BIS,WS_CBPOL,1.0/D.BR",
      "start_date": "1986-06-04",
      "title": "Central bank policy rates, Brazil",
      "topic_id": "CBPOL",
      "topic_name": "Central bank policy rates",
      "unit": "Per cent per year",
      "unit_code": "368"
    }
  ],
  "observed_at_ms": 1798474773713,
  "page": 0,
  "page_size": 20,
  "query": "*",
  "retrieved_at": "2026-12-28T16:19:31Z",
  "source_url": "https://data.bis.org/search?q=*",
  "topic": null,
  "total_items": 1317215
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].series_key` | Unique series key within the dataflow, combining dimensions such as frequency and country code. |
| `items[].dataflow_id` | Identifier of the dataflow containing the series, such as 'WS_CBPOL'. |
| `items[].title` | Human-readable title describing the statistical indicator and geographic entity. |
| `items[].country_code` | Two-letter country code for the entity tracked by the series, such as 'BR' or 'BE'. |
| `items[].frequency` | Data collection frequency, represented as a code such as 'D' for daily or 'M' for monthly. |
| `items[].end_value` | Latest recorded value for the series, expressed as a string representation of a number. |
| `items[].last_updated` | ISO 8601 timestamp of when the series entry was last updated in the portal index. |
| `total_items` | Total count of indexed series matching the provided search query and topic filter. |

### Notes

- The 'query' field accepts text terms or '*' to match everything, and 'topic' restricts results to alphanumeric topic codes up to 32 characters.
- Pagination is 0-based via the 'page' parameter, and 'page_size' accepts values from 1 to 100.
- The search index contains a subset of series compared to full bulk data files for certain topics.
- Identified series keys and dataflow identifiers can be retrieved in detail using [data-bis/records-get](records-get.md) or [data-bis/records-list](records-list.md).
- Data comes from BIS Data Portal bulk statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-bis/search.json`](../../../catalog/models/data-bis/search.json) · Store page: https://www.sandbase.ai/model/data-bis/search
