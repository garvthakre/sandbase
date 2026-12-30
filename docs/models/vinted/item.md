# Vinted listings Item API: pricing, parameters and code examples

`vinted/item` · data API · Vinted listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vinted-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vinted%2Fitem#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a Vinted /items/ URL or an id from search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vinted%2Fitem#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vinted%2Fitem#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vinted/item", "domain": "vinted.at", "item_id": "11340260091"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vinted/item', {'domain': 'vinted.at', 'item_id': '11340260091'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vinted/item", {
  "domain": "vinted.at",
  "item_id": "11340260091"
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
	result, err := c.Run(ctx, "vinted/item", sandbase.Params{
		"domain": "vinted.at",
		"item_id": "11340260091",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vinted/item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A Vinted listing URL, e.g. "https://www.vinted.fr/items/6689775155-sac-louis-vuitton".  |
| `domain` | string |  | The Vinted country site, without www, e.g. "vinted.fr" or "vinted.co.uk". Results, prices and currency are that site's.  |
| `item_id` | string |  | The number in the listing URL, e.g. "6689775155"; requires domain. Pattern: ^[0-9]{1,15}$.  |

## Details

The Vinted listings Item API returns full details for a single public Vinted listing, including title, description, asking price, category hierarchy, attributes, photos, and current listing status. It requires either a full listing URL or a combination of a regional domain and numeric item ID. The API does not return seller profile information.

### Use cases

- Check whether a tracked listing is still available, reserved, or closed.
- Extract high-resolution image URLs and descriptions for an individual item.
- Monitor asking price updates and favorite counts over time on specific products.
- Parse structured product attributes like brand, platform, and condition label from an item URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vinted/item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain": "vinted.at", "item_id": "11340260091"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domain` | string | No | The Vinted country site, without www, e.g. "vinted.fr" or "vinted.co.uk". Results, prices and currency are that site's. |
| `item_id` | string | No | The number in the listing URL, e.g. "6689775155"; requires domain. Pattern: ^[0-9]{1,15}$. |
| `url` | string | No | A Vinted listing URL, e.g. "https://www.vinted.fr/items/6689775155-sac-louis-vuitton". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "code": "brand",
      "title": "Marke",
      "value": "Nintendo"
    }
  ],
  "availability": "InStock",
  "brand": {
    "id": "77600",
    "name": "Nintendo"
  },
  "can_buy": true,
  "category_id": "3025",
  "category_path": [
    "Elektronik"
  ],
  "condition": "Gut",
  "description": "Console fonctionnel \nIl manque la pièce derrière la console mais sinon tous marche",
  "domain": "vinted.at",
  "favourite_count": 13,
  "id": "11340260091",
  "is_closed": false,
  "is_hidden": false,
  "is_reserved": false,
  "observed_at_ms": 1798442074617,
  "photos": [
    "https://images1.vinted.net/t/05_00d6d_9i6oEzanT6VxVnvvqcB5QTt3/f800/bc5b2f1d.webp?s=f080aad7a2932f29a90771b5e7fd49fbc8f85034"
  ],
  "price": {
    "amount": 75.88,
    "currency": "EUR"
  },
  "schema_condition": "UsedCondition",
  "size": null,
  "status_label": null,
  "title": "Nintendo switch",
  "url": "https://www.vinted.at/items/11340260091-nintendo-switch"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numerical identifier of the listing as a string. |
| `title` | The listing title set by the seller. |
| `description` | The full text description of the listing provided by the seller. |
| `price.amount` | The listed asking price as a decimal number, which does not represent a final transaction price. |
| `price.currency` | The three-letter currency code (ISO 4217) associated with the regional domain. |
| `category_path[]` | The breadcrumb hierarchy of category names from broadest to most specific. |
| `attributes[].code` | The internal machine-readable key for a specific listing attribute, such as brand or condition. |
| `photos[]` | Full URLs pointing to hosted image files for the listing. |
| `can_buy` | Boolean flag indicating whether the item is currently purchasable on the platform. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the listing data was fetched. |

### Notes

- Provide either a full listing `url` or pair `domain` (without `www`) with an `item_id` of 1 to 15 digits.
- Item IDs discovered via [vinted/search](search.md) can be resolved directly using this endpoint.
- Status flags (`is_closed`, `is_reserved`, `is_hidden`) and `price.amount` strictly reflect current public listing values, not historical or settled sale prices.
- Data comes from Vinted listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vinted/item.json`](../../../catalog/models/vinted/item.json) · Store page: https://www.sandbase.ai/model/vinted/item
