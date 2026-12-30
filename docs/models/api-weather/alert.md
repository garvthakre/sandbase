# National Weather Service API Alert API: pricing, parameters and code examples

`api-weather/alert` · data API · National Weather Service API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-weather-service-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather%2Falert#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full text of an alert returned by alerts_active or alerts_history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Falert#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather%2Falert#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather/alert", "id": "urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather/alert', {'id': 'urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather/alert", {
  "id": "urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1"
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
	result, err := c.Run(ctx, "api-weather/alert", sandbase.Params{
		"id": "urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather/alert` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | CAP identifier, e.g. urn:oid:2.49.0.1.840.0.9e766ef59956321185e90b57796fe623a623b014.001.1. Pattern: ^urn:oid:[0-9][0-9.]*(\.[0-9a-f]+)?\.[0-9]+\.[0-9]+$.  |
| `url` | string |  | Alternative to id: the alert URL https://api.weather.gov/alerts/urn:oid:...  |

## Details

This API retrieves detailed information for a single National Weather Service (NWS) alert using its unique CAP identifier or direct URL. It returns full descriptive text, instructions, severity indicators, timing metadata, affected zone codes, and geographic polygon boundaries when available.

### Use cases

- Displaying complete advisory text and emergency instructions for an alert found in a list feed.
- Plotting exact storm polygon boundaries and bounding boxes on an interactive mapping interface.
- Extracting Universal Geographic Code (UGC) and FIPS zone identifiers to alert specific regional facilities.
- Triggering automated operational workflows based on alert severity, certainty, and expiration timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather/alert" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | CAP identifier, e.g. urn:oid:2.49.0.1.840.0.9e766ef59956321185e90b57796fe623a623b014.001.1. Pattern: ^urn:oid:[0-9][0-9.]*(\.[0-9a-f]+)?\.[0-9]+\.[0-9]+$. |
| `url` | string | No | Alternative to id: the alert URL https://api.weather.gov/alerts/urn:oid:... |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alert": {
    "affected_zones": [
      "FLC091"
    ],
    "area_desc": "Okaloosa, FL",
    "category": "Met",
    "certainty": "Observed",
    "description": "...The Flood Warning continues for the following river in Florida...\n\nShoal River Near Crestview affecting Okaloosa County.\n\nFor the Shoal River...including ...",
    "distance_km": null,
    "effective": "2026-12-22T10:30:00-06:00",
    "ends": "2026-12-26T20:00:00-06:00",
    "event": "Flood Warning",
    "expires": "2026-12-22T22:30:00-06:00",
    "has_polygon": true,
    "headline": "Flood Warning issued December 22 at 10:30AM CST until December 26 at 8:00PM CST by NWS Mobile AL",
    "id": "urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1",
    "instruction": null,
    "match": "polygon",
    "message_type": "Alert",
    "nws_headline": "FLOOD WARNING NOW IN EFFECT FROM THURSDAY MORNING TO SATURDAY EVENING",
    "onset": "2026-12-24T10:00:00-06:00",
    "response": "Avoid",
    "same": [
      "012091"
    ],
    "sender_name": "NWS Mobile AL",
    "sent": "2026-12-22T10:30:00-06:00",
    "severity": "Severe",
    "spatial_precision": "polygon",
    "status": "Actual",
    "ugc": [
      "FLC091"
    ],
    "urgency": "Immediate",
    "url": "https://api.weather.gov/alerts/urn:oid:2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1",
    "vtec": "/O.EXT.KMOB.FL.W.0052.261224T1600Z-261227T0200Z/"
  },
  "location": {
    "area_m2": 25510995,
    "bbox": [
      -86.63
    ],
    "centroid": [
      -86.544722
    ],
    "kind": "Polygon"
  },
  "missing": [],
  "observed_at_ms": 1798478605417,
  "polygon": [
    [
      -86.5
    ]
  ],
  "sources": [
    {
      "name": "NWS alert",
      "observed_at": "2026-12-28T17:23:25Z",
      "url": "https://api.weather.gov/alerts/urn%3Aoid%3A2.49.0.1.840.0.54c55d6453185bf21e82229f097e92614ee6ff6c.001.1"
    }
  ],
  "spatial_precision": "polygon"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `alert.id` | Unique Common Alerting Protocol (CAP) identifier string formatted as a URN OID. |
| `alert.event` | Standardized title of the weather hazard event, such as Flood Warning. |
| `alert.severity` | Assessed severity rating of the event, such as Severe or Moderate. |
| `alert.description` | Full text body of the warning containing meteorologist notes, affected areas, and timing. |
| `alert.effective` | ISO 8601 timestamp with UTC offset indicating when the alert was issued or takes effect. |
| `alert.affected_zones[]` | List of NWS Universal Geographic Code (UGC) strings for counties or zones affected by the alert. |
| `location.area_m2` | Total surface area enclosed by the alert boundary in square meters. |
| `location.centroid` | Center point coordinate pair for the alert area formatted as [longitude, latitude]. |
| `polygon[]` | Array of [longitude, latitude] coordinate pairs defining the exterior boundary of the storm polygon. |

### Notes

- You must supply either the CAP identifier in `id` or the full NWS alert address in `url`.
- The `polygon` array and `location` object are only populated when `alert.has_polygon` is true.
- To review local weather conditions alongside an alert, query [api-weather/observations-latest](observations-latest.md).
- Data comes from National Weather Service API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather/alert.json`](../../../catalog/models/api-weather/alert.json) · Store page: https://www.sandbase.ai/model/api-weather/alert
