# Cars & Bids Suggest API: pricing, parameters and code examples

`carsandbids/suggest` · data API · Cars & Bids · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-bids.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsandbids%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a loose car name to the search phrases the site itself proposes before calling `search_auctions`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsandbids/suggest", "text": "bmw m3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsandbids/suggest', {'text': 'bmw m3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsandbids/suggest", {
  "text": "bmw m3"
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
	result, err := c.Run(ctx, "carsandbids/suggest", sandbase.Params{
		"text": "bmw m3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsandbids/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `text` | string | yes | Partial search text.  |

## Details

The Cars & Bids Suggest API returns recommended search queries based on a partial vehicle make or model input string. It accepts a single parameter, `text`, and provides canonical vehicle search phrases matching the platform's search box. These suggestions can be used directly as query terms for downstream auction searches.

### Use cases

- Populate real-time autocomplete dropdowns in custom automotive search interfaces.
- Map informal or partial model names to specific vehicle generations before searching.
- Validate user-entered search queries against known make and model index terms.
- Generate related search query recommendations for automotive data collection workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsandbids/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "bmw m3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | Yes | Partial search text. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "observed_at_ms": 1798474345785,
  "predictions": [
    "BMW E46 M3"
  ],
  "text": "bmw m3"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested search queries returned for the input text. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the suggestion data was generated. |
| `predictions` | A list of predicted search query strings matching the input text. |
| `predictions[]` | A single suggested search phrase, formatted as a specific vehicle make, generation, or model. |
| `text` | The exact input search string submitted in the request. |

### Notes

- The `text` field accepts partial strings, model numbers, or lowercase phrases such as 'bmw m3'.
- Each string in `predictions` can be used directly as a search term in [carsandbids/search-auctions](search-auctions.md).
- If no vehicle matches the input text, `predictions` returns an empty array and `count` is 0.
- Data comes from Cars & Bids and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsandbids/suggest.json`](../../../catalog/models/carsandbids/suggest.json) · Store page: https://www.sandbase.ai/model/carsandbids/suggest
