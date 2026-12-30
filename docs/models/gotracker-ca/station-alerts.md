# GO Tracker Station Alerts API: pricing, parameters and code examples

`gotracker-ca/station-alerts` · data API · GO Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/go-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gotracker-ca%2Fstation-alerts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Are there service changes or notices affecting a GO station.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Fstation-alerts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Fstation-alerts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gotracker-ca/station-alerts", "station": "OA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gotracker-ca/station-alerts', {'station': 'OA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gotracker-ca/station-alerts", {
  "station": "OA"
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
	result, err := c.Run(ctx, "gotracker-ca/station-alerts", sandbase.Params{
		"station": "OA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gotracker-ca/station-alerts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `station` | string | yes | Station code such as OA, or a station name such as 'Oakville GO' or 'Oakville'. lines lists every code.  |

## Details

This API returns active public service notices and safety messages displayed on physical signage at a specified GO train station. Requests require a station identifier, provided either as a short station code or by name. Responses provide message text in both English and French alongside categorized station metadata.

### Use cases

- Display planned holiday service adjustments or construction notices on a transit tracking dashboard.
- Alert commuters to station-specific safety advisories and emergency contact details before they arrive at the platform.
- Deliver bilingual service alerts in English and French to riders of a specific regional station.
- Check whether active disruptions or corridor-level advisories apply to a specific station.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gotracker-ca/station-alerts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"station": "OA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `station` | string | Yes | Station code such as OA, or a station name such as 'Oakville GO' or 'Oakville'. lines lists every code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 9,
  "messages": [
    {
      "category": "RAILCORRIDOR",
      "sub_category": "General",
      "text": "We are running on a Saturday schedule today for the statutory holiday.",
      "text_fr": "Nous suivons aujourd’hui l’horaire du samedi à l’occasion du jour férié."
    }
  ],
  "observed_at_ms": 1798473490094,
  "source_url": "https://www.gotracker.ca/gotracker/mobile/proxy/web/Messages/Signage/Rail/Messages/LW/OA",
  "station": {
    "code": "OA",
    "name": "Oakville GO"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of active signage messages returned for the station. |
| `messages[]` | List of active notices currently displayed on the station's digital signs. |
| `messages[].category` | Scope of the notification, such as RAILSTATION for station-specific alerts or RAILCORRIDOR for broader line notices. |
| `messages[].sub_category` | Specific classification of the alert content, such as General. |
| `messages[].text` | Full message content in English. |
| `messages[].text_fr` | Full message content translated into French. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the alerts were fetched. |
| `station.code` | Two-letter station code matching the query. |
| `station.name` | Full official name of the GO station. |

### Notes

- Accepts two-letter station codes like 'OA' or common names like 'Oakville GO'; all valid station codes can be looked up via [gotracker-ca/lines](lines.md).
- This endpoint provides general advisory and safety notices; use [gotracker-ca/station-departures](station-departures.md) for real-time train-specific cancellations and delays.
- All alerts are provided simultaneously in both English ('text') and French ('text_fr').
- Data comes from GO Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gotracker-ca/station-alerts.json`](../../../catalog/models/gotracker-ca/station-alerts.json) · Store page: https://www.sandbase.ai/model/gotracker-ca/station-alerts
