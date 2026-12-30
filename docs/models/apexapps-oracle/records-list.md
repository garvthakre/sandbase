# Oracle Cloud Infrastructure price list Records List API: pricing, parameters and code examples

`apexapps-oracle/records-list` · data API · Oracle Cloud Infrastructure price list · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oracle-cloud-infrastructure-price-list.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apexapps-oracle%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To collect the whole OCI price panel for one currency page by page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apexapps-oracle/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apexapps-oracle/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apexapps-oracle/records-list", {});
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
	result, err := c.Run(ctx, "apexapps-oracle/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apexapps-oracle/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `currency` | string |  | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$.  |
| `page_size` | number |  | Parts per page (1 to 250, default 100). Most parts have one tier; 54 USD parts have two to four.  |
| `continuation` | string |  | `next_cursor` from the previous page. It carries the currency; `currency` may be omitted or must match.  |

## Details

This endpoint returns the complete current Oracle Cloud Infrastructure (OCI) price list for a specified currency, partitioned into records per product part and price tier. Requests accept an optional ISO 4217 currency code, a page size, and a continuation cursor for pagination. If the upstream publication changes during pagination, the request fails with an invalid input error rather than mixing versions.

### Use cases

- Ingest the complete catalog of current OCI cloud service rates into an internal billing and cost-tracking engine.
- Monitor global infrastructure pricing changes across different localized currencies over time.
- Build a multi-cloud rate comparison tool comparing OCI compute, storage, and networking units against other providers.
- Populate offline pricing caches to support cloud architecture cost estimation worksheets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apexapps-oracle/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | `next_cursor` from the previous page. It carries the currency; `currency` may be omitted or must match. |
| `currency` | string | No | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$. |
| `page_size` | number | No | Parts per page (1 to 250, default 100). Most parts have one tier; 54 USD parts have two to four. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "491b3974a9d2f0cb791a4f7e98473ed6a37c20d06e9aada283860fa40c0876e2",
  "currency": "USD",
  "next_cursor": "oci1|USD|2026-12-10T17:15:23.037Z|491b3974a9d2f0cb791a4f7e98473ed6a37c20d06e9aada283860fa40c0876e2|100",
  "observed_at_ms": 1798475699824,
  "offset": 0,
  "page_size": 100,
  "part_count": 669,
  "parts_returned": 100,
  "parts_without_price": 0,
  "publication_id": "2026-12-10T17:15:23.037Z",
  "record_count": 102,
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
  "source_url": "https://apexapps.oracle.com/pls/apex/cetools/api/v1/products/?currencyCode=USD"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_hash` | The SHA-256 digest of the canonical item payload, used to validate version consistency across pages. |
| `currency` | The three-letter ISO 4217 currency code applied to all unit prices in the response, such as USD. |
| `next_cursor` | An opaque pagination cursor encoding the currency, publication timestamp, content hash, and current item offset. |
| `part_count` | The total number of unique product parts available in the specified currency's price list. |
| `records[].part_number` | The alphanumeric SKU or part number identifying the OCI product, such as B107951. |
| `records[].display_name` | The human-readable name of the specific service item or feature. |
| `records[].metric_name` | The unit of measure used for billing, such as Port Hour or Gigabyte (GB) Storage Capacity Per Month. |
| `records[].unit_price` | The numeric cost per unit in the specified currency for this pricing tier. |
| `records[].tier_index` | The zero-based index of the price tier for part numbers that support multiple volume or usage tiers. |
| `records[].source_record_id` | The composite identifier representing the record, combining source, part number, currency, and tier index. |

### Notes

- To look up rate information for a specific individual part rather than listing the entire catalog, use [apexapps-oracle/records-get](records-get.md).
- Pagination is controlled via `page_size` (1 to 250, default 100) and `continuation`, which must be populated using the `next_cursor` string from the preceding response.
- If the source publication updates while traversing pages, subsequent requests using the old cursor will return an `invalid_input` error with code `publication_changed`.
- The `currency` parameter expects a 3-letter ISO code (defaulting to `USD`), and requesting an unsupported currency returns a `not_found` error.
- Data comes from Oracle Cloud Infrastructure price list and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apexapps-oracle/records-list.json`](../../../catalog/models/apexapps-oracle/records-list.json) · Store page: https://www.sandbase.ai/model/apexapps-oracle/records-list
