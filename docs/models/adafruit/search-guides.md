# Adafruit Open Hardware Catalog Learning Guides API: pricing, parameters and code examples

`adafruit/search-guides` · data API · Adafruit Open Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adafruit-open-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adafruit%2Fsearch-guides#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding wiring guides, CircuitPython/Arduino tutorials, and pinout documentation on learn.adafruit.com.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fsearch-guides#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adafruit%2Fsearch-guides#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adafruit/search-guides"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adafruit/search-guides', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adafruit/search-guides", {});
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
	result, err := c.Run(ctx, "adafruit/search-guides", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adafruit/search-guides` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of guides to return (default 10).  |
| `query` | string |  | Keyword to match against guide title, tagline, or description (e.g. esp32, circuitpython, bme280).  |
| `author` | string |  | Optional author name or username filter (e.g. lady ada).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `product_id` | number |  | Optional Adafruit product ID to find guides featuring that product.  |

## Details

This API searches tutorials, pinouts, and documentation from the Adafruit Learning System. It accepts optional filter parameters including search keywords, author names, associated product IDs, and pagination settings. The endpoint returns a list of guide summaries matching the query along with pagination metadata.

### Use cases

- Find wiring diagrams and pinouts for a specific sensor or microcontroller.
- Retrieve official CircuitPython or Arduino tutorials associated with an Adafruit product ID.
- Locate open hardware build guides written by a specific author or contributor.
- Search educational electronics guides by keyword to link relevant documentation in inventory tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adafruit/search-guides" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Optional author name or username filter (e.g. lady ada). |
| `limit` | number | No | Maximum number of guides to return (default 10). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `product_id` | number | No | Optional Adafruit product ID to find guides featuring that product. |
| `query` | string | No | Keyword to match against guide title, tagline, or description (e.g. esp32, circuitpython, bme280). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "author_name": "lady ada",
      "description": "This guide is for our new TTL serial camera module with NTSC video output. These modules are a nice addition to a microcontroller project when you want to ta...",
      "id": 14,
      "image_url": "https://cdn-learn.adafruit.com/guides/images/000/000/014/medium640/397.jpg",
      "primary_product_ids": [],
      "related_product_ids": [],
      "tagline": "Snap, Snap!",
      "title": "TTL Serial Camera",
      "url": "https://learn.adafruit.com/ttl-serial-camera"
    }
  ],
  "source_url": "https://learn.adafruit.com/api/guides.json",
  "total_matches": 3433
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of guide records returned in the current response. |
| `total_matches` | The total number of guides matching the search criteria across all pages. |
| `source_url` | The upstream Adafruit Learning System endpoint used to retrieve the guide data. |
| `items[].id` | The unique numerical identifier for the learning guide. |
| `items[].title` | The display title of the guide. |
| `items[].author_name` | The name or username of the guide's author. |
| `items[].description` | A short summary or excerpt describing the guide's contents. |
| `items[].url` | The full web URL pointing to the guide on learn.adafruit.com. |
| `items[].image_url` | The direct URL to the guide's featured preview image. |
| `items[].related_product_ids[]` | A list of Adafruit product ID integers referenced or used in the guide. |

### Notes

- Pagination uses zero-based indexing via the `offset` parameter, with results limited by the `limit` parameter (defaults to 10).
- All request parameters are optional; sending an empty object returns the most recent guides across the catalog.
- Product IDs found in `related_product_ids` or `primary_product_ids` can be looked up using [adafruit/get-product](get-product.md).
- Data comes from Adafruit Open Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adafruit/search-guides.json`](../../../catalog/models/adafruit/search-guides.json) · Store page: https://www.sandbase.ai/model/adafruit/search-guides
