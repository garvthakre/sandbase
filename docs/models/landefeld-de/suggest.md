# Landefeld industrial parts catalogue Suggest API: pricing, parameters and code examples

`landefeld-de/suggest` · data API · Landefeld industrial parts catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/landefeld-industrial-parts-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=landefeld-de%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Autocomplete, or discovering the shop's vocabulary before a search_groups call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "landefeld-de/suggest", "prefix": "Kugel"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('landefeld-de/suggest', {'prefix': 'Kugel'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("landefeld-de/suggest", {
  "prefix": "Kugel"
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
	result, err := c.Run(ctx, "landefeld-de/suggest", sandbase.Params{
		"prefix": "Kugel",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/landefeld-de/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Typed prefix, e.g. `Kugel`.  |

## Details

This API returns search-box autocomplete suggestions based on an input prefix from the Landefeld industrial parts catalogue. It accepts a single text string and provides up to 10 matching German catalogue terms.

### Use cases

- Populate real-time autocomplete dropdowns in an industrial procurement search interface.
- Discover standardized German catalog vocabulary prior to querying [landefeld-de/search-groups](search-groups.md).
- Correct common user typos by guiding inputs toward recognized product classifications.
- Expand partial product keywords in automated catalog lookup pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/landefeld-de/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "Kugel"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Typed prefix, e.g. `Kugel`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "DE",
  "currency": "EUR",
  "language": "de",
  "observed_at_ms": 1798474493735,
  "prefix": "Kugel",
  "suggestions": [
    "Kugelhähne"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of suggestion strings returned in the response. |
| `country` | The ISO two-letter country code associated with the catalog market. |
| `currency` | The three-letter ISO currency code applied to the catalog session. |
| `language` | The two-letter ISO language code of the search terms, typically `de`. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was generated. |
| `prefix` | The original search string provided in the request. |
| `suggestions[]` | A suggested German catalogue term matching the input prefix. |

### Notes

- Responses return a maximum of 10 terms for any given prefix.
- All suggested terms are provided in German matching Landefeld's catalog taxonomy.
- Selected suggestions can be passed directly into [landefeld-de/search-articles](search-articles.md) or [landefeld-de/search-groups](search-groups.md) for detailed product retrieval.
- Data comes from Landefeld industrial parts catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/landefeld-de/suggest.json`](../../../catalog/models/landefeld-de/suggest.json) · Store page: https://www.sandbase.ai/model/landefeld-de/suggest
