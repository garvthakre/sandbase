# IPinfo IP Geolocation and Network API: pricing, parameters and code examples

`ipinfo/lookup-ip` · data API · IPinfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ipinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ipinfo%2Flookup-ip#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Enriching an IPv4 or IPv6 address with geographic location and network ownership.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ipinfo%2Flookup-ip#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ipinfo%2Flookup-ip#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ipinfo/lookup-ip", "ip": "8.8.8.8"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ipinfo/lookup-ip', {'ip': '8.8.8.8'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ipinfo/lookup-ip", {
  "ip": "8.8.8.8"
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
	result, err := c.Run(ctx, "ipinfo/lookup-ip", sandbase.Params{
		"ip": "8.8.8.8",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ipinfo/lookup-ip` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ip` | string | yes | IPv4 or IPv6 address (e.g. '8.8.8.8') or ipinfo.io/<ip> URL.  |

## Details

This API retrieves geolocation, network ownership, and host metadata for a specific IP address. It requires a single IPv4 or IPv6 address or an ipinfo.io lookup URL as input. The returned data includes city and country locations, latitude and longitude coordinates, autonomous system details, and reverse DNS hostnames.

### Use cases

- Determining the approximate geographical region and timezone of website visitors to customize content.
- Enriching security event logs with reverse DNS hostnames and network ownership details.
- Checking whether incoming requests originate from anycast routing networks.
- Validating user-submitted location details against the detected IP country and postal code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ipinfo/lookup-ip" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ip": "8.8.8.8"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ip` | string | Yes | IPv4 or IPv6 address (e.g. '8.8.8.8') or ipinfo.io/<ip> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "anycast": true,
  "bogon": null,
  "city": "Mountain View",
  "country": "US",
  "hostname": "dns.google",
  "ip": "8.8.8.8",
  "loc": "38.0088,-122.1175",
  "org": "AS15169 Google LLC",
  "postal": "94043",
  "region": "California",
  "timezone": "America/Los_Angeles",
  "url": "https://ipinfo.io/8.8.8.8/json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ip` | The queried IPv4 or IPv6 address. |
| `hostname` | The reverse DNS hostname resolved for the IP address. |
| `anycast` | Boolean indicating whether the IP address uses anycast routing. |
| `city` | The name of the city where the IP address is geographically located. |
| `region` | The state, province, or administrative region where the IP is located. |
| `country` | The two-letter ISO country code representing the location of the IP. |
| `loc` | Approximate geographic coordinates formatted as comma-separated latitude and longitude strings. |
| `postal` | The postal or ZIP code assigned to the geographic area of the IP. |
| `timezone` | The IANA time zone identifier corresponding to the IP location. |
| `org` | The autonomous system number (ASN) and associated organization name managing the IP address. |

### Notes

- The input accepts standalone IPv4 or IPv6 strings as well as formatted ipinfo.io URLs.
- Coordinates in the loc field are formatted as string pairs separated by a comma (latitude,longitude).
- To retrieve detailed autonomous system information matching the ASN in the org field, use [ipinfo/get-asn](get-asn.md).
- Data comes from IPinfo and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ipinfo/lookup-ip.json`](../../../catalog/models/ipinfo/lookup-ip.json) · Store page: https://www.sandbase.ai/model/ipinfo/lookup-ip
