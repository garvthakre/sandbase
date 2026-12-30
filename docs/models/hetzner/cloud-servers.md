# Hetzner pricing Cloud Servers API: pricing, parameters and code examples

`hetzner/cloud-servers` · data API · Hetzner pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hetzner-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hetzner%2Fcloud-servers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare Hetzner Cloud VM prices across locations or find the cheapest type with a given vCPU count.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fcloud-servers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fcloud-servers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hetzner/cloud-servers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hetzner/cloud-servers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hetzner/cloud-servers", {});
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
	result, err := c.Run(ctx, "hetzner/cloud-servers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hetzner/cloud-servers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string |  | dedicated = `Dedicated - General Purpose` (CCX), shared = `Shared - Regular Performance` (CPX).  |
| `currency` | string |  | Currency.  |
| `location` | string |  | Keep only types offered at this location and return only that location's price: FSN1, NBG1, HEL1, ASH1, HIL1, SIN (a 3-letter prefix matches). Pattern: ^[A-Za-z]{3}[0-9]?$.  |
| `min_vcpus` | number |  | Min vcpus.  |
| `max_monthly_price` | number |  | Keep types with at least one returned location at or under this monthly price.  |

## Details

This API returns pricing tables for Hetzner Cloud virtual server models, covering shared AMD (CPX) and dedicated vCPU (CCX) instances. It details hourly, monthly, setup, and traffic tier costs per data center location, along with primary IPv4 address pricing. All request parameters—such as category, location, currency, maximum monthly cost, and minimum vCPUs—are optional filters.

### Use cases

- Compare cloud server hourly and monthly rates across different data center locations.
- Filter for the most cost-effective server configuration meeting a target minimum vCPU count.
- Calculate projected bandwidth costs using location-specific baseline traffic allowances and per-terabyte overage tiers.
- Identify available server plans that fit under a strict monthly infrastructure spending cap.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hetzner/cloud-servers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | dedicated = `Dedicated - General Purpose` (CCX), shared = `Shared - Regular Performance` (CPX). |
| `currency` | string | No | Currency. |
| `location` | string | No | Keep only types offered at this location and return only that location's price: FSN1, NBG1, HEL1, ASH1, HIL1, SIN (a 3-letter prefix matches). Pattern: ^[A-Za-z]{3}[0-9]?$. |
| `max_monthly_price` | number | No | Keep types with at least one returned location at or under this monthly price. |
| `min_vcpus` | number | No | Min vcpus. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_count": 18,
  "count": 18,
  "currency": "EUR",
  "observed_at_ms": 1798474197047,
  "primary_ipv4": {
    "hourly": 0.0008,
    "monthly": 0.5,
    "setup": 0
  },
  "server_types": [
    {
      "category": "Shared - Regular Performance",
      "cpu_vendor": "amd",
      "locations": [
        {
          "hourly": 0.008,
          "location": "HEL1",
          "monthly": 4.99,
          "setup": 0,
          "traffic_tiers": [
            {
              "from_tb": 0,
              "price_per_tb": 0
            }
          ]
        }
      ],
      "name": "CPX02",
      "vcpus": 1
    }
  ],
  "source_last_modified": "Mon, 07 Dec 2026 11:49:04 GMT",
  "source_url": "https://www.hetzner.com/_resources/app/data/bench/cloud_data.json",
  "vat_included": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter currency code applied to all price figures in the response. |
| `primary_ipv4.monthly` | Monthly cost for an assigned primary IPv4 address. |
| `server_types[].name` | Identifier code of the server model, such as CPX02 or CCX13. |
| `server_types[].category` | Classification of the instance type, indicating shared or dedicated vCPU performance. |
| `server_types[].vcpus` | Count of virtual CPU cores allocated to the server type. |
| `server_types[].locations[].location` | Data center location identifier where the server plan is offered, such as HEL1, FSN1, or ASH. |
| `server_types[].locations[].monthly` | Recurring base monthly cost for running the server in the specified location. |
| `server_types[].locations[].hourly` | Hourly rate billed for the instance in the specified location. |
| `server_types[].locations[].traffic_tiers[].price_per_tb` | Cost per terabyte of outbound bandwidth once consumption exceeds the tier threshold. |
| `vat_included` | Boolean flag indicating whether the returned price values include value-added tax. |

### Notes

- Shared Intel CX server types are not covered in this dataset; it only includes CPX (shared AMD) and CCX (dedicated vCPU) models.
- The location filter accepts either full site codes like FSN1 or 3-letter site prefixes like FSN.
- Reported prices are net figures; refer to [hetzner/tax-rates](tax-rates.md) to look up country-specific value-added tax rates.
- Data comes from Hetzner pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hetzner/cloud-servers.json`](../../../catalog/models/hetzner/cloud-servers.json) · Store page: https://www.sandbase.ai/model/hetzner/cloud-servers
