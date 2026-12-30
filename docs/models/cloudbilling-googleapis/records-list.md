# Google Cloud SKU list prices Records List API: pricing, parameters and code examples

`cloudbilling-googleapis/records-list` · data API · Google Cloud SKU list prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-cloud-sku-list-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudbilling-googleapis%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect every SKU of a service (`Compute Engine`, `Cloud Storage`, `BigQuery`) for a price panel.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudbilling-googleapis/records-list", "service_name": "Compute Engine"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudbilling-googleapis/records-list', {'service_name': 'Compute Engine'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudbilling-googleapis/records-list", {
  "service_name": "Compute Engine"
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
	result, err := c.Run(ctx, "cloudbilling-googleapis/records-list", sandbase.Params{
		"service_name": "Compute Engine",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudbilling-googleapis/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | `next_cursor` of the previous page for the same service and currency (tag.offset.publisher-token).  |
| `currency` | string |  | Pattern: ^[A-Za-z]{3}$.  |
| `page_size` | number |  | Records per answer. The publisher page (hint 200) holds a few thousand SKUs; the cursor carries an offset into it so answers stay bounded.  |
| `service_id` | string |  | Optional service id (e.g. `6F81-5844-456A` for Compute Engine); when given it is the filter instead of the name. Pattern: ^[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}$.  |
| `service_name` | string | yes | Service display name as the publisher shows it, e.g. `Compute Engine`; matched case-insensitively against each answer group's service name.  |

## Details

This API returns a paginated list of SKUs and tiered rates for a single Google Cloud service in a specified currency. Requests require either a service display name such as `Compute Engine` or a formatted service ID. Each record contains parsed and raw price metrics, regional availability, and SKU identifiers.

### Use cases

- Populate an internal cost database with all pricing tiers for a specific Google Cloud service.
- Build a regional rate card comparing virtual machine memory or storage costs across cloud regions.
- Ingest standardized SKU rates into cloud cost estimation and budgeting software.
- Audit active price points and usage metrics for services like Cloud Storage or BigQuery.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudbilling-googleapis/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"service_name": "Compute Engine"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Pattern: ^[A-Za-z]{3}$. |
| `cursor` | string | No | `next_cursor` of the previous page for the same service and currency (tag.offset.publisher-token). |
| `page_size` | number | No | Records per answer. The publisher page (hint 200) holds a few thousand SKUs; the cursor carries an offset into it so answers stay bounded. |
| `service_id` | string | No | Optional service id (e.g. `6F81-5844-456A` for Compute Engine); when given it is the filter instead of the name. Pattern: ^[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}$. |
| `service_name` | string | Yes | Service display name as the publisher shows it, e.g. `Compute Engine`; matched case-insensitively against each answer group's service name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "next_cursor": "851bc0c2.500.",
  "observed_at_ms": 1798475644985,
  "other_services_dropped": 53,
  "record_count": 500,
  "records": [
    {
      "currency": "USD",
      "description": "C4D Instance Ram running in Alabama",
      "prices": [
        {
          "parsed": {
            "aggregation": null,
            "amount": 0.003495578,
            "currency": "USD",
            "free": false,
            "tier_end": null,
            "tier_start": null,
            "unit": "gigabyte hour",
            "unit_quantity": 1
          },
          "raw": "0.003495578 USD per 1 gigabyte hour"
        }
      ],
      "publication_id": "2026-12-28",
      "retrieved_at": "2026-12-28T16:34:04Z",
      "service_id": "6F81-5844-456A",
      "service_name": "Compute Engine",
      "service_regions": [
        "us-east7"
      ],
      "sku_id": "9063-977B-3CA6",
      "source_record_id": "gcp:9063-977B-3CA6",
      "source_url": "https://cloud.google.com/skus/?currency=USD&filter=9063-977B-3CA6"
    }
  ],
  "service_id": "6F81-5844-456A",
  "service_name": "Compute Engine"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].sku_id` | Unique alphanumeric identifier for the SKU formatted as three 4-character blocks separated by hyphens. |
| `records[].description` | Human-readable description of the SKU, including the resource category and target location. |
| `records[].service_regions[]` | Array of Google Cloud region codes where this SKU is deployed, such as us-east7. |
| `records[].prices[].parsed.amount` | Numeric billing rate charged per unit of consumption for the pricing tier. |
| `records[].prices[].parsed.unit` | Measurement unit applied to the price tier, such as gigabyte hour. |
| `records[].prices[].raw` | Full unmodified price string showing the amount, currency, and unit expression. |
| `next_cursor` | Pagination token required in the cursor parameter of the subsequent request to fetch the next batch. |
| `other_services_dropped` | Count of records returned by the underlying index that were excluded because their service did not match. |

### Notes

- Pagination uses cursor tokens that are strictly tied to the requested service and currency combination.
- Currency input must be a three-letter ISO code such as USD.
- The service_id parameter requires a 12-character hex string formatted as ^[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}$; if omitted, filtering matches against service_name.
- To retrieve an individual SKU by its ID, use [cloudbilling-googleapis/records-get](records-get.md), or use [cloudbilling-googleapis/search](search.md) for freeform text queries.
- Data comes from Google Cloud SKU list prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudbilling-googleapis/records-list.json`](../../../catalog/models/cloudbilling-googleapis/records-list.json) · Store page: https://www.sandbase.ai/model/cloudbilling-googleapis/records-list
