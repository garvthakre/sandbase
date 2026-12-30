# カーセンサー List Models API: pricing, parameters and code examples

`carsensor/list-models` · data API · カーセンサー · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/other.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsensor%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To turn a maker or model name into the codes search_listings and get_listing's newest_of_model take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsensor%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsensor%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsensor/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsensor/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsensor/list-models", {});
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
	result, err := c.Run(ctx, "carsensor/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsensor/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `maker` | string |  | Two-letter maker code (TO); omit to list the makers. Pattern: ^[A-Za-z0-9]{2}$.  |

## Details

This endpoint returns carsensor.net vehicle maker and model codes alongside live listing totals. Supplying no query parameters returns all vehicle manufacturers with their two-letter codes, while providing a specific maker code returns all models under that manufacturer. Use this endpoint to map maker and model names to the exact identifiers required by related listing search endpoints.

### Use cases

- Look up two-letter maker codes for vehicle brands like Toyota (TO) or Nissan (NI).
- Populate maker and model dropdown menus with current inventory counts.
- Resolve model codes needed to filter results in carsensor/search-listings.
- Monitor high-level listing volume changes across Japanese vehicle manufacturers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsensor/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `maker` | string | No | Two-letter maker code (TO); omit to list the makers. Pattern: ^[A-Za-z0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "maker": null,
  "makers": [
    {
      "code": "LE",
      "listing_count": 10418,
      "name": "レクサス"
    }
  ],
  "models": [],
  "observed_at_ms": 1798476124299,
  "source_url": "https://www.carsensor.net/usedcar/shashu/index.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `maker` | The queried two-letter maker code, or null if the request retrieved all makers. |
| `makers[]` | List of vehicle manufacturers returned when no specific maker is queried. |
| `makers[].code` | Two-letter alphanumeric identifier for the manufacturer (for example, TO or NI). |
| `makers[].listing_count` | Total count of active used car listings for the manufacturer. |
| `makers[].name` | Japanese display name of the vehicle manufacturer. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the index was captured. |
| `source_url` | The carsensor.net catalog URL corresponding to the requested directory page. |

### Notes

- To list models, pass a two-letter maker code matching the regex pattern ^[A-Za-z0-9]{2}$ in the maker parameter.
- When maker is omitted, the models array returns empty and makers is populated; passing maker returns the models array for that brand.
- Use the returned codes to filter queries in [carsensor/search-listings](search-listings.md) or locate new vehicle arrivals in [carsensor/get-listing](get-listing.md).
- Data comes from カーセンサー and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsensor/list-models.json`](../../../catalog/models/carsensor/list-models.json) · Store page: https://www.sandbase.ai/model/carsensor/list-models
