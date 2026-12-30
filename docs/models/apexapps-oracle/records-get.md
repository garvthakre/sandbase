# Oracle Cloud Infrastructure price list Records Get API: pricing, parameters and code examples

`apexapps-oracle/records-get` · data API · Oracle Cloud Infrastructure price list · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oracle-cloud-infrastructure-price-list.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apexapps-oracle%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To price one OCI SKU by its part number (from `records_list`, `search` or Oracle's price list page).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apexapps-oracle/records-get", "part_number": "B107951"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apexapps-oracle/records-get', {'part_number': 'B107951'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apexapps-oracle/records-get", {
  "part_number": "B107951"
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
	result, err := c.Run(ctx, "apexapps-oracle/records-get", sandbase.Params{
		"part_number": "B107951",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apexapps-oracle/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `currency` | string |  | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$.  |
| `part_number` | string | yes | Oracle part number, e.g. `B107951` (case-insensitive). Pattern: ^[A-Za-z0-9]+$.  |

## Details

Returns list price tiers and metadata for a single Oracle Cloud Infrastructure (OCI) part number in a requested currency. It requires an Oracle part number, such as those found via [apexapps-oracle/search](search.md), and optionally accepts a three-letter ISO currency code.

### Use cases

- Look up the current pay-as-you-go unit price for a specific OCI part number.
- Verify pricing tiers and usage metrics for cloud storage or compute SKUs.
- Retrieve price values in alternative supported global currencies for a known SKU.
- Audit effective price publication timestamps against historical cloud billing data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apexapps-oracle/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "B107951"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$. |
| `part_number` | string | Yes | Oracle part number, e.g. `B107951` (case-insensitive). Pattern: ^[A-Za-z0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "observed_at_ms": 1798475699478,
  "part_number": "B107951",
  "publication_id": "2026-12-10T17:15:23.037Z",
  "record_count": 1,
  "records": [
    {
      "currency": "USD",
      "derived_fields": [
        "region"
      ],
      "description": null,
      "display_name": "Oracle Exadata Exascale VM Filesystem Storage",
      "effective_at": "2026-12-10T17:15:23.037Z",
      "memory_gb": null,
      "metric_name": "Gigabyte (GB) Storage Capacity Per Month",
      "operating_system": null,
      "part_number": "B107951",
      "price_model": "PAY_AS_YOU_GO",
      "publication_id": "2026-12-10T17:15:23.037Z",
      "range_max": null,
      "range_min": null,
      "region": "global",
      "retrieved_at": "2026-12-28T16:34:59Z",
      "service_category": "Exadata Exascale Infrastructure",
      "shape": null,
      "source_record_id": "oracle:B107951:USD:0",
      "source_url": "https://apexapps.oracle.com/pls/apex/cetools/api/v1/products/?partNumber=B107951&currencyCode=USD",
      "tenancy": null,
      "term_type": "on_demand",
      "tier_count": 1,
      "tier_index": 0,
      "unit_price": 0.0999,
      "vcpu": null
    }
  ],
  "retrieved_at": "2026-12-28T16:34:59Z",
  "source_url": "https://apexapps.oracle.com/pls/apex/cetools/api/v1/products/?partNumber=B107951&currencyCode=USD"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `part_number` | The queried Oracle part number identifier. |
| `currency` | The 3-letter ISO 4217 currency code for the returned price records. |
| `record_count` | The total number of pricing tier records returned in the response. |
| `records[].display_name` | The public product or service name associated with the part number. |
| `records[].metric_name` | The billing unit and interval applied to the price, such as Gigabyte Storage Capacity Per Month. |
| `records[].unit_price` | The numeric unit rate billed for the metric in the specified currency. |
| `records[].price_model` | The billing model for the part, such as PAY_AS_YOU_GO. |
| `records[].effective_at` | An ISO 8601 timestamp indicating when this list price became active. |
| `records[].tier_index` | Zero-based index identifying the specific pricing tier within tiered pricing structures. |
| `records[].source_url` | The canonical URL used to fetch the product pricing data directly from Oracle. |

### Notes

- Requests take a mandatory alphanumeric `part_number` and an optional case-insensitive 3-letter `currency` code, which defaults to `USD`.
- If the part number is invalid, unknown, or has no published price in the chosen currency, the endpoint returns a `not_found` error.
- To discover valid part numbers, browse the catalog using [apexapps-oracle/records-list](records-list.md) or search by keyword using [apexapps-oracle/search](search.md).
- Data comes from Oracle Cloud Infrastructure price list and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apexapps-oracle/records-get.json`](../../../catalog/models/apexapps-oracle/records-get.json) · Store page: https://www.sandbase.ai/model/apexapps-oracle/records-get
