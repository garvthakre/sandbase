# Apple Store Mac Configurations API: pricing, parameters and code examples

`apple/mac-configurations` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Fmac-configurations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First call for any Mac pricing question: discover the collection id, chip keys or core-count keys and dimension values for a storefront, then price a configuration with mac_configuration_price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fmac-configurations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fmac-configurations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/mac-configurations", "family": "mac-mini", "storefront": "tw"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/mac-configurations', {'family': 'mac-mini', 'storefront': 'tw'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/mac-configurations", {
  "family": "mac-mini",
  "storefront": "tw"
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
	result, err := c.Run(ctx, "apple/mac-configurations", sandbase.Params{
		"family": "mac-mini",
		"storefront": "tw",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/mac-configurations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted apple.com/{sf}/shop/buy-mac/{family} URL instead of storefront + family.  |
| `family` | string |  | Buy-page family slug, e.g. mac-mini, macbook-air, macbook-pro, macbook-pro-proled-xdr, imac, macbook-neo, mac-studio. Pattern: ^[a-z][a-z0-9-]{1,40}$.  |
| `storefront` | string |  | Apple storefront path segment: 'tw' for Taiwan (apple.com/tw/shop), 'us' for the United States (apple.com/shop, no prefix), 'uk', 'jp', 'de', ... Verified: tw, us. Pattern: ^[a-z]{2}$.  |

## Details

This API returns the base specifications, available configuration options, retail part numbers, and starting prices for a Mac hardware family on an Apple storefront. It accepts either a Mac family slug and two-letter storefront code, or a direct buy-page URL.

### Use cases

- Discover valid dimension keys and CTO collection IDs needed to query customized pricing in [apple/mac-configuration-price](mac-configuration-price.md).
- Extract standard off-the-shelf retail part numbers (SKUs) for preconfigured Mac models.
- Inspect regional starting prices and available currency codes for Mac hardware across international storefronts.
- Map available CPU, GPU, memory, storage, and networking options for a specific Mac product family.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/mac-configurations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"family": "mac-mini", "storefront": "tw"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `family` | string | No | Buy-page family slug, e.g. mac-mini, macbook-air, macbook-pro, macbook-pro-proled-xdr, imac, macbook-neo, mac-studio. Pattern: ^[a-z][a-z0-9-]{1,40}$. |
| `storefront` | string | No | Apple storefront path segment: 'tw' for Taiwan (apple.com/tw/shop), 'us' for the United States (apple.com/shop, no prefix), 'uk', 'jp', 'de', ... Verified: tw, us. Pattern: ^[a-z]{2}$. |
| `url` | string | No | A pasted apple.com/{sf}/shop/buy-mac/{family} URL instead of storefront + family. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "MAC_MINI_2026_COLLECTION",
  "currency": "TWD",
  "dimensions": [
    {
      "name": "processor-dimensionChip",
      "values": [
        {
          "label": "M6 晶片 疾速飛快，效能表現躍升新境界，助你輕鬆搞定日常的個人、專業和創意任務。",
          "value": "m6"
        }
      ]
    }
  ],
  "family": "mac-mini",
  "observed_at_ms": 1798477210461,
  "products": [
    {
      "chip": "m6",
      "chip_label": "M6 晶片 疾速飛快，效能表現躍升新境界，助你輕鬆搞定日常的個人、專業和創意任務。",
      "coming_soon": false,
      "container_part_number": "RO_MACMINI_M6_GOO_BET_BES_2026",
      "cpu_cores": "12",
      "gpu_cores": "12",
      "option_parts": {
        "countrykit": "TA065-CLXF",
        "ethernet_adapter": "065-CLWG",
        "memory": "065-CLVY",
        "processor": "065-CLVT",
        "software_final": "065-CLXM",
        "software_logic": "065-CLXP",
        "storage": "065-CLW4",
        "thunderbolt": "065-CLWJ"
      },
      "price_key": "m6-12-12",
      "standard_part_number": "MHQK4TA/A",
      "starting_price": {
        "amount": 29900,
        "display": "NT$29,900"
      },
      "type": "PRECONFIGURED_BTR"
    }
  ],
  "storefront": "tw",
  "title": "購買 Mac mini - Apple (台灣)",
  "url": "https://www.apple.com/tw/shop/buy-mac/mac-mini"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection` | Identifier for the product collection required when requesting custom configuration pricing. |
| `currency` | Three-letter ISO 4217 currency code for the storefront's prices. |
| `dimensions[].name` | Identifier for a configurable hardware or software option category, such as processor or ethernet adapter. |
| `dimensions[].values[].value` | Machine-readable option key representing a selectable value within a dimension. |
| `products[].price_key` | Key representing the chip and core-count combination used to calculate custom configuration pricing. |
| `products[].standard_part_number` | Standard retail SKU for preconfigured models, or null if the tier is strictly configurable. |
| `products[].starting_price.amount` | Base price for the standard configuration as an integer in the local currency unit. |
| `products[].option_parts` | Map of component categories to their default internal Apple part numbers. |
| `observed_at_ms` | Unix timestamp in milliseconds when the page data was captured. |

### Notes

- You must supply either a full buy-page `url` or both `family` and a two-letter `storefront` code.
- The returned `collection` and `products[].price_key` values serve as the primary inputs for [apple/mac-configuration-price](mac-configuration-price.md).
- Preconfigured retail tiers have a non-null `standard_part_number`, while custom base tiers return `null` and have a `type` of `CONFIGURABLE`.
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/mac-configurations.json`](../../../catalog/models/apple/mac-configurations.json) · Store page: https://www.sandbase.ai/model/apple/mac-configurations
