# Apple Support Repair Pricing API: pricing, parameters and code examples

`support-apple/repair-pricing` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Frepair-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Repair or battery/screen replacement cost for an Apple device.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Frepair-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Frepair-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/repair-pricing", "product": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/repair-pricing', {'product': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/repair-pricing", {
  "product": "iphone"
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
	result, err := c.Run(ctx, "support-apple/repair-pricing", sandbase.Params{
		"product": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/repair-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Pricing locale; en-us (USD) and en-gb (GBP) verified. Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |
| `product` | string | yes | Repair landing slug: iphone, ipad, watch, airpods, apple-tv, homepod, displays, beats, ipod. Pattern: ^[a-z][a-z0-9-]{1,30}$.  |
| `model_param` | string |  | Case-insensitive substring filter on model names, e.g. 'iPhone 18 Pro'.  |
| `pricing_type` | string |  | OOW = out-of-warranty price, AC+ = AppleCare+ service fee.  |

## Details

This API retrieves official repair price estimates across Apple device models within a specified product family. It accepts a product line slug along with optional filters for locale, warranty type, and specific model names.

### Use cases

- Show out-of-warranty battery or screen replacement prices on a device trade-in or repair platform.
- Compare out-of-warranty service costs against AppleCare+ incident fees for specific iPhone or iPad models.
- Display localized repair fee estimates based on user country or currency preferences.
- Check repair eligibility and service pricing for legacy or discontinued device models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/repair-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Pricing locale; en-us (USD) and en-gb (GBP) verified. Pattern: ^[a-z]{2,3}-[a-z]{2}$. |
| `model_param` | string | No | Case-insensitive substring filter on model names, e.g. 'iPhone 18 Pro'. |
| `pricing_type` | string | No | OOW = out-of-warranty price, AC+ = AppleCare+ service fee. |
| `product` | string | Yes | Repair landing slug: iphone, ipad, watch, airpods, apple-tv, homepod, displays, beats, ipod. Pattern: ^[a-z][a-z0-9-]{1,30}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "help_link": "https://support.apple.com/108044",
  "locale": "en-us",
  "model_filter": null,
  "models": [
    {
      "family": "iPhone Duo",
      "is_default": true,
      "name": "iPhone Duo",
      "name_en": "iPhone Duo",
      "product_id": "301318",
      "services": [
        {
          "label": "Cover layer damage",
          "price": "$49"
        }
      ],
      "tag_id": "TAG_1789624549749"
    }
  ],
  "observed_at_ms": 1798474316231,
  "parent_tag_id": "TAG_1754518739895",
  "pricing_type": "OOW",
  "product": "iphone",
  "source_url": "https://support.apple.com/ols/api/pricing/products/services/pricing-estimate?locale=en-us&pricing_type=OOW&parent_tag_id=TAG_1754518739895",
  "total_models": 41
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product` | The device family slug queried, such as iphone, ipad, or watch. |
| `locale` | The requested language and country code combination, formatted as lowercase language-country. |
| `pricing_type` | The warranty pricing tier returned, such as OOW for out-of-warranty or AC+ for AppleCare+. |
| `total_models` | The total number of device models available under the queried product family. |
| `models[].name` | The commercial name of the device model. |
| `models[].product_id` | Apple's internal numeric identifier for the device model represented as a string. |
| `models[].services[].label` | The repair service description, such as Battery service or Back glass damage. |
| `models[].services[].price` | The formatted repair cost including the local currency symbol. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the pricing data was retrieved. |

### Notes

- The product parameter accepts specific slugs like iphone, ipad, watch, airpods, apple-tv, homepod, displays, beats, and ipod; mac is not supported.
- The model_param input performs a case-insensitive substring match against model names, reducing the returned models array.
- Prices are pre-formatted strings that reflect the requested locale's currency formatting rather than raw numeric amounts.
- To retrieve hardware specifications alongside repair data, use [support-apple/tech-specs](tech-specs.md).
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/repair-pricing.json`](../../../catalog/models/support-apple/repair-pricing.json) · Store page: https://www.sandbase.ai/model/support-apple/repair-pricing
