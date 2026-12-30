# Hetzner pricing Server Auction API: pricing, parameters and code examples

`hetzner/server-auction` · data API · Hetzner pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hetzner-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hetzner%2Fserver-auction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find available servers in the Hetzner Server Auction by CPU, RAM, and datacenter to return hardware specs, pricing, and scheduled price reductions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fserver-auction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fserver-auction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hetzner/server-auction"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hetzner/server-auction', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hetzner/server-auction", {});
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
	result, err := c.Run(ctx, "hetzner/server-auction", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hetzner/server-auction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ecc` | boolean |  | When true, keep only servers with ECC RAM.  |
| `gpu` | boolean |  | When true, keep only servers listed with a GPU.  |
| `sort` | string |  | Sort.  |
| `cursor` | string |  | `next_cursor` of the previous page. Pattern: ^[0-9]{1,6}$.  |
| `currency` | string |  | Currency.  |
| `page_size` | number |  | Page size.  |
| `cpu_vendor` | string |  | Cpu vendor.  |
| `datacenter` | string |  | Datacenter prefix: FSN, HEL, NBG, FSN1, or a hall such as FSN1-DC8. Pattern: ^[A-Za-z0-9-]+$.  |
| `drive_type` | string |  | Keep servers with at least one drive of this type.  |
| `min_ram_gb` | number |  | Min ram gb.  |
| `min_storage_gb` | number |  | Total installed storage in GB.  |
| `max_monthly_price` | number |  | Server monthly price (excluding IPv4 and VAT) in `currency`.  |

## Details

This API searches available servers in the Hetzner Server Auction (Serverbörse), where prices for used dedicated hardware decrease over time until purchased. It accepts filtering parameters such as CPU vendor, minimum RAM, storage size, drive type, datacenter location, and maximum monthly price. The response includes detailed server hardware specifications, pricing, and upcoming reduction schedules.

### Use cases

- Find dedicated servers with at least 64 GB of RAM and NVMe storage in Helsinki under a specific monthly budget.
- Monitor upcoming price reductions on specific Intel or AMD hardware configurations.
- Locate budget-friendly storage servers with large HDD capacities for backup workloads.
- Compare current auction prices against standard catalog rates using [hetzner/dedicated-servers](dedicated-servers.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hetzner/server-auction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cpu_vendor` | string | No | Cpu vendor. |
| `currency` | string | No | Currency. |
| `cursor` | string | No | `next_cursor` of the previous page. Pattern: ^[0-9]{1,6}$. |
| `datacenter` | string | No | Datacenter prefix: FSN, HEL, NBG, FSN1, or a hall such as FSN1-DC8. Pattern: ^[A-Za-z0-9-]+$. |
| `drive_type` | string | No | Keep servers with at least one drive of this type. |
| `ecc` | boolean | No | When true, keep only servers with ECC RAM. |
| `gpu` | boolean | No | When true, keep only servers listed with a GPU. |
| `max_monthly_price` | number | No | Server monthly price (excluding IPv4 and VAT) in `currency`. |
| `min_ram_gb` | number | No | Min ram gb. |
| `min_storage_gb` | number | No | Total installed storage in GB. |
| `page_size` | number | No | Page size. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_count": 113,
  "count": 20,
  "currency": "EUR",
  "matching_count": 113,
  "next_cursor": "20",
  "observed_at_ms": 1798474197114,
  "offset": 0,
  "servers": [
    {
      "bandwidth_mbit": 1000,
      "cpu": {
        "count": 1,
        "name": "Intel Core i7-6700"
      },
      "datacenter": "FSN1-DC1",
      "description": [
        "IPv4"
      ],
      "id": 3134574,
      "ipv4": {
        "amount": 1,
        "hourly": 0.0027,
        "monthly": 1.7
      },
      "next_price_reduction_at": "2026-12-29T10:28:32Z",
      "next_price_reduction_in_s": 65969,
      "price": {
        "currency": "EUR",
        "fixed": false,
        "hourly": 0.1346,
        "monthly": 84,
        "setup": 0
      },
      "ram": {
        "ecc": false,
        "module_mb": 16384,
        "modules": 2,
        "total_gb": 32
      },
      "specials": [
        "IPv4"
      ],
      "storage": {
        "disk_count": 2,
        "disks": [
          "500 GB SSD"
        ],
        "hdd_gb": [],
        "nvme_gb": [],
        "sata_gb": [
          500
        ],
        "total_gb": 1000
      },
      "traffic": "unlimited"
    }
  ],
  "source_last_modified": "Mon, 28 Dec 2026 16:09:03 GMT",
  "source_url": "https://www.hetzner.com/_resources/app/data/app/live_data_sb.json",
  "vat_included": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_count` | Total number of servers currently available in the entire auction. |
| `matching_count` | Number of auction servers matching the provided query filters. |
| `next_cursor` | Numeric offset string used as the cursor parameter to retrieve the next page of results. |
| `servers[].id` | Unique numeric identifier for the specific auction server listing. |
| `servers[].datacenter` | Datacenter code and server room where the machine is located, such as FSN1-DC1. |
| `servers[].next_price_reduction_at` | ISO 8601 UTC timestamp indicating when the server's price is scheduled to drop next. |
| `servers[].price.monthly` | Base monthly server price in the requested currency, excluding VAT and additional IPv4 fees. |
| `servers[].ipv4.monthly` | Monthly cost for the assigned IPv4 address in the specified currency. |
| `servers[].ram.total_gb` | Total installed system memory in gigabytes. |
| `servers[].storage.total_gb` | Total installed storage capacity across all drives in gigabytes. |

### Notes

- Pagination uses an offset-based `cursor` matching the numeric index of subsequent items, controlled by `page_size`.
- Reported prices are net of VAT (`vat_included` is false) and separate from the dedicated IPv4 add-on fee.
- The `datacenter` parameter accepts broad region prefixes (FSN, HEL, NBG) or specific hall identifiers (such as FSN1-DC8).
- To calculate gross totals including regional taxes, query [hetzner/tax-rates](tax-rates.md).
- Data comes from Hetzner pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hetzner/server-auction.json`](../../../catalog/models/hetzner/server-auction.json) · Store page: https://www.sandbase.ai/model/hetzner/server-auction
