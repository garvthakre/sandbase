# Google Cloud SKU list prices Search API: pricing, parameters and code examples

`cloudbilling-googleapis/search` · data API · Google Cloud SKU list prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-cloud-sku-list-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudbilling-googleapis%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find SKUs by words in their description (`E2 Instance Core`, `Network Internet Egress`) or by service name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudbilling-googleapis/search", "query": "E2 Instance Core running in Americas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudbilling-googleapis/search', {'query': 'E2 Instance Core running in Americas'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudbilling-googleapis/search", {
  "query": "E2 Instance Core running in Americas"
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
	result, err := c.Run(ctx, "cloudbilling-googleapis/search", sandbase.Params{
		"query": "E2 Instance Core running in Americas",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudbilling-googleapis/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Free text; the publisher rejects an empty query.  |
| `cursor` | string |  | `next_cursor` of the previous page for the same query, currency and region.  |
| `region` | string |  | Google Cloud region code as published in `service_regions` (`us-east4`, `europe-west1`, `northamerica-south1`, `global`, `na`), matched case-insensitively. Keeps only the SKUs of the publisher page whose…  |
| `currency` | string |  | ISO 4217 code the publisher should price in (USD and EUR observed). Pattern: ^[A-Za-z]{3}$.  |
| `page_size_hint` | number |  | Passed to the publisher as its page-size argument; results per page vary around it.  |

## Details

This API performs free-text searches across Google Cloud SKU descriptions and service names, returning list pricing and regional metadata. It requires a text query and accepts optional parameters for currency, page size hints, pagination cursors, and canonical region filtering. Each result record contains structured pricing tiers, canonical region codes, and service associations.

### Use cases

- Search for specific machine type SKUs by description terms such as 'E2 Instance Core'.
- Filter compute and storage pricing to specific geographical regions using canonical region codes.
- Retrieve unit list prices in alternative supported currencies like EUR or USD.
- Group and inspect the distribution of matching SKUs across Google Cloud services.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudbilling-googleapis/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "E2 Instance Core running in Americas"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | ISO 4217 code the publisher should price in (USD and EUR observed). Pattern: ^[A-Za-z]{3}$. |
| `cursor` | string | No | `next_cursor` of the previous page for the same query, currency and region. |
| `page_size_hint` | number | No | Passed to the publisher as its page-size argument; results per page vary around it. |
| `query` | string | Yes | Free text; the publisher rejects an empty query. |
| `region` | string | No | Google Cloud region code as published in `service_regions` (`us-east4`, `europe-west1`, `northamerica-south1`, `global`, `na`), matched case-insensitively. Keeps only the SKUs of the publisher page whose `service_regions` carry it; `region_dropped` counts the rest. Applied per page: follow `next_cursor` with the same region for the remaining pages. Pattern: ^[A-Za-z][A-Za-z0-9-]{1,40}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "next_cursor": "CqIBCnF0eXBlLmdvb2dsZWFwaXMuY29tL2VudGVycHJpc2UuY3JtLm9oYXJhLmVudGl0eS5wcm90by5zdG9yYWdlLmdyYXBoLnNlcnZpbmcudjEuU3RvcmFnZVNlYXJjaFByb2R1Y3RzUmVxdWVzdFBhcmFtc...",
  "observed_at_ms": 1798475643815,
  "query": "E2 Instance Core running in Americas",
  "record_count": 34,
  "records": [
    {
      "currency": "USD",
      "description": "C4 Instance Core running in Mexico",
      "prices": [
        {
          "parsed": {
            "aggregation": null,
            "amount": 0.0377685,
            "currency": "USD",
            "free": false,
            "tier_end": null,
            "tier_start": null,
            "unit": "hour",
            "unit_quantity": 1
          },
          "raw": "0.0377685 USD per 1 hour"
        }
      ],
      "publication_id": "2026-12-28",
      "retrieved_at": "2026-12-28T16:34:03Z",
      "service_id": "6F81-5844-456A",
      "service_name": "Compute Engine",
      "service_regions": [
        "northamerica-south1"
      ],
      "sku_id": "E807-E284-C927",
      "source_record_id": "gcp:E807-E284-C927",
      "source_url": "https://cloud.google.com/skus/?currency=USD&filter=E807-E284-C927"
    }
  ],
  "services": [
    {
      "service_id": "6F81-5844-456A",
      "service_name": "Compute Engine",
      "sku_count": 14
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | The ISO 4217 currency code applied to all prices in the response. |
| `next_cursor` | An opaque string token used as the cursor parameter to fetch the next page of results. |
| `record_count` | The total number of SKU records returned in the current response page. |
| `records[].sku_id` | The unique identifier assigned to the Google Cloud SKU. |
| `records[].description` | The plain-text description of the SKU as provided by Google Cloud. |
| `records[].service_regions[]` | Canonical Google Cloud region codes where the SKU is available, such as us-central1 or northamerica-south1. |
| `records[].prices[].parsed.amount` | The numerical list price rate per unit quantity for the specified tier. |
| `records[].prices[].parsed.unit` | The billing unit for the SKU rate, such as 'hour'. |
| `records[].prices[].raw` | The complete unparsed price string combining the amount, currency, and unit expression. |
| `services[].sku_count` | The count of matching SKUs found under this specific service within the search result. |

### Notes

- Omit geographic names from the `query` text and pass canonical identifiers into `region` instead, since SKU descriptions refer to identical locations inconsistently.
- The `page_size_hint` input is not a rigid limit; results are grouped by service and page counts vary between 10 and a few thousand records.
- Pass the returned `next_cursor` value alongside the original `query`, `currency`, and `region` to iterate through sequential result pages.
- To retrieve pricing for a single known SKU ID without searching, use [cloudbilling-googleapis/records-get](records-get.md), or browse an entire service catalog with [cloudbilling-googleapis/records-list](records-list.md).
- Data comes from Google Cloud SKU list prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudbilling-googleapis/search.json`](../../../catalog/models/cloudbilling-googleapis/search.json) · Store page: https://www.sandbase.ai/model/cloudbilling-googleapis/search
