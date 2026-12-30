# Hetzner pricing Dedicated Servers API: pricing, parameters and code examples

`hetzner/dedicated-servers` · data API · Hetzner pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hetzner-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hetzner%2Fdedicated-servers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare dedicated bare-metal servers or find the product key for a model before calling dedicated_server or product_price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fdedicated-servers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fdedicated-servers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hetzner/dedicated-servers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hetzner/dedicated-servers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hetzner/dedicated-servers", {});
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
	result, err := c.Run(ctx, "hetzner/dedicated-servers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hetzner/dedicated-servers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `line` | string |  | Model-name prefix, case-insensitive: AX, EX, SX, DX, GEX. Pattern: ^[A-Za-z]+$.  |
| `currency` | string |  | Currency of the returned prices. Hetzner posts separate EUR and USD lists; USD prices are not a conversion.  |
| `language` | string |  | Language of the catalog export (affects country names).  |
| `cpu_vendor` | string |  | Keep servers whose CPU name starts with this vendor.  |
| `datacenter` | string |  | Keep servers offered in this datacenter: FSN1, NBG1 or HEL1 (a 3-letter prefix such as FSN also matches). Pattern: ^[A-Za-z]{3}[0-9]?$.  |
| `min_ram_gb` | number |  | Keep servers whose largest RAM configuration is at least this many GB.  |
| `instant_available` | boolean |  | When true, keep only servers Hetzner marks as instantly available.  |
| `max_monthly_price` | number |  | Keep servers whose base monthly price (in `currency`, excluding VAT) is at most this.  |

## Details

This endpoint returns Hetzner's dedicated root server catalog, detailing hardware specifications, data center availability, and base pricing. It accepts optional filter parameters including CPU vendor, server line, minimum RAM, target data center, maximum monthly price, and instant availability flags.

### Use cases

- Find a server's product key to query targeted pricing details in hetzner/product-price.
- Filter configurations by minimum RAM and CPU specifications for compute-intensive workloads.
- Locate GPU-equipped server models ready for immediate provisioning in specific data centers.
- Compare base recurring hardware costs across dedicated server lines like AX, EX, SX, and DX.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hetzner/dedicated-servers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cpu_vendor` | string | No | Keep servers whose CPU name starts with this vendor. |
| `currency` | string | No | Currency of the returned prices. Hetzner posts separate EUR and USD lists; USD prices are not a conversion. |
| `datacenter` | string | No | Keep servers offered in this datacenter: FSN1, NBG1 or HEL1 (a 3-letter prefix such as FSN also matches). Pattern: ^[A-Za-z]{3}[0-9]?$. |
| `instant_available` | boolean | No | When true, keep only servers Hetzner marks as instantly available. |
| `language` | string | No | Language of the catalog export (affects country names). |
| `line` | string | No | Model-name prefix, case-insensitive: AX, EX, SX, DX, GEX. Pattern: ^[A-Za-z]+$. |
| `max_monthly_price` | number | No | Keep servers whose base monthly price (in `currency`, excluding VAT) is at most this. |
| `min_ram_gb` | number | No | Keep servers whose largest RAM configuration is at least this many GB. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_count": 15,
  "count": 15,
  "currency": "EUR",
  "language": "en",
  "observed_at_ms": 1798474197346,
  "servers": [
    {
      "category": "Dedicated Root Server AX",
      "configurations": [
        {
          "drives": [
            {
              "amount": 2,
              "generation": null,
              "size_gb": 512,
              "type": "NVMe"
            }
          ],
          "ram": [
            {
              "amount": 1,
              "generation": "DDR5",
              "size_gb": 64,
              "type": null
            }
          ]
        }
      ],
      "configurator_url": "https://www.hetzner.com/dedicated-rootserver/ax42/configurator/",
      "cpu": {
        "benchmark": null,
        "cores": 8,
        "frequency_ghz": 3.65,
        "full_name": "AMD Ryzen™ 7 PRO 8700GE Octa-Core Phoenix 1 (Zen4) Simultaneous Multithreading",
        "generation": "Octa-Core Phoenix 1 (Zen4)",
        "name": "AMD Ryzen™ 7 PRO 8700GE",
        "threads": 16
      },
      "datacenters": [
        {
          "code": "FSN1",
          "country_code": "de"
        }
      ],
      "drives": {
        "by_type": {
          "HDD": {
            "count": 0,
            "size_gb": 0
          },
          "NVMe": {
            "count": 2,
            "size_gb": 512
          },
          "SATA": {
            "count": 0,
            "size_gb": 0
          }
        },
        "count": 2,
        "max_gb": 512,
        "min_gb": 512
      },
      "gpu": null,
      "instant_available": true,
      "instant_available_datacenters": [
        "FSN1"
      ],
      "line": "AX Servers",
      "name": "AX42",
      "network": {
        "bandwidth": 1000,
        "bandwidth_max": 1000,
        "traffic": "Unlimited"
      },
      "price": {
        "currency": "EUR",
        "hourly": 0.1586,
        "ipv4": {
          "amount": 1,
          "hourly": 0.0027,
          "monthly": 1.7
        },
        "max_monthly": 99,
        "monthly": 99,
        "setup": 49
      },
      "product_key": "ROBOT_1719+ROBOT_1266",
      "ram": {
        "ecc_available": true,
        "max_gb": 64,
        "min_gb": 64
      },
      "specials": [
        "IPv4"
      ],
      "url": "https://www.hetzner.com/dedicated-rootserver/ax42/"
    }
  ],
  "source_last_modified": "Mon, 28 Dec 2026 16:09:07 GMT",
  "source_url": "https://www.hetzner.com/_resources/app/data/app/live_data_en_EUR.json",
  "vat_included": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `servers[].name` | The server model designation, such as AX42 or EX63. |
| `servers[].product_key` | The internal composite identifier used to order or look up the server product. |
| `servers[].cpu.name` | The brand and model name of the installed processor. |
| `servers[].ram.max_gb` | The maximum RAM capacity supported by this server model, measured in gigabytes. |
| `servers[].drives.by_type.NVMe.size_gb` | Total storage capacity of NVMe drives included in the configuration, measured in gigabytes. |
| `servers[].gpu` | The installed graphics processing unit model name, or null if the server has no dedicated GPU. |
| `servers[].instant_available_datacenters[]` | Data center location codes where this server is currently available for express delivery. |
| `servers[].price.monthly` | The base monthly price in the requested currency, excluding VAT. |

### Notes

- The full catalog is returned in a single response payload without pagination.
- Base prices exclude VAT; local tax rates can be referenced using [hetzner/tax-rates](tax-rates.md).
- The datacenter filter accepts either a 3-character location prefix like FSN or an exact 4-character identifier like FSN1.
- Hetzner maintains separate lists for EUR and USD pricing; USD figures are independent listings rather than live exchange conversions.
- Data comes from Hetzner pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hetzner/dedicated-servers.json`](../../../catalog/models/hetzner/dedicated-servers.json) · Store page: https://www.sandbase.ai/model/hetzner/dedicated-servers
