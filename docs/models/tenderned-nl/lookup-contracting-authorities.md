# TenderNed Lookup Contracting Authorities API: pricing, parameters and code examples

`tenderned-nl/lookup-contracting-authorities` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Flookup-contracting-authorities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve a buyer name (`gemeente Utrecht`, `Rijkswaterstaat`) to `authority_id` values for search_notices.authority_ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Flookup-contracting-authorities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Flookup-contracting-authorities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/lookup-contracting-authorities", "query": "Gemeente Vlissingen"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/lookup-contracting-authorities', {'query': 'Gemeente Vlissingen'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/lookup-contracting-authorities", {
  "query": "Gemeente Vlissingen"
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
	result, err := c.Run(ctx, "tenderned-nl/lookup-contracting-authorities", sandbase.Params{
		"query": "Gemeente Vlissingen",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/lookup-contracting-authorities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index.  |
| `query` | string |  | Name fragment.  |
| `page_size` | number |  | Rows per page; the site rejects more than 100.  |
| `continuation` | string |  | `next_page` of a previous call, as a string; overrides `page`. Pattern: ^[0-9]{1,6}$.  |

## Details

This API searches the register of Dutch contracting authorities (aanbestedende diensten) by name fragment. It returns authority identifiers, official names, and registered postal addresses. The primary input is a search query string, supported by optional pagination parameters.

### Use cases

- Resolve buyer names like municipalities or ministries to authority IDs for filtering procurement notices.
- Retrieve the registered street address and city of a Dutch public sector buyer.
- Implement autocomplete or validation for public buyer names in procurement workflows.
- Verify whether an organization is registered as an active contracting authority on TenderNed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/lookup-contracting-authorities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Gemeente Vlissingen"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | `next_page` of a previous call, as a string; overrides `page`. Pattern: ^[0-9]{1,6}$. |
| `page` | number | No | Zero-based page index. |
| `page_size` | number | No | Rows per page; the site rejects more than 100. |
| `query` | string | No | Name fragment. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authorities": [
    {
      "address": {
        "city": "Vlissingen",
        "house_number": "1",
        "street": "Paul Krugerstraat"
      },
      "authority_id": "d7e57be7903c4737f65303c3df9aa819",
      "name": "Gemeente Vlissingen"
    }
  ],
  "count": 1,
  "country": "NL",
  "has_next": false,
  "language": "nl",
  "next_page": null,
  "observed_at_ms": 1798476632954,
  "page": 0,
  "page_size": 20,
  "query": "Gemeente Vlissingen",
  "time_zone": "Europe/Amsterdam",
  "total_count": 1,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `authorities[].authority_id` | Unique 32-character hexadecimal identifier for the contracting authority. |
| `authorities[].name` | Official registered name of the contracting authority. |
| `authorities[].address.street` | Street name of the authority's registered office. |
| `authorities[].address.house_number` | House or building number of the authority's registered office. |
| `authorities[].address.city` | City where the authority is registered. |
| `total_count` | Total number of contracting authorities matching the query across all pages. |
| `has_next` | Boolean flag indicating whether more pages of results are available. |
| `next_page` | Pagination token to provide in the continuation parameter for the next page, or null if no further pages exist. |

### Notes

- The query parameter performs a substring match against authority names, and results are returned in alphabetical order.
- The page_size parameter accepts up to 100 rows per request; requests exceeding 100 are rejected.
- Paginate using the zero-based page parameter, or pass the next_page value into the continuation parameter to override page index navigation.
- Obtained authority_id values can be passed directly to search filters in [tenderned-nl/search-notices](search-notices.md).
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/lookup-contracting-authorities.json`](../../../catalog/models/tenderned-nl/lookup-contracting-authorities.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/lookup-contracting-authorities
