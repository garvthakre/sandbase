# SparkFun Electronics Catalog & Tutorial Search API: pricing, parameters and code examples

`sparkfun/list-tutorials` · data API · SparkFun Electronics Catalog & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sparkfun-electronics-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sparkfun%2Flist-tutorials#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding SparkFun Learn hookup guides, wiring tutorials, and engineering articles for a hardware topic or ecosystem.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Flist-tutorials#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Flist-tutorials#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sparkfun/list-tutorials", "tag": "esp32"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sparkfun/list-tutorials', {'tag': 'esp32'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sparkfun/list-tutorials", {
  "tag": "esp32"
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
	result, err := c.Run(ctx, "sparkfun/list-tutorials", sandbase.Params{
		"tag": "esp32",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sparkfun/list-tutorials` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string | yes | SparkFun Learn topic tag slug (e.g. esp32, arduino, qwiic, sensors).  |
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum tutorials to return from the page (default 24, max 50).  |
| `continuation` | string |  | Opaque continuation token from a prior page.  |

## Details

This API retrieves engineering tutorials, hookup guides, and technical articles published on SparkFun Learn. It accepts a topic tag slug such as esp32 or arduino, along with optional pagination parameters. Responses include tutorial metadata, summary descriptions, publication dates, and direct URLs.

### Use cases

- Display relevant wiring and hookup guides next to development boards in an electronics catalog.
- Curate educational reading lists and project ideas for specific microcontrollers like ESP32 or RP2040.
- Automate technical documentation lookups for sensors and Qwiic ecosystem peripherals.
- Build a searchable index of beginner hardware and firmware tutorials inside a learning portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sparkfun/list-tutorials" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tag": "esp32"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation token from a prior page. |
| `limit` | number | No | Maximum tutorials to return from the page (default 24, max 50). |
| `page` | number | No | 1-based page number (default 1). |
| `tag` | string | Yes | SparkFun Learn topic tag slug (e.g. esp32, arduino, qwiic, sensors). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "items": [
    {
      "description": "In this tutorial, our goal is to help guide you through using MicroPython on a microcontroller unit or Linus SBC, setting up and running mpremote, and gettin...",
      "id": "tutorial-3804",
      "published_date": "July 23, 2025",
      "slug": "setup-and-using-micropython-for-beginners",
      "thumbnail_url": "https://cdn.sparkfun.com/c/264-148/assets/learn_tutorials/3/8/0/4/MicroPython-for-beginners-Updated2.jpg",
      "title": "Setup and Using MicroPython for Beginners",
      "url": "https://learn.sparkfun.com/tutorials/setup-and-using-micropython-for-beginners"
    }
  ],
  "page": 1,
  "source_url": "https://learn.sparkfun.com/tutorials/tags/esp32",
  "tag": "esp32",
  "tag_title": "ESP32",
  "total_pages": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of tutorial items returned in the current page. |
| `items[].id` | Unique identifier for the tutorial, consisting of a 'tutorial-' prefix followed by an integer. |
| `items[].title` | The full title of the tutorial or hookup guide. |
| `items[].description` | A short summary or excerpt describing the tutorial's contents. |
| `items[].published_date` | The human-readable publication date formatted as Month Day, Year. |
| `items[].url` | The canonical URL to access the full tutorial on SparkFun Learn. |
| `items[].thumbnail_url` | The web URL pointing to the tutorial's preview image. |
| `page` | The 1-based index of the current results page. |
| `total_pages` | The total number of pages available for the specified tag. |
| `tag_title` | The formatted display name corresponding to the queried topic tag. |

### Notes

- Results can be paginated using 1-based page numbers or an opaque continuation token, with a default limit of 24 items and a maximum of 50.
- The tag parameter expects a lowercase slug matching an existing topic, such as esp32, arduino, qwiic, or sensors.
- To retrieve individual components and hardware featured in these guides, search parts using [sparkfun/search-products](search-products.md) or view SKU details via [sparkfun/get-product](get-product.md).
- Data comes from SparkFun Electronics Catalog & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sparkfun/list-tutorials.json`](../../../catalog/models/sparkfun/list-tutorials.json) · Store page: https://www.sandbase.ai/model/sparkfun/list-tutorials
