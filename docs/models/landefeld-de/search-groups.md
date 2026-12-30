# Landefeld industrial parts catalogue Search Groups API: pricing, parameters and code examples

`landefeld-de/search-groups` · data API · Landefeld industrial parts catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/landefeld-industrial-parts-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=landefeld-de%2Fsearch-groups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Landefeld product groups and taxonomy categories by query string with an optional result limit to locate industrial catalogue sections.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fsearch-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fsearch-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "landefeld-de/search-groups", "query": "KH 14 B E"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('landefeld-de/search-groups', {'query': 'KH 14 B E'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("landefeld-de/search-groups", {
  "query": "KH 14 B E"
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
	result, err := c.Run(ctx, "landefeld-de/search-groups", sandbase.Params{
		"query": "KH 14 B E",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/landefeld-de/search-groups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hits to return (default 20). The endpoint has no offset; raise the limit for more.  |
| `query` | string | yes | Search term (German works best; the anonymous index is the German one).  |

## Details

This API performs full-text search across the Landefeld catalogue to return matching product groups and categories. It accepts a search query string and an optional result limit. It is designed to navigate catalogue taxonomy rather than returning individual part numbers.

### Use cases

- Locate the category or group for a generic product term like 'Kugelhahn' or 'Steckverschraubung'.
- Identify catalogue sections to explore before fetching individual articles via downstream endpoints.
- Map user-entered German industrial search queries to specific category IDs.
- Build a catalogue search navigation bar that directs users to high-level product groupings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/landefeld-de/search-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "KH 14 B E"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum hits to return (default 20). The endpoint has no offset; raise the limit for more. |
| `query` | string | Yes | Search term (German works best; the anonymous index is the German one). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "country": "DE",
  "currency": "EUR",
  "groups": [],
  "language": "de",
  "limit": 20,
  "observed_at_ms": 1798474493465,
  "query": "KH 14 B E",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of group results returned in this response. |
| `country` | The two-letter ISO country code associated with the search context, such as DE. |
| `currency` | The three-letter ISO currency code used for the catalogue data, such as EUR. |
| `language` | The two-letter language code of the search index, such as de. |
| `limit` | The maximum number of hits requested for this search operation. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search was executed. |
| `query` | The exact search query string that was executed. |
| `total` | The total number of matching groups found in the index. |

### Notes

- Search terms should be provided in German because queries run against the German catalogue index.
- Pagination offset is not supported; increase the limit parameter to retrieve more results in a single request.
- This endpoint returns category and group structures; use [landefeld-de/search-articles](search-articles.md) to search directly for specific part numbers.
- Follow matching group hits by calling [landefeld-de/list-group-articles](list-group-articles.md) or category hits with [landefeld-de/browse-catalog](browse-catalog.md).
- Data comes from Landefeld industrial parts catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/landefeld-de/search-groups.json`](../../../catalog/models/landefeld-de/search-groups.json) · Store page: https://www.sandbase.ai/model/landefeld-de/search-groups
