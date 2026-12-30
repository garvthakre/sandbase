# Aritzia US Suggest API: pricing, parameters and code examples

`aritzia/suggest` · data API · Aritzia US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aritzia-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aritzia%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search when the wording is uncertain, or to discover category ids for a term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aritzia/suggest", "query": "dress"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aritzia/suggest', {'query': 'dress'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aritzia/suggest", {
  "query": "dress"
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
	result, err := c.Run(ctx, "aritzia/suggest", sandbase.Params{
		"query": "dress",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aritzia/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Partial or full search text, e.g. dre.  |
| `country` | string |  | Country.  |
| `language` | string |  | Language.  |

## Details

The Aritzia US Suggest API returns typeahead search suggestions for a given full or partial text query. Each suggestion includes a popularity score, matching product counts, and relevant category identifiers. Requests require a search query string and accept optional country, language, and limit parameters.

### Use cases

- Building an interactive typeahead autocomplete menu for storefront search bars.
- Discovering valid category IDs associated with a keyword before applying search filters.
- Ranking alternative search terms by customer popularity and search volume.
- Checking catalog depth for given fashion terms using the matching product counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aritzia/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dress"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country. |
| `language` | string | No | Language. |
| `limit` | number | No | Limit. |
| `query` | string | Yes | Partial or full search text, e.g. dre. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "US",
  "language": "en",
  "observed_at_ms": 1798474419259,
  "query": "dress",
  "suggestions": [
    {
      "categories": [
        {
          "count": 838,
          "id": "sale"
        }
      ],
      "popularity": 47127,
      "product_count": 1252,
      "query": "dress"
    }
  ],
  "total": 329
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the response data was retrieved. |
| `count` | The number of suggestion objects returned in the current response. |
| `total` | The total number of available query suggestions matching the input text. |
| `suggestions[].query` | The suggested search phrase matching or expanding the input string. |
| `suggestions[].popularity` | A numerical score indicating relative search frequency or popularity. |
| `suggestions[].product_count` | Total number of products in the catalog that match the suggested query. |
| `suggestions[].categories[].id` | Unique slug or identifier for a category relevant to the suggested query. |
| `suggestions[].categories[].count` | Number of matching items available under this specific category. |

### Notes

- The `query` parameter accepts partial prefixes such as "dre" as well as complete terms.
- Use the `limit` parameter to restrict the maximum number of items returned in `suggestions[]`.
- Selected suggestion terms can be passed directly to [aritzia/search](search.md) to obtain complete product listings.
- Data comes from Aritzia US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aritzia/suggest.json`](../../../catalog/models/aritzia/suggest.json) · Store page: https://www.sandbase.ai/model/aritzia/suggest
