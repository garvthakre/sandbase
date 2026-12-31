# IPinfo ASN Details API: pricing, parameters and code examples

`ipinfo/get-asn` · data API · IPinfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ipinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ipinfo%2Fget-asn#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up metadata and announced IP prefix ranges for any Autonomous System Number by providing an ASN identifier and an optional prefix range limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ipinfo%2Fget-asn#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ipinfo%2Fget-asn#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ipinfo/get-asn", "asn": "AS15169"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ipinfo/get-asn', {'asn': 'AS15169'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ipinfo/get-asn", {
  "asn": "AS15169"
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
	result, err := c.Run(ctx, "ipinfo/get-asn", sandbase.Params{
		"asn": "AS15169",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ipinfo/get-asn` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asn` | string | yes | ASN identifier (e.g. 'AS15169' or '15169') or full ipinfo.io/AS<num> URL.  |
| `max_ranges` | number |  | Maximum CIDR IP ranges to return (default 50).  |

## Details

The IPinfo Get Asn endpoint returns metadata and announced IP prefix ranges for a specified Autonomous System Number (ASN). It requires an ASN identifier or URL, and optionally accepts a limit on the number of advertised CIDR blocks to retrieve.

### Use cases

- Auditing the total IPv4 and IPv6 address space managed by a specific hosting or network provider.
- Mapping an organization's Autonomous System Number to its registered domain name and regional internet registry.
- Extracting announced CIDR prefixes to construct firewall rules or network route filters.
- Classifying network infrastructure types by verifying whether an ASN is registered as hosting, ISP, or enterprise.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ipinfo/get-asn" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asn": "AS15169"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asn` | string | Yes | ASN identifier (e.g. 'AS15169' or '15169') or full ipinfo.io/AS<num> URL. |
| `max_ranges` | number | No | Maximum CIDR IP ranges to return (default 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allocated": "2000-03-30 00:00:00+00",
  "as_type": "hosting",
  "asn": "AS15169",
  "country": "US",
  "domain": "google.com",
  "ip_ranges": [
    "34.112.0.0/14"
  ],
  "ipv4_addresses": 2640128,
  "ipv6_addresses": "952314389439949536459800000000",
  "name": "Google LLC",
  "registry": "ARIN",
  "url": "https://ipinfo.io/AS15169"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asn` | The normalized Autonomous System Number with the AS prefix, such as AS15169. |
| `name` | The registered legal name of the organization that owns the ASN. |
| `country` | The two-letter ISO country code where the ASN registration is based. |
| `registry` | The regional internet registry managing the ASN allocation, such as ARIN or RIPE. |
| `allocated` | The timestamp indicating when the ASN was allocated, formatted as YYYY-MM-DD HH:MM:SS+ZZ. |
| `as_type` | The operational category of the ASN, such as hosting or ISP. |
| `ipv4_addresses` | The total count of allocated IPv4 addresses under this ASN as an integer. |
| `ipv6_addresses` | The total count of allocated IPv6 addresses represented as a numerical string. |
| `ip_ranges[]` | A list of announced network prefixes in standard CIDR notation. |

### Notes

- The 'asn' parameter accepts the prefix format (AS15169), the raw integer (15169), or a complete ipinfo.io ASN URL.
- The 'max_ranges' parameter defaults to 50 CIDR blocks if omitted from the request.
- To analyze a specific IP address rather than an entire network block, use the [ipinfo/lookup-ip](lookup-ip.md) endpoint.
- Data comes from IPinfo and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ipinfo/get-asn.json`](../../../catalog/models/ipinfo/get-asn.json) · Store page: https://www.sandbase.ai/model/ipinfo/get-asn
