# RIPE NCC / RIPEstat IP Overview API: pricing, parameters and code examples

`ripe/lookup-ip` · data API · RIPE NCC / RIPEstat · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ripe-ncc-ripestat.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ripe%2Flookup-ip#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have an IP address or CIDR prefix and want its BGP announcement status, originating ASN(s), holder organization, and IANA allocation block.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Flookup-ip#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Flookup-ip#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ripe/lookup-ip", "resource": "193.0.0.0/21"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ripe/lookup-ip', {'resource': '193.0.0.0/21'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ripe/lookup-ip", {
  "resource": "193.0.0.0/21"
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
	result, err := c.Run(ctx, "ripe/lookup-ip", sandbase.Params{
		"resource": "193.0.0.0/21",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ripe/lookup-ip` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `resource` | string | yes | IPv4 address, IPv6 address, or CIDR prefix (for example '193.0.0.1' or '193.0.0.0/21').  |

## Details

This API retrieves BGP routing and allocation details for a specified IPv4 or IPv6 address or CIDR prefix. It returns active announcement status, originating Autonomous System Numbers (ASNs) with holder names, and the parent IANA allocation block. The request requires a single resource string representing the IP or prefix.

### Use cases

- Verify whether a specific IP address or network prefix is actively announced on global BGP tables.
- Identify the originating ASN and organization name responsible for routing an IP prefix.
- Determine the parent IANA address block and regional registry status for a network range.
- Check if an announcement reflects an exact prefix match or a broader covering route.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ripe/lookup-ip" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"resource": "193.0.0.0/21"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `resource` | string | Yes | IPv4 address, IPv6 address, or CIDR prefix (for example '193.0.0.1' or '193.0.0.0/21'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announced": true,
  "asns": [
    {
      "asn": 3333,
      "holder": "RIPE-NCC-AS Reseaux IP Europeens Network Coordination Centre (RIPE NCC)"
    }
  ],
  "block": {
    "description": "RIPE NCC (Status: ALLOCATED)",
    "name": "IANA IPv4 Address Space Registry",
    "resource": "193.0.0.0/8"
  },
  "is_less_specific": false,
  "query_time": "2026-12-28T08:00:00",
  "resource": "193.0.0.0/21"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announced` | Boolean indicating whether the specified prefix is actively announced in BGP. |
| `asns[]` | List of Autonomous Systems observed originating the prefix in routing tables. |
| `asns[].asn` | The Autonomous System Number (ASN) originating the prefix, expressed as an integer. |
| `asns[].holder` | The registered organization name associated with the originating ASN. |
| `block.description` | Allocation status and assigned regional registry for the parent IANA block. |
| `block.name` | The name of the registry managing the parent address space. |
| `block.resource` | The high-level parent CIDR block assigned by IANA covering this resource. |
| `is_less_specific` | Boolean flag indicating whether the returned data corresponds to a broader covering prefix instead of an exact match. |
| `query_time` | Timestamp of the route data snapshot in ISO 8601 format. |
| `resource` | The queried IP address or CIDR prefix. |

### Notes

- Accepts individual IPv4 addresses, IPv6 addresses, or CIDR network notations (such as '193.0.0.1' or '193.0.0.0/21').
- If the exact prefix is not announced, the API may return routing details for the nearest less-specific covering prefix with 'is_less_specific' set to true.
- To look up full profile details for an originating ASN, use [ripe/get-asn-overview](get-asn-overview.md).
- To inspect all prefixes announced by an identified ASN, query [ripe/list-announced-prefixes](list-announced-prefixes.md).
- Data comes from RIPE NCC / RIPEstat and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ripe/lookup-ip.json`](../../../catalog/models/ripe/lookup-ip.json) · Store page: https://www.sandbase.ai/model/ripe/lookup-ip
