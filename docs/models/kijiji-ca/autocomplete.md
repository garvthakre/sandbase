# Kijiji Canada Autocomplete API: pricing, parameters and code examples

`kijiji-ca/autocomplete` · data API · Kijiji Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kijiji-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kijiji-ca%2Fautocomplete#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a partial or ambiguous keyword into the phrase and category_id Kijiji itself suggests.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fautocomplete#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fautocomplete#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kijiji-ca/autocomplete", "query": "honda civ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kijiji-ca/autocomplete', {'query': 'honda civ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kijiji-ca/autocomplete", {
  "query": "honda civ"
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
	result, err := c.Run(ctx, "kijiji-ca/autocomplete", sandbase.Params{
		"query": "honda civ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kijiji-ca/autocomplete` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | 1 to 10, default 5.  |
| `query` | string | yes | Keyword prefix, 1 to 100 characters.  |

## Details

The Kijiji Canada Autocomplete API returns search keyword completions and their relevant category mappings based on a partial search query. It requires a prefix string of 1 to 100 characters and optionally accepts a result limit.

### Use cases

- Populate search bar auto-suggestions as users type keywords into a marketplace interface.
- Identify the most relevant Kijiji category IDs for user search terms before executing a search.
- Correct misspelled or incomplete automotive and merchandise queries against common marketplace search terms.
- Extract category hierarchies associated with popular product search phrases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kijiji-ca/autocomplete" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "honda civ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | 1 to 10, default 5. |
| `query` | string | Yes | Keyword prefix, 1 to 100 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "country": "CA",
  "observed_at_ms": 1798476044622,
  "query": "honda civ",
  "suggestions": [
    {
      "categories": [
        {
          "id": "174",
          "name": "Cars & Trucks"
        }
      ],
      "completion": "honda civic"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of completion suggestions returned in the response array. |
| `country` | The two-letter ISO country code for the marketplace region, which is CA for Canada. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the autocomplete data was retrieved. |
| `query` | The original search prefix string submitted in the request. |
| `suggestions[]` | A list of suggested search term completions matching the prefix. |
| `suggestions[].completion` | The recommended full keyword string corresponding to the input prefix. |
| `suggestions[].categories[]` | The list of categories associated with the suggested completion keyword. |
| `suggestions[].categories[].id` | The unique numerical identifier for the suggested category, formatted as a string. |
| `suggestions[].categories[].name` | The human-readable display name of the suggested category. |

### Notes

- The query parameter accepts between 1 and 100 characters.
- The limit parameter controls the number of returned suggestions, accepting values from 1 to 10 with a default of 5.
- Category IDs returned in suggestions[].categories[].id can be passed directly to [kijiji-ca/search-listings](search-listings.md) to scope listing queries.
- Data comes from Kijiji Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kijiji-ca/autocomplete.json`](../../../catalog/models/kijiji-ca/autocomplete.json) · Store page: https://www.sandbase.ai/model/kijiji-ca/autocomplete
