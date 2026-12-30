# Fragrantica Brands API: pricing, parameters and code examples

`fragrantica/brands` · data API · Fragrantica · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fragrantica.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fragrantica%2Fbrands#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding how Fragrantica writes a brand before calling brand_perfumes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Fbrands#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Fbrands#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fragrantica/brands", "letter": "A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fragrantica/brands', {'letter': 'A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fragrantica/brands", {
  "letter": "A"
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
	result, err := c.Run(ctx, "fragrantica/brands", sandbase.Params{
		"letter": "A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fragrantica/brands` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Keep brands whose name contains this text, ignoring case.  |
| `letter` | string | yes | First letter of the brand, A to Z, e.g. T for Tom Ford.  |

## Details

This API returns perfume brands listed under a specific alphabetical letter on Fragrantica, along with their official slugs and total perfume counts. It requires a single alphabetical character in the letter parameter and optionally accepts a substring to filter brand names.

### Use cases

- Retrieve the exact brand slug needed to query specific perfume catalogs.
- Filter designer houses under a specific letter using case-insensitive name matching.
- Audit the number of cataloged perfumes associated with different fragrance brands.
- Build an alphabetical index or directory of fragrance houses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fragrantica/brands" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"letter": "A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `letter` | string | Yes | First letter of the brand, A to Z, e.g. T for Tom Ford. |
| `name` | string | No | Keep brands whose name contains this text, ignoring case. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 915,
  "letter": "A",
  "observed_at_ms": 1798474102539,
  "results": [
    {
      "name": "A Bathing Ape",
      "perfume_count": 1,
      "slug": "A-Bathing-Ape",
      "url": "https://www.fragrantica.com/designers/A-Bathing-Ape.html"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of brand results matching the query. |
| `letter` | The single-character alphabetical filter applied to the request. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data was retrieved. |
| `results[]` | List of brand records matching the provided letter and name filters. |
| `results[].name` | Full display name of the perfume brand or designer. |
| `results[].perfume_count` | Total number of perfumes associated with the brand on Fragrantica. |
| `results[].slug` | Identifier used by Fragrantica for the brand in URL paths and related endpoints. |
| `results[].url` | Direct URL to the brand's designer overview page on Fragrantica. |

### Notes

- The letter parameter requires a single uppercase or lowercase character from A to Z.
- The name parameter performs a case-insensitive substring match across brand names under the selected letter.
- Pass the value from results[].slug into [fragrantica/brand-perfumes](brand-perfumes.md) to fetch all fragrances for a specific brand.
- Data comes from Fragrantica and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fragrantica/brands.json`](../../../catalog/models/fragrantica/brands.json) · Store page: https://www.sandbase.ai/model/fragrantica/brands
