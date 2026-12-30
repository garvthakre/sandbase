# MSC shipment tracking and schedules List Ports API: pricing, parameters and code examples

`msc/list-ports` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Flist-ports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search_sailing_schedule or port_arrivals_departures when you have a port name and need its MSC port id or UN/LOCODE.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Flist-ports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Flist-ports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/list-ports"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/list-ports', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/list-ports", {});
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
	result, err := c.Run(ctx, "msc/list-ports", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/list-ports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against the port name and UN/LOCODE.  |
| `country` | string |  | ISO-2 country code filter, e.g. US. Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns MSC's reference catalog of ports and countries, including internal port IDs, UN/LOCODEs, country associations, and geographical coordinates. It accepts an optional two-letter ISO country code and a query string to filter the list by port name or UN/LOCODE substring. Call this endpoint to resolve port names into the identifiers required by MSC scheduling services.

### Use cases

- Resolving user-entered port names to MSC port IDs before querying schedule endpoints.
- Looking up the UN/LOCODE and GPS coordinates for an MSC-serviced port.
- Populating searchable port and country dropdowns in logistics management interfaces.
- Filtering MSC port facilities located within a specific country using an ISO-2 code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/list-ports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | ISO-2 country code filter, e.g. US. Pattern: ^[A-Za-z]{2}$. |
| `query` | string | No | Case-insensitive substring matched against the port name and UN/LOCODE. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 597,
  "countries": [
    {
      "country_id": "7",
      "iso_code": "AL",
      "name": "ALBANIA"
    }
  ],
  "country": null,
  "observed_at_ms": 1798441284403,
  "ports": [
    {
      "country_iso_code": "DK",
      "country_name": "DENMARK",
      "latitude": 57.047036,
      "longitude": 10.055766,
      "name": "AALBORG",
      "port_id": 896,
      "un_locode": "DKAAL"
    }
  ],
  "query": null,
  "source_url": "https://www.msc.com/en/search-a-schedule",
  "total_ports": 597
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of port records returned in the response array. |
| `countries[].iso_code` | Two-letter ISO country code for the reference country. |
| `countries[].name` | Standard name of the reference country. |
| `ports[].port_id` | MSC's unique numeric identifier for the port facility. |
| `ports[].name` | Standard name of the port. |
| `ports[].un_locode` | Standard five-character UN/LOCODE identifying the port location. |
| `ports[].country_iso_code` | Two-letter ISO code for the country where the port is located. |
| `ports[].latitude` | Geographic latitude of the port in decimal degrees. |
| `ports[].longitude` | Geographic longitude of the port in decimal degrees. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the reference data was collected. |

### Notes

- The optional `country` parameter requires an exact two-letter ISO country code matching `^[A-Za-z]{2}$`.
- The optional `query` parameter matches substrings against both port names and UN/LOCODE strings case-insensitively.
- Use the retrieved `port_id` or `un_locode` values as inputs for [msc/search-sailing-schedule](search-sailing-schedule.md) and [msc/port-arrivals-departures](port-arrivals-departures.md).
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/list-ports.json`](../../../catalog/models/msc/list-ports.json) · Store page: https://www.sandbase.ai/model/msc/list-ports
