# RIPE NCC / RIPEstat Get Asn Overview API: pricing, parameters and code examples

`ripe/get-asn-overview` · data API · RIPE NCC / RIPEstat · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ripe-ncc-ripestat.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ripe%2Fget-asn-overview#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have an ASN (such as 'AS3333' or '3333') and want its holder organization, announcement status, and IANA assignment block.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Fget-asn-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Fget-asn-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ripe/get-asn-overview", "asn": "3333"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ripe/get-asn-overview', {'asn': '3333'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ripe/get-asn-overview", {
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
	result, err := c.Run(ctx, "ripe/get-asn-overview", sandbase.Params{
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

Same call via the path form: `POST /v1/api/ripe/get-asn-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asn` | string | yes | Autonomous System Number with or without 'AS' prefix (for example 'AS3333' or '3333').  |

## Details

This API retrieves metadata for a specified Autonomous System Number (ASN), including the organization holding the resource and its current BGP announcement status. It also provides information on the parent IANA registry block allocation. The endpoint requires an ASN string as input.

### Use cases

- Verify the organization holding an Autonomous System during network operations.
- Check whether an ASN is actively announced in global BGP routing tables.
- Map an ASN to its parent IANA 16-bit or 32-bit allocation block.
- Validate ASN registration records when analyzing incoming network traffic.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ripe/get-asn-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asn": "3333"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asn` | string | Yes | Autonomous System Number with or without 'AS' prefix (for example 'AS3333' or '3333'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announced": true,
  "asn": "3333",
  "block": {
    "description": "Assigned by RIPE NCC",
    "name": "IANA 16-bit Autonomous System (AS) Numbers Registry",
    "resource": "3154-3353"
  },
  "holder": "RIPE-NCC-AS Reseaux IP Europeens Network Coordination Centre (RIPE NCC)",
  "query_starttime": "2026-12-28T08:00:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announced` | Boolean flag indicating whether the ASN is currently visible in global BGP routing announcements. |
| `asn` | The queried Autonomous System Number returned as a numeric string. |
| `block.description` | A short summary describing the regional internet registry or entity that assigned the allocation block. |
| `block.name` | The formal name of the IANA registry block governing this ASN range. |
| `block.resource` | The numeric range of ASNs included in the parent registry allocation block. |
| `holder` | The name of the organization or network entity holding the ASN registration. |
| `query_starttime` | The UTC timestamp representing the start time of the data query window in ISO 8601 format. |

### Notes

- The `asn` parameter accepts inputs with or without the leading 'AS' prefix (for example, 'AS3333' or '3333').
- To see the specific IP prefixes advertised by the network, query [ripe/list-announced-prefixes](list-announced-prefixes.md).
- If you have an IP address rather than an ASN, use [ripe/lookup-ip](lookup-ip.md) to resolve its network context first.
- Data comes from RIPE NCC / RIPEstat and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ripe/get-asn-overview.json`](../../../catalog/models/ripe/get-asn-overview.json) · Store page: https://www.sandbase.ai/model/ripe/get-asn-overview
