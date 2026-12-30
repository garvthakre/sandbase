# LEGO.com Store Directory API: pricing, parameters and code examples

`lego/store-directory` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fstore-directory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate stores or find a store's url_key by country; then call store for detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore-directory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore-directory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/store-directory"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/store-directory', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/store-directory", {});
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
	result, err := c.Run(ctx, "lego/store-directory", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/store-directory` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `country` | string |  | ISO 3166-1 alpha-2 country to keep, e.g. US. Omit for every country. Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns the complete global directory of official and certified LEGO stores, including store names, contact numbers, status flags, and URL keys. It accepts an optional two-letter ISO country code to filter the results and an optional locale code to format store links.

### Use cases

- Discovering store url_key values to fetch detailed hours and services from the store details API.
- Mapping the total number and geographic spread of LEGO stores across countries and global regions.
- Identifying newly opened locations and stores marked as coming soon.
- Generating localized store directories filtered to a specific country.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/store-directory" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | ISO 3166-1 alpha-2 country to keep, e.g. US. Omit for every country. Pattern: ^[A-Za-z]{2}$. |
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 766,
  "countries": [
    {
      "count": 7,
      "country": "AE",
      "region": "ME"
    }
  ],
  "country": null,
  "locale": "en-US",
  "observed_at_ms": 1798474346312,
  "stores": [
    {
      "additional_info": "This LEGO® Store is owned and operated by a licensed independent third-party. Offers, promotions, pricing, and inventory may vary, and the LEGO Insiders loya...",
      "certified": true,
      "country": "AE",
      "is_coming_soon": false,
      "is_new_store": false,
      "name": "LEGO® Store Mirdiff City Centre",
      "opening_date": null,
      "phone": "+971042316321    ",
      "region": "ME",
      "state": null,
      "store_id": "100",
      "url": "https://www.lego.com/en-us/stores/store/mirdiff-city-centre",
      "url_key": "mirdiff-city-centre"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of stores included in the response. |
| `countries[].country` | Two-letter ISO 3166-1 alpha-2 country code. |
| `countries[].count` | Number of LEGO stores operating within that country. |
| `stores[].store_id` | Alphanumeric identifier for the store location. |
| `stores[].url_key` | URL slug identifying the store, used for detailed lookups. |
| `stores[].certified` | Boolean indicating whether the store is operated by a licensed third party. |
| `stores[].is_coming_soon` | Boolean flag indicating if the location is planned but not yet open. |
| `stores[].phone` | Primary contact telephone number for the store. |

### Notes

- The full store directory is returned in a single response; there are no pagination parameters.
- To retrieve full operating hours, addresses, and feature lists for an individual location, pass `url_key` to [lego/store](store.md).
- To search for stores near a specific coordinate or postal code, use [lego/find-stores](find-stores.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/store-directory.json`](../../../catalog/models/lego/store-directory.json) · Store page: https://www.sandbase.ai/model/lego/store-directory
