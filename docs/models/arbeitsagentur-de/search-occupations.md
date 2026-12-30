# Bundesagentur für Arbeit Search Occupations API: pricing, parameters and code examples

`arbeitsagentur-de/search-occupations` · data API · Bundesagentur für Arbeit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bundesagentur-f-r-arbeit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=arbeitsagentur-de%2Fsearch-occupations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up official German occupation names and BERUFENET IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=arbeitsagentur-de%2Fsearch-occupations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=arbeitsagentur-de%2Fsearch-occupations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "arbeitsagentur-de/search-occupations", "query": "Software"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('arbeitsagentur-de/search-occupations', {'query': 'Software'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("arbeitsagentur-de/search-occupations", {
  "query": "Software"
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
	result, err := c.Run(ctx, "arbeitsagentur-de/search-occupations", sandbase.Params{
		"query": "Software",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/arbeitsagentur-de/search-occupations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based results page (default 0).  |
| `limit` | number |  | Maximum occupations to return from this page (default 20, max 20).  |
| `query` | string | yes | Occupation search keyword (suchwort).  |
| `continuation` | string |  | Opaque continuation cursor from the previous page.  |

## Details

This API searches the official German BERUFENET occupations directory provided by the Bundesagentur für Arbeit. It requires a keyword query and returns matching occupational titles, their official BERUFENET identifiers, and occupational group codes. Results support pagination using standard page numbers or opaque continuation cursors.

### Use cases

- Normalize free-text job titles into official German BERUFENET occupational titles.
- Map job postings to standard German occupational classifications (group_id).
- Populate autocomplete fields in recruitment and HR software for German roles.
- Find BERUFENET occupation IDs needed for querying downstream German labor market statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/arbeitsagentur-de/search-occupations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Software"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation cursor from the previous page. |
| `limit` | number | No | Maximum occupations to return from this page (default 20, max 20). |
| `page` | number | No | 0-based results page (default 0). |
| `query` | string | Yes | Occupation search keyword (suchwort). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "group_id": 4910,
      "id": 27272,
      "name": "3-D-Artist"
    }
  ],
  "page": 0,
  "query": "Software",
  "total_count": 3569
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of occupation records returned in the current response page. |
| `items[]` | A list of occupation entries matching the search keyword. |
| `items[].group_id` | The numeric identifier representing the broader occupational group classification. |
| `items[].id` | The unique numeric BERUFENET identifier for the specific occupation. |
| `items[].name` | The official standardized German name of the occupation. |
| `page` | The zero-based index of the returned page. |
| `query` | The search keyword string used to filter the occupations directory. |
| `total_count` | The total number of occupations matching the search keyword across all pages. |

### Notes

- Pagination is 0-based and can be controlled using the `page` parameter or by passing the `continuation` cursor from previous responses.
- The maximum and default page size (`limit`) is 20 items per request.
- BERUFENET IDs returned by this endpoint can be used as filters when querying [arbeitsagentur-de/search-jobs](search-jobs.md) or looking up compensation data via [arbeitsagentur-de/get-salary-stats](get-salary-stats.md).
- Data comes from Bundesagentur für Arbeit and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/arbeitsagentur-de/search-occupations.json`](../../../catalog/models/arbeitsagentur-de/search-occupations.json) · Store page: https://www.sandbase.ai/model/arbeitsagentur-de/search-occupations
