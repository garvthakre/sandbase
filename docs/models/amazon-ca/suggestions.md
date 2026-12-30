# Amazon Canada Suggestions API: pricing, parameters and code examples

`amazon-ca/suggestions` · data API · Amazon Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-ca%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand a partial keyword into the phrases Amazon.ca shoppers search for.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-ca/suggestions", "query": "massage gun"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-ca/suggestions', {'query': 'massage gun'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-ca/suggestions", {
  "query": "massage gun"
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
	result, err := c.Run(ctx, "amazon-ca/suggestions", sandbase.Params{
		"query": "massage gun",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-ca/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Maximum suggestions, 1-10. Default 10.  |
| `query` | string | yes | Prefix typed so far.  |

## Details

This API returns search autocomplete suggestions from Amazon Canada for a specified search prefix, along with ready-to-use search URLs for each recommendation. It requires a partial search term string and accepts an optional parameter to set the maximum number of suggestions.

### Use cases

- Powering real-time search autocomplete menus in shopping apps and e-commerce tools.
- Discovering long-tail keyword variants to optimize Amazon Canada product titles and listings.
- Identifying trending search phrases around specific seed product terms.
- Building keyword suggestion lists for advertising campaigns targeting Canadian shoppers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-ca/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "massage gun"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Maximum suggestions, 1-10. Default 10. |
| `query` | string | Yes | Prefix typed so far. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "CA",
  "observed_at_ms": 1798473959064,
  "query": "massage gun",
  "response_id": "1LDRNVI35P2QU",
  "suggestions": [
    {
      "department": null,
      "type": "KEYWORD",
      "url": "https://www.amazon.ca/s?k=massage+gun",
      "value": "massage gun"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of suggestions returned in the response. |
| `country` | Two-letter country code for the Amazon marketplace, such as "CA". |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the autocomplete data was captured. |
| `query` | The original keyword prefix submitted in the request. |
| `suggestions[].department` | The specific store department associated with the suggestion, or null for general sitewide suggestions. |
| `suggestions[].type` | The category classification of the suggestion, such as "KEYWORD". |
| `suggestions[].url` | The ready-to-use Amazon.ca search URL for the suggested phrase. |
| `suggestions[].value` | The completed search term or phrase suggested by Amazon. |

### Notes

- The `count` parameter accepts an integer from 1 to 10 and defaults to 10.
- Suggestions apply sitewide when `suggestions[].department` is null.
- Pass any returned `suggestions[].value` into [amazon-ca/search](search.md) to fetch structured product listings for that term.
- Data comes from Amazon Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-ca/suggestions.json`](../../../catalog/models/amazon-ca/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-ca/suggestions
