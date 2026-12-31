# carsales.com.au Vehicle Makes API: pricing, parameters and code examples

`carsales-com-au/list-makes` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Flist-makes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to turn a brand name into the `make` slug that list_models, model_overview and owner_reviews take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Flist-makes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Flist-makes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/list-makes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/list-makes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/list-makes", {});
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
	result, err := c.Run(ctx, "carsales-com-au/list-makes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/list-makes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring to filter makes and collections by name or slug; omit for the full list.  |

## Details

This API returns the full catalog of car manufacturers and curated vehicle collections (such as lifestyle and body types) listed in the carsales.com.au research section. It accepts an optional substring search parameter to filter records by name or URL slug.

### Use cases

- Resolving user-entered car brand names into canonical slugs for use in downstream model queries.
- Populating manufacturer selection dropdowns and autocomplete menus in car shopping interfaces.
- Accessing curated lifestyle category links such as offroad, family, or electric vehicles.
- Retrieving direct research showroom URLs for modern and historic vehicle makes in Australia.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/list-makes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Case-insensitive substring to filter makes and collections by name or slug; omit for the full list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collections": [
    {
      "kind": "lifestyle",
      "name": "Offroad 4x4",
      "slug": "offroad-4x4-lifestyle",
      "url": "https://www.carsales.com.au/research/offroad-4x4-lifestyle/"
    }
  ],
  "count": 263,
  "country": "AU",
  "makes": [
    {
      "name": "Abarth",
      "slug": "abarth",
      "url": "https://www.carsales.com.au/research/abarth/"
    }
  ],
  "observed_at_ms": 1798474358716,
  "query": null,
  "total_makes": 263,
  "url": "https://www.carsales.com.au/research/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `makes[].name` | Display name of the vehicle manufacturer. |
| `makes[].slug` | URL-safe unique identifier for the make, used as an input parameter in model-level endpoints. |
| `makes[].url` | Direct URL to the manufacturer's research landing page on carsales.com.au. |
| `collections[].name` | Display name of the curated collection, such as 'Offroad 4x4' or 'Electric'. |
| `collections[].kind` | Category type of the collection, such as 'lifestyle'. |
| `collections[].slug` | URL-safe identifier for the collection. |
| `count` | Number of makes returned in the response array. |
| `total_makes` | Total count of matching vehicle makes available. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the data snapshot was recorded. |

### Notes

- Provide a string in `query` to perform a case-insensitive substring search across make names and slugs; leave empty to fetch all makes.
- Slugs from `makes[].slug` should be used as the `make` input for [carsales-com-au/list-models](list-models.md) and [carsales-com-au/model-overview](model-overview.md).
- Results are not paginated; all matching makes and collections return in a single response.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/list-makes.json`](../../../catalog/models/carsales-com-au/list-makes.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/list-makes
