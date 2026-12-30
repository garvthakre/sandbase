# Fly.io List Incidents API: pricing, parameters and code examples

`fly/list-incidents` · data API · Fly.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fly-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fly%2Flist-incidents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reviewing recent outages, degradations, or maintenance on Fly.io.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fly%2Flist-incidents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fly%2Flist-incidents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fly/list-incidents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fly/list-incidents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fly/list-incidents", {});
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
	result, err := c.Run(ctx, "fly/list-incidents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fly/list-incidents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum incidents to return (default 10).  |
| `impact` | string |  | Optional impact filter (e.g. 'minor', 'major', 'critical').  |
| `status` | string |  | Optional status filter (e.g. 'resolved', 'investigating').  |

## Details

This API retrieves a list of recent service incidents, outages, and maintenance events reported by Fly.io. It accepts optional filter parameters for incident severity, resolution status, and the maximum number of items to return. If no parameters are provided, it returns default recent incidents.

### Use cases

- Correlate application downtime or error spikes with active platform-level service disruptions.
- Filter and display active maintenance or critical issues within internal operational dashboards.
- Audit past infrastructure outages to calculate historical platform reliability and service availability.
- Send automated notifications to engineering teams when a new major or critical incident is opened.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fly/list-incidents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `impact` | string | No | Optional impact filter (e.g. 'minor', 'major', 'critical'). |
| `limit` | number | No | Maximum incidents to return (default 10). |
| `status` | string | No | Optional status filter (e.g. 'resolved', 'investigating'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "created_at": "2026-12-07T05:15:25Z",
      "id": "01M97EV7WDERQWBQFRSKZHXV73",
      "impact": "minor",
      "latest_update": "Latency and error rates on the Machines API have returned to normal, and we’ve resolved this incident.",
      "name": "API service disruption",
      "resolved_at": "2026-12-07T05:59:24Z",
      "shortlink": null,
      "status": "resolved"
    }
  ],
  "returned": 10,
  "total_incidents": 25,
  "url": "https://status.flyio.net/api/v2/incidents.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of incident records matching the request parameters. |
| `items[].id` | Unique string identifier assigned to the incident. |
| `items[].name` | Summary title describing the incident or affected service component. |
| `items[].impact` | Severity classification of the incident, such as minor, major, or critical. |
| `items[].status` | Current lifecycle status of the incident, such as resolved or investigating. |
| `items[].created_at` | Timestamp indicating when the incident was created, in ISO 8601 UTC format. |
| `items[].resolved_at` | Timestamp indicating when the incident was closed, in ISO 8601 UTC format, or null if ongoing. |
| `items[].latest_update` | Most recent text update or resolution note posted for the incident. |
| `returned` | Number of incident items returned in the current response. |
| `total_incidents` | Total count of matching incidents available across the platform history. |

### Notes

- The 'limit' parameter defaults to 10 if not explicitly defined in the request.
- The 'impact' parameter accepts values such as 'minor', 'major', and 'critical', while 'status' accepts values like 'investigating' and 'resolved'.
- Timestamps for 'created_at' and 'resolved_at' are formatted as ISO 8601 UTC strings (e.g., 'YYYY-MM-DDTHH:MM:SSZ').
- To check real-time system component health alongside recent incidents, use [fly/get-status](get-status.md).
- Data comes from Fly.io and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fly/list-incidents.json`](../../../catalog/models/fly/list-incidents.json) · Store page: https://www.sandbase.ai/model/fly/list-incidents
