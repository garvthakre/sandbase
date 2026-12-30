# Amazon UK Suggestions API: pricing, parameters and code examples

`amazon-co-uk/suggestions` · data API · Amazon UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-uk%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Return Amazon.co.uk's public keyword autocomplete suggestions for a search prefix.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-uk/suggestions", "prefix": "echo dot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-uk/suggestions', {'prefix': 'echo dot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-uk/suggestions", {
  "prefix": "echo dot"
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
	result, err := c.Run(ctx, "amazon-co-uk/suggestions", sandbase.Params{
		"prefix": "echo dot",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-uk/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum suggestions to request (Amazon's own search box asks for 11).  |
| `prefix` | string | yes | The partial search text, as typed in the Amazon.co.uk search box.  |

## Details

The Amazon UK Suggestions API retrieves public autocomplete search queries from Amazon.co.uk for a given query prefix. It requires a text prefix and accepts an optional limit parameter to set the maximum number of returned suggestions.

### Use cases

- Powering real-time search box autocomplete in e-commerce apps targeting UK shoppers.
- Conducting Amazon UK keyword research to identify common customer search phrases.
- Monitoring brand and product keyword variations suggested by Amazon's search algorithm.
- Expanding root search terms before querying product catalog endpoints like [amazon-co-uk/search](search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-uk/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "echo dot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum suggestions to request (Amazon's own search box asks for 11). |
| `prefix` | string | Yes | The partial search text, as typed in the Amazon.co.uk search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alias": "aps",
  "count": 10,
  "country": "GB",
  "observed_at_ms": 1798473950130,
  "prefix": "echo dot",
  "suggestions": [
    {
      "ref_tag": "nb_sb_ss_mvt-t11-ranker_1_8",
      "search_url": "https://www.amazon.co.uk/s?k=echo+dot",
      "type": "KEYWORD",
      "value": "echo dot"
    }
  ],
  "url": "https://completion.amazon.co.uk/api/2017/suggestions?limit=11&prefix=echo+dot&suggestion-type=KEYWORD&page-type=Gateway&alias=aps&site-variant=desktop&versio..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of suggestion records returned in the response array. |
| `country` | Two-letter country code of the marketplace, such as "GB". |
| `observed_at_ms` | Timestamp of the suggestion request in milliseconds since the Unix epoch. |
| `prefix` | The search prefix string that generated these autocomplete suggestions. |
| `suggestions[].value` | The suggested keyword phrase. |
| `suggestions[].search_url` | Direct Amazon.co.uk URL that executes a search for the suggested phrase. |
| `suggestions[].type` | The category of the suggestion, such as "KEYWORD". |
| `suggestions[].ref_tag` | Amazon's internal reference tracking tag associated with the autocomplete result. |

### Notes

- The limit parameter controls the maximum number of suggestions requested; Amazon's standard desktop search bar asks for 11.
- The prefix input expects the raw partial text as a user would type it in the search bar.
- To retrieve full catalog listings for a suggestion, pass suggestions[].value into [amazon-co-uk/search](search.md).
- Data comes from Amazon UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-uk/suggestions.json`](../../../catalog/models/amazon-co-uk/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-co-uk/suggestions
