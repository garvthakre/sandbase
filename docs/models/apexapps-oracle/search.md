# Oracle Cloud Infrastructure price list Search API: pricing, parameters and code examples

`apexapps-oracle/search` · data API · Oracle Cloud Infrastructure price list · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oracle-cloud-infrastructure-price-list.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apexapps-oracle%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Oracle Cloud Infrastructure price lists by keyword and currency to retrieve matching part details, metric units, tiers, and unit prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apexapps-oracle/search", "q": "exascale storage"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apexapps-oracle/search', {'q': 'exascale storage'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apexapps-oracle/search", {
  "q": "exascale storage"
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
	result, err := c.Run(ctx, "apexapps-oracle/search", sandbase.Params{
		"q": "exascale storage",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apexapps-oracle/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Search terms, all of which must occur in the part's display name or service category.  |
| `limit` | number |  | Matching parts per page (default 25).  |
| `offset` | number |  | Matching parts to skip; pass the previous `next_cursor`.  |
| `currency` | string |  | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$.  |

## Details

This API searches Oracle Cloud Infrastructure price lists for parts whose display name or service category matches all specified query terms. It accepts search keywords, an optional three-letter currency code, and pagination parameters. The response includes matching part details, metric units, tiering structures, and unit prices.

### Use cases

- Look up part numbers and unit pricing for specific hardware shapes like GPU H100 instances.
- Retrieve all billing line items associated with storage products such as block volumes or Exascale storage.
- Find pricing metrics and rates for database services using keywords like autonomous.
- Verify product availability and billing models across different regional price lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apexapps-oracle/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "exascale storage"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$. |
| `limit` | number | No | Matching parts per page (default 25). |
| `offset` | number | No | Matching parts to skip; pass the previous `next_cursor`. |
| `q` | string | Yes | Search terms, all of which must occur in the part's display name or service category. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "limit": 25,
  "match_count": 2,
  "next_cursor": null,
  "observed_at_ms": 1798475699829,
  "offset": 0,
  "parts_returned": 2,
  "publication_id": "2026-12-10T17:15:23.037Z",
  "q": "exascale storage",
  "record_count": 2,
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
| `currency` | The three-letter ISO 4217 currency code used for the returned pricing records. |
| `match_count` | The total number of unique parts matching the search query across all pages. |
| `next_cursor` | The offset value to pass into subsequent requests to fetch the next page of parts, or null if on the last page. |
| `records[].part_number` | The unique Oracle part identifier code for the product or service. |
| `records[].display_name` | The human-readable title of the Oracle Cloud Infrastructure product. |
| `records[].service_category` | The broader service taxonomy or product grouping to which the part belongs. |
| `records[].metric_name` | The measurement unit and billing interval applied to the rate, such as Gigabyte Storage Capacity Per Month. |
| `records[].unit_price` | The rate charged per billing unit in the designated currency. |
| `records[].price_model` | The billing structure applied to the part, such as PAY_AS_YOU_GO. |

### Notes

- The search query in `q` is split by whitespace and requires every term to appear case-insensitively within either the display name or service category.
- Pagination uses `limit` and `offset`; supply the `next_cursor` value to `offset` to navigate to the subsequent page.
- The `currency` parameter expects a 3-character ISO 4217 string (defaults to USD); invalid or unsupported currencies result in a not_found error.
- Queries with no matching parts return an empty `records` list with a `match_count` of 0, but full price sheets can be browsed sequentially using [apexapps-oracle/records-list](records-list.md).
- Data comes from Oracle Cloud Infrastructure price list and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apexapps-oracle/search.json`](../../../catalog/models/apexapps-oracle/search.json) · Store page: https://www.sandbase.ai/model/apexapps-oracle/search
