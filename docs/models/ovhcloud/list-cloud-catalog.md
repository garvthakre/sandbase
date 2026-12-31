# OVHcloud Public Cloud Catalog API: pricing, parameters and code examples

`ovhcloud/list-cloud-catalog` · data API · OVHcloud · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ovhcloud.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ovhcloud%2Flist-cloud-catalog#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Querying OVHcloud Public Cloud instance, GPU, AI, and storage pricing SKUs by subsidiary and keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-cloud-catalog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-cloud-catalog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ovhcloud/list-cloud-catalog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ovhcloud/list-cloud-catalog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ovhcloud/list-cloud-catalog", {});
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
	result, err := c.Run(ctx, "ovhcloud/list-cloud-catalog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ovhcloud/list-cloud-catalog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional case-insensitive filter on planCode, invoiceName, or product.  |
| `subsidiary` | string |  | OVHcloud subsidiary code (default US; EU supports FR, DE, GB, ES, IT, PL, PT, NL, IE, WE, WS).  |

## Details

This API returns OVHcloud Public Cloud catalog SKUs, addons, and invoice descriptors for a specified subsidiary. It accepts an optional regional subsidiary code, a keyword filter, and a maximum result limit.

### Use cases

- Looking up plan codes and invoice names for Public Cloud quota addons.
- Checking catalog availability across different regional subsidiaries such as US, FR, or DE.
- Filtering for specific cloud instance, storage, or AI SKUs by keyword.
- Mapping OVHcloud product identifiers to invoice descriptions for billing reconciliation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ovhcloud/list-cloud-catalog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20). |
| `query` | string | No | Optional case-insensitive filter on planCode, invoiceName, or product. |
| `subsidiary` | string | No | OVHcloud subsidiary code (default US; EU supports FR, DE, GB, ES, IT, PL, PT, NL, IE, WE, WS). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "items": [
    {
      "currency": "USD",
      "invoice_name": "Public Cloud quota for 100 servers",
      "plan_code": "quota-100vms",
      "price": null,
      "price_description": null,
      "product": "publiccloud-quota-100vms"
    }
  ],
  "matched": 626,
  "returned": 20,
  "subsidiary": "US",
  "total_addons": 626,
  "url": "https://api.us.ovhcloud.com/v1/order/catalog/public/cloud?ovhSubsidiary=US"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code used for the catalog (e.g., USD). |
| `items[].invoice_name` | Description of the plan or addon as displayed on customer invoices. |
| `items[].plan_code` | Unique machine-readable identifier for the catalog plan or addon. |
| `items[].product` | Internal product classification string for the item. |
| `items[].price` | Catalog price value, or null if not applicable or included at no charge. |
| `matched` | Total number of catalog entries that matched the query criteria. |
| `returned` | Count of catalog items included in the current response. |
| `subsidiary` | OVHcloud legal subsidiary code evaluated for this catalog query. |
| `url` | Full upstream catalog endpoint URL queried for the response. |

### Notes

- The default subsidiary is 'US', but European subsidiaries like 'FR', 'DE', 'GB', 'ES', and 'PL' are also supported.
- Results default to 20 items per request unless altered using the 'limit' parameter.
- The 'query' parameter runs a case-insensitive match against 'plan_code', 'invoice_name', and 'product'.
- To query virtual private server configurations instead of public cloud items, use [ovhcloud/list-vps-plans](list-vps-plans.md).
- Data comes from OVHcloud and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ovhcloud/list-cloud-catalog.json`](../../../catalog/models/ovhcloud/list-cloud-catalog.json) · Store page: https://www.sandbase.ai/model/ovhcloud/list-cloud-catalog
