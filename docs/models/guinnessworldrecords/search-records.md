# Guinness World Records Search Records API: pricing, parameters and code examples

`guinnessworldrecords/search-records` · data API · Guinness World Records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/guinness-world-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=guinnessworldrecords%2Fsearch-records#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding official world record titles, slugs, URLs, and statuses matching a topic or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=guinnessworldrecords%2Fsearch-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=guinnessworldrecords%2Fsearch-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "guinnessworldrecords/search-records", "query": "tallest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('guinnessworldrecords/search-records', {'query': 'tallest'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("guinnessworldrecords/search-records", {
  "query": "tallest"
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
	result, err := c.Run(ctx, "guinnessworldrecords/search-records", sandbase.Params{
		"query": "tallest",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/guinnessworldrecords/search-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum number of records to return (default 20, max 50).  |
| `query` | string | yes | Search keywords (e.g. 'tallest', 'fastest', 'marathon', 'oldest').  |

## Details

This API searches the official Guinness World Records database by keyword and returns matching record entries along with pagination metadata. It requires a search query string, with optional parameters to control the page number and number of results per page. Each record entry includes identifiers, titles, public URLs, and record status details.

### Use cases

- Look up official record titles and slugs associated with a specific topic or keyword.
- Check whether a record status is currently active or discontinued.
- Retrieve official Guinness World Record URLs to link out to verified record pages.
- Collect record identifiers to fetch detailed record data through the get-record endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/guinnessworldrecords/search-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "tallest"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of records to return (default 20, max 50). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search keywords (e.g. 'tallest', 'fastest', 'marathon', 'oldest'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "page": 1,
  "query": "tallest",
  "records": [
    {
      "categories": [],
      "consultants_only": true,
      "id": "15-503494",
      "locations": [],
      "pub_date": null,
      "slug": "503494-highest-earning-videogame-created-in-roblox",
      "status": "Active",
      "title": "Highest-earning videogame created in Roblox",
      "url": "https://www.guinnessworldrecords.com/world-records/503494-highest-earning-videogame-created-in-roblox"
    }
  ],
  "source_url": "https://apiv1.guinnessworldrecords.com/search?term=tallest&page=1&type=record&max=20",
  "total_items": 5689,
  "total_pages": 285
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | Current 1-based page number returned in the response. |
| `total_items` | Total count of records matching the search query. |
| `total_pages` | Total number of result pages available based on the item count and page limit. |
| `records[].id` | Unique internal identifier assigned to the record entry. |
| `records[].slug` | URL-friendly string identifier containing the record number and title. |
| `records[].title` | Official title of the world record entry. |
| `records[].status` | Current state of the record, such as "Active". |
| `records[].url` | Full web address to the record's page on the official Guinness World Records website. |
| `records[].locations[]` | Geographical location string where the record was achieved, such as city, state, and country. |
| `records[].consultants_only` | Boolean flag indicating whether access to full record details is restricted to consultants. |

### Notes

- Results default to 20 records per request, with a maximum limit of 50 via the `limit` parameter.
- Pagination uses 1-based indexing passed through the `page` parameter.
- You can use the record slug or ID with [guinnessworldrecords/get-record](get-record.md) to retrieve complete record descriptions and history.
- Data comes from Guinness World Records and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/guinnessworldrecords/search-records.json`](../../../catalog/models/guinnessworldrecords/search-records.json) · Store page: https://www.sandbase.ai/model/guinnessworldrecords/search-records
