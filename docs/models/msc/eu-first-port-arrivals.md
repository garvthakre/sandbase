# MSC shipment tracking and schedules Eu First Port Arrivals API: pricing, parameters and code examples

`msc/eu-first-port-arrivals` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Feu-first-port-arrivals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

EU customs pre-arrival work: which MSC vessel/voyage enters the EU where and when, and the customs office code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Feu-first-port-arrivals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Feu-first-port-arrivals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/eu-first-port-arrivals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/eu-first-port-arrivals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/eu-first-port-arrivals", {});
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
	result, err := c.Run(ctx, "msc/eu-first-port-arrivals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/eu-first-port-arrivals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `vessel` | string |  | Case-insensitive substring matched against vessel name and IMO.  |

## Details

This API retrieves scheduled arrival details for Mediterranean Shipping Company (MSC) vessels reaching their first port of call in Europe. It returns voyage identifiers, arrival ports, estimated arrival times, and national customs office codes. Requests accept an optional substring filter for vessel names or IMO numbers.

### Use cases

- Preparing EU Entry Summary Declarations (ENS) by identifying the customs office reference code for a voyage's initial port of entry.
- Tracking upcoming MSC fleet arrivals at European border inspection posts.
- Verifying the estimated time of arrival (ETA) for inbound ocean freight prior to customs pre-clearance.
- Filtering upcoming European port entries by vessel name or IMO number to coordinate port operations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/eu-first-port-arrivals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `vessel` | string | No | Case-insensitive substring matched against vessel name and IMO. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "arrivals": [
    {
      "customs_office_reference": "GB000170",
      "eta": "2026-12-21T12:00:00",
      "first_european_port": "LONDON GATEWAY PORT, GB (1st UK Port)",
      "imo": "9305013",
      "vessel_name": "MSC CHULAI III",
      "voyage_number": "WM647R"
    }
  ],
  "count": 116,
  "observed_at_ms": 1798441284782,
  "source_url": "https://www.msc.com/en/tools/vsa",
  "total_arrivals": 116,
  "vessel": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `arrivals[].customs_office_reference` | The official customs office reference code for the port of initial entry into the customs territory. |
| `arrivals[].eta` | The estimated date and time of arrival at the first European port in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `arrivals[].first_european_port` | The name and two-letter country code of the initial port of call in Europe, including its entry status annotation. |
| `arrivals[].imo` | The seven-digit International Maritime Organization vessel identification number as a string. |
| `arrivals[].vessel_name` | The commercial name of the arriving MSC or partner vessel. |
| `arrivals[].voyage_number` | The carrier's voyage identification code for the inbound journey. |
| `count` | The number of arrival records included in the current response. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the arrival data was fetched from the source. |
| `total_arrivals` | The total number of upcoming first-port arrivals available across the entire schedule. |

### Notes

- The optional `vessel` parameter performs a case-insensitive substring match across both vessel names and IMO numbers.
- If no `vessel` filter is supplied, the endpoint returns all scheduled European first-port arrivals in a single payload without pagination.
- For detailed port-specific schedules beyond first European arrivals, refer to [msc/port-arrivals-departures](port-arrivals-departures.md) or [msc/vessel-schedule](vessel-schedule.md).
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/eu-first-port-arrivals.json`](../../../catalog/models/msc/eu-first-port-arrivals.json) · Store page: https://www.sandbase.ai/model/msc/eu-first-port-arrivals
