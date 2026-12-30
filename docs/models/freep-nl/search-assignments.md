# Freep interim assignments Search Assignments API: pricing, parameters and code examples

`freep-nl/search-assignments` · data API · Freep interim assignments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freep-interim-assignments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freep-nl%2Fsearch-assignments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Dutch interim assignments using keyword queries. Filter by province and segment to retrieve matching contract postings and organization details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Fsearch-assignments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Fsearch-assignments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freep-nl/search-assignments", "query": "query="}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freep-nl/search-assignments', {'query': 'query='})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freep-nl/search-assignments", {
  "query": "query="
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
	result, err := c.Run(ctx, "freep-nl/search-assignments", sandbase.Params{
		"query": "query=",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freep-nl/search-assignments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Free-text keywords. Every whitespace-separated word must occur (case-insensitive substring) in the title, hiring organisation, segment or province, which reproduces the site's own client-side search without the…  |
| `cursor` | string |  | Opaque continuation from a previous page's `next_cursor` (an offset into the filtered, newest-first result set). Omit for the first page.  |
| `segment` | string |  | Exact segment (category) name as the site spells it, e.g. `ICT Informatievoorziening`, `Juridisch`, `Financieel Economisch` (24 values; the `available_segments` facet of list_assignments lists them with counts).…  |
| `province` | string |  | Dutch province name as the site spells it, e.g. `Utrecht`, `Zuid-Holland`, `Noord-Brabant` (the `available_provinces` facet lists the ones in use). Matched case-insensitively after trimming.  |
| `page_size` | number |  | Items per page (default 50, max 200).  |

## Details

This endpoint performs a keyword search across all open interim assignments on Freep.nl. It matches every whitespace-separated word in your query against the assignment title, hiring organisation, segment, or province. You can optionally narrow results using province and segment filters, and navigate large result sets with cursor-based pagination.

### Use cases

- Search for open interim contracts mentioning specific technologies or programming languages.
- Find available freelance opportunities within a targeted municipality or public organization.
- Monitor role-specific postings such as project manager or legal advisor across the Netherlands.
- Filter active assignments within a specialized segment down to a specific Dutch province.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freep-nl/search-assignments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "query="}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's `next_cursor` (an offset into the filtered, newest-first result set). Omit for the first page. |
| `page_size` | number | No | Items per page (default 50, max 200). |
| `province` | string | No | Dutch province name as the site spells it, e.g. `Utrecht`, `Zuid-Holland`, `Noord-Brabant` (the `available_provinces` facet lists the ones in use). Matched case-insensitively after trimming. |
| `query` | string | Yes | Free-text keywords. Every whitespace-separated word must occur (case-insensitive substring) in the title, hiring organisation, segment or province, which reproduces the site's own client-side search without the 10-result cap of the API's `query=` parameter. |
| `segment` | string | No | Exact segment (category) name as the site spells it, e.g. `ICT Informatievoorziening`, `Juridisch`, `Financieel Economisch` (24 values; the `available_segments` facet of list_assignments lists them with counts). Matched case-insensitively after trimming. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assignments": [],
  "available_provinces": [
    {
      "count": 121,
      "name": "Gelderland"
    }
  ],
  "available_segments": [
    {
      "count": 118,
      "name": "ICT Informatievoorziening"
    }
  ],
  "count": 0,
  "listing_url": "https://api.freep.nl/v1/assignments",
  "next_cursor": null,
  "observed_at_ms": 1798473101741,
  "offset": 0,
  "province": null,
  "query": "query=",
  "segment": null,
  "site_total": 611,
  "total_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assignments` | List of assignment objects that match all search query terms and optional filter criteria. |
| `available_provinces` | Array of province facet objects containing the province name and current total count of active assignments. |
| `available_segments` | Array of category facet objects containing the segment name and current total count of active assignments. |
| `count` | The number of matching assignment items returned in the current page. |
| `listing_url` | The source URL used to retrieve the active assignment data. |
| `next_cursor` | Opaque pagination token to retrieve the next page of results, or null when on the last page. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the source data was fetched. |
| `site_total` | The total number of open assignments published across the entire site regardless of filters. |
| `total_count` | The total number of assignments matching the given query and filter parameters. |

### Notes

- Queries are split by whitespace, and every word must match case-insensitively within the title, organization, segment, or province.
- Pagination uses the `cursor` parameter; pass the string returned in `next_cursor` to fetch subsequent pages (page sizes range from 1 to 200, defaulting to 50).
- If no assignments match the search terms, `assignments` is returned as an empty array and `total_count` is 0.
- To browse all open postings without free-text matching, use [freep-nl/list-assignments](list-assignments.md).
- Data comes from Freep interim assignments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freep-nl/search-assignments.json`](../../../catalog/models/freep-nl/search-assignments.json) · Store page: https://www.sandbase.ai/model/freep-nl/search-assignments
