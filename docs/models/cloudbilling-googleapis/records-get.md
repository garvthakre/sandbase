# Google Cloud SKU list prices Records Get API: pricing, parameters and code examples

`cloudbilling-googleapis/records-get` · data API · Google Cloud SKU list prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-cloud-sku-list-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudbilling-googleapis%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a SKU id from search, records_list, a SKU group page or a Cloud Billing export and want its current list price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudbilling-googleapis/records-get", "sku_id": "CF4E-A0C7-E3BF"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudbilling-googleapis/records-get', {'sku_id': 'CF4E-A0C7-E3BF'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudbilling-googleapis/records-get", {
  "sku_id": "CF4E-A0C7-E3BF"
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
	result, err := c.Run(ctx, "cloudbilling-googleapis/records-get", sandbase.Params{
		"sku_id": "CF4E-A0C7-E3BF",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudbilling-googleapis/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku_id` | string | yes | Google Cloud SKU id, e.g. `CF4E-A0C7-E3BF` (E2 Instance Core running in Americas). Pattern: ^[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}$.  |
| `currency` | string |  | Pattern: ^[A-Za-z]{3}$.  |

## Details

This API returns the current list price, service metadata, and regional availability for a single Google Cloud SKU. It requires a 12-character hexadecimal SKU identifier and accepts an optional three-letter currency code. The response contains both raw price strings and parsed pricing structures for each applicable tier.

### Use cases

- Looking up current unit prices for SKU identifiers extracted from Google Cloud Billing exports.
- Checking which cloud regions support a specific resource or instance tier.
- Retrieving pricing for a specific SKU in an alternate currency code.
- Fetching price details for SKU IDs discovered using the search endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudbilling-googleapis/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku_id": "CF4E-A0C7-E3BF"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Pattern: ^[A-Za-z]{3}$. |
| `sku_id` | string | Yes | Google Cloud SKU id, e.g. `CF4E-A0C7-E3BF` (E2 Instance Core running in Americas). Pattern: ^[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475643586,
  "record": {
    "currency": "USD",
    "description": "E2 Instance Core running in Americas",
    "prices": [
      {
        "parsed": {
          "aggregation": null,
          "amount": 0.02181159,
          "currency": "USD",
          "free": false,
          "tier_end": null,
          "tier_start": null,
          "unit": "hour",
          "unit_quantity": 1
        },
        "raw": "0.02181159 USD per 1 hour"
      }
    ],
    "publication_id": "2026-12-28",
    "retrieved_at": "2026-12-28T16:34:03Z",
    "service_id": "6F81-5844-456A",
    "service_name": "Compute Engine",
    "service_regions": [
      "us-central1"
    ],
    "sku_id": "CF4E-A0C7-E3BF",
    "source_record_id": "gcp:CF4E-A0C7-E3BF",
    "source_url": "https://cloud.google.com/skus/?currency=USD&filter=CF4E-A0C7-E3BF"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the record was observed. |
| `record.sku_id` | The 12-character hexadecimal SKU identifier formatted in three hyphen-separated blocks. |
| `record.description` | Text description of the SKU and the specific resource tier it covers. |
| `record.service_name` | Name of the Google Cloud service that provides the SKU, such as Compute Engine. |
| `record.service_regions[]` | Google Cloud region identifiers where this SKU is deployed and available for purchase. |
| `record.currency` | Three-letter currency code applied to all price figures in the record. |
| `record.prices[].raw` | Full text representation of the pricing tier including amount, currency, and unit. |
| `record.prices[].parsed.amount` | Numeric billing rate charged per unit quantity. |
| `record.prices[].parsed.unit` | The billing consumption metric for the SKU, such as hour. |

### Notes

- The `sku_id` parameter requires an exact hexadecimal format matching `^[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}$`.
- The optional `currency` parameter requires a standard three-letter alphabetic code.
- If the SKU identifier does not exist, the API returns a `not_found` response.
- To discover SKU identifiers by service or keywords, use [cloudbilling-googleapis/search](search.md) or [cloudbilling-googleapis/records-list](records-list.md).
- Data comes from Google Cloud SKU list prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudbilling-googleapis/records-get.json`](../../../catalog/models/cloudbilling-googleapis/records-get.json) · Store page: https://www.sandbase.ai/model/cloudbilling-googleapis/records-get
