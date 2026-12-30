# Apple Store Retail Stores API: pricing, parameters and code examples

`apple/retail-stores` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Fretail-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Listing Apple stores in a country or resolving a store number / slug seen in pickup availability to its address and page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fretail-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fretail-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/retail-stores", "locale": "zh_TW"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/retail-stores', {'locale': 'zh_TW'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/retail-stores", {
  "locale": "zh_TW"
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
	result, err := c.Run(ctx, "apple/retail-stores", sandbase.Params{
		"locale": "zh_TW",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/retail-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string | yes | Apple retail locale id, e.g. zh_TW, en_US, en_GB, ja_JP. Pattern: ^[a-z]{2}_[A-Z]{2}$.  |

## Details

This API retrieves a list of all official Apple retail stores for a specified regional locale. It accepts a standard locale identifier and returns store details including store IDs, slugs, street addresses, geographic coordinates, contact info, and current operating status.

### Use cases

- Resolving store numbers returned by [apple/store-pickup-availability](store-pickup-availability.md) to physical addresses and names.
- Displaying a directory or map of all Apple retail store locations in a specific country or territory.
- Linking users directly to localized Apple store web pages using store slugs.
- Checking the current open status and regular business hours message for stores in a target region.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/retail-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"locale": "zh_TW"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | Yes | Apple retail locale id, e.g. zh_TW, en_US, en_GB, ja_JP. Pattern: ^[a-z]{2}_[A-Z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "locale": "zh_TW",
  "observed_at_ms": 1798473956728,
  "stores": [
    {
      "address": {
        "city": "台北市",
        "line1": "信義區市府路 45 號",
        "line2": "台北 101 購物中心 1F",
        "state": "台北市",
        "zip": "110"
      },
      "email": "taipei101@apple.com",
      "hours_status": {
        "always_open": false,
        "closed": true,
        "text": "營業時間由 11:00"
      },
      "image_url": "https://rtlimages.apple.com/cmc/dieter/store/16_9/R713.png",
      "latitude": 25.033626,
      "longitude": 121.564215,
      "name": "台北 101",
      "slug": "taipei101",
      "store_number": "R713",
      "telephone": "0800-020-005"
    }
  ],
  "url": "https://www.apple.com/api-www/graphql?operationName=StoreSearchByLocale&variables=%7B%22localeId%22%3A%22zh_TW%22%7D&extensions=%7B%22persistedQuery%22%3A%7B..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of retail stores returned for the requested locale. |
| `locale` | The requested Apple retail locale code, formatted as a two-letter language code and two-letter country code separated by an underscore. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the store data was retrieved. |
| `stores[].store_number` | The unique identifier assigned by Apple to the retail store, such as R713. |
| `stores[].slug` | The URL slug identifying the store on the regional Apple retail website. |
| `stores[].name` | The localized display name of the retail store. |
| `stores[].latitude` | The latitude coordinate of the physical retail store location in decimal degrees. |
| `stores[].longitude` | The longitude coordinate of the physical retail store location in decimal degrees. |
| `stores[].address` | An object containing postal address fields including city, street lines, state or province, and zip code. |
| `stores[].hours_status.closed` | A boolean indicating whether the store is currently closed at the time of the request. |

### Notes

- The `locale` parameter must match the `^[a-z]{2}_[A-Z]{2}$` format (for example, `zh_TW`, `en_US`, or `ja_JP`).
- Results return the entire list of stores for the specified locale in a single response without pagination.
- Use the store numbers from this endpoint to query local product stock using [apple/store-pickup-availability](store-pickup-availability.md).
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/retail-stores.json`](../../../catalog/models/apple/retail-stores.json) · Store page: https://www.sandbase.ai/model/apple/retail-stores
