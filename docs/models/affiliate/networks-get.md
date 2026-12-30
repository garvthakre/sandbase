# Affiliate.com Networks Get API: pricing, parameters and code examples

`affiliate/networks-get` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fnetworks-get#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Read one affiliate network's merchant count, active merchants, product count and countries by its ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fnetworks-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fnetworks-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/networks-get", "id": "rnet_01kkgbyn4dnmmk5nestj5e8f0j"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/networks-get', {'id': 'rnet_01kkgbyn4dnmmk5nestj5e8f0j'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/networks-get", {
  "id": "rnet_01kkgbyn4dnmmk5nestj5e8f0j"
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
	result, err := c.Run(ctx, "affiliate/networks-get", sandbase.Params{
		"id": "rnet_01kkgbyn4dnmmk5nestj5e8f0j",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/networks-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Numeric network ID from networks/list, or its `rnet_` object_id.  |
| `fields` | string |  | Comma-separated field names to keep in each record, for example `id,name,logo_url`. Omit for every field.  |

## Details

This API retrieves detailed metadata for a single affiliate network using its unique identifier. It returns information such as active merchant counts, total product counts, supported countries, and network URLs. Provide either a numeric network ID or an `rnet_` object ID to look up the record.

### Use cases

- Check how many active merchants and indexed products are available on a specific affiliate network.
- Verify the geographic regions and ISO country codes supported by a network before integrating its offers.
- Retrieve the canonical branding assets, such as logo and icon URLs, for an affiliate network.
- Fetch network links and descriptions to display in an internal partner directory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/networks-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "rnet_01kkgbyn4dnmmk5nestj5e8f0j"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Numeric network ID from networks/list, or its `rnet_` object_id. |
| `fields` | string | No | Comma-separated field names to keep in each record, for example `id,name,logo_url`. Omit for every field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "canonical_id": "net_01kkgbymywvbf5qjdcdwchxdh5",
    "countries": [
      "RO"
    ],
    "created_at": "2026-03-12T06:32:41+00:00",
    "description": "2Performant network",
    "icon_url": "https://img.affiliate.com/logos/groups/10039/64x64.png",
    "id": 18,
    "links": {
      "canonical": "https://api.affiliate.com/v1/networks/net_01kkgbymywvbf5qjdcdwchxdh5?extended=1",
      "self": "https://api.affiliate.com/v1/networks/rnet_01kkgbyn4dnmmk5nestj5e8f0j?extended=1",
      "view": "https://api.affiliate.com/v1/networks/rnet_01kkgbyn4dnmmk5nestj5e8f0j?extended=1"
    },
    "logo_url": "https://img.affiliate.com/logos/groups/10039/64x64.png",
    "merchant_count": 258,
    "merchant_count_active": 101,
    "merchant_network_types": [
      "standard"
    ],
    "name": "2Performant",
    "object_id": "rnet_01kkgbyn4dnmmk5nestj5e8f0j",
    "product_count": 2114357,
    "promotion_count": 0,
    "record_types": [
      "products"
    ],
    "region": "RO",
    "slug": "rnet_tj5e8f0j",
    "updated_at": "2026-12-28T16:00:07+00:00",
    "url": "https://2performant.com"
  },
  "meta": {}
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.id` | The internal numeric identifier of the affiliate network. |
| `data.object_id` | The unique prefixed alphanumeric string identifier for the network, beginning with rnet_. |
| `data.canonical_id` | The primary network identifier, beginning with net_, used for canonical references. |
| `data.name` | The human-readable name of the affiliate network. |
| `data.countries[]` | Two-letter ISO country codes representing where the network operates. |
| `data.merchant_count` | The total number of merchants associated with this network. |
| `data.merchant_count_active` | The number of currently active merchants on this network. |
| `data.product_count` | The total number of tracked products available through the network. |
| `data.logo_url` | The HTTPS URL pointing to the network logo image asset. |
| `data.updated_at` | The timestamp when the network record was last modified, formatted as an ISO 8601 string. |

### Notes

- You can find valid identifiers using [affiliate/networks-list](networks-list.md).
- Use the optional `fields` parameter with a comma-separated list of field names to limit which properties are returned in the `data` object.
- Supplying an unknown or non-existent ID returns an HTTP 404 status code.
- To view individual merchants belonging to a network, query [affiliate/merchants-search](merchants-search.md).
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/networks-get.json`](../../../catalog/models/affiliate/networks-get.json) · Store page: https://www.sandbase.ai/model/affiliate/networks-get
