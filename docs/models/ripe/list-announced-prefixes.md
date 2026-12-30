# RIPE NCC / RIPEstat List Announced Prefixes API: pricing, parameters and code examples

`ripe/list-announced-prefixes` · data API · RIPE NCC / RIPEstat · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ripe-ncc-ripestat.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ripe%2Flist-announced-prefixes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you want the list of BGP-announced IPv4/IPv6 prefixes originated by an ASN.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Flist-announced-prefixes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Flist-announced-prefixes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ripe/list-announced-prefixes", "asn": "3333"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ripe/list-announced-prefixes', {'asn': '3333'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ripe/list-announced-prefixes", {
  "asn": "3333"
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
	result, err := c.Run(ctx, "ripe/list-announced-prefixes", sandbase.Params{
		"asn": "3333",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ripe/list-announced-prefixes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asn` | string | yes | Autonomous System Number with or without 'AS' prefix (for example 'AS3333' or '3333').  |
| `limit` | number |  | Maximum number of prefixes to return (default 50, max 200).  |
| `offset` | number |  | Number of prefixes to skip for pagination.  |

## Details

This API returns the list of IPv4 and IPv6 BGP routing prefixes currently originated by a specified Autonomous System (ASN). It requires an ASN provided as an integer string or with an 'AS' prefix, and accepts optional limit and offset parameters for pagination. Responses include individual CIDR prefixes, the observed announcement time window, and the total count of announced prefixes.

### Use cases

- Auditing all IPv4 and IPv6 address ranges originated by an organization's network.
- Detecting unexpected or hijacked BGP route announcements originating from an ASN.
- Cataloging the IP space of transit providers and external network peers for firewall rule generation.
- Validating network prefix propagation after BGP configuration changes or data center migrations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ripe/list-announced-prefixes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asn": "3333"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asn` | string | Yes | Autonomous System Number with or without 'AS' prefix (for example 'AS3333' or '3333'). |
| `limit` | number | No | Maximum number of prefixes to return (default 50, max 200). |
| `offset` | number | No | Number of prefixes to skip for pagination. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asn": "3333",
  "continuation": null,
  "prefixes": [
    {
      "endtime": "2026-12-28T08:00:00",
      "prefix": "193.0.22.0/23",
      "starttime": "2026-12-14T08:00:00"
    }
  ],
  "total_prefixes": 8
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asn` | The Autonomous System Number queried, returned as a string. |
| `continuation` | A pagination token for fetching additional results, or null when all items are returned. |
| `prefixes[]` | Array containing the BGP prefixes announced by the Autonomous System. |
| `prefixes[].prefix` | The announced IP route expressed in standard CIDR notation. |
| `prefixes[].starttime` | ISO 8601 timestamp indicating when this prefix announcement observation window began. |
| `prefixes[].endtime` | ISO 8601 timestamp indicating when this prefix announcement observation window ended. |
| `total_prefixes` | The total number of prefixes announced by the ASN across all pages. |

### Notes

- The `asn` parameter accepts values formatted with or without the 'AS' prefix, such as '3333' or 'AS3333'.
- Pagination is controlled using the `limit` (default 50, maximum 200) and `offset` request parameters.
- To look up higher-level organizational metadata and registration details for the ASN, use [ripe/get-asn-overview](get-asn-overview.md).
- Data comes from RIPE NCC / RIPEstat and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ripe/list-announced-prefixes.json`](../../../catalog/models/ripe/list-announced-prefixes.json) · Store page: https://www.sandbase.ai/model/ripe/list-announced-prefixes
