# Instatus Get Service Status API: pricing, parameters and code examples

`instatus/get-service-status` · data API · Instatus · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instatus.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instatus%2Fget-service-status#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get operational status, outage report counts, and active incidents for third-party services using a service slug or Instatus Now URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instatus%2Fget-service-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instatus%2Fget-service-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instatus/get-service-status", "slug": "openai.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instatus/get-service-status', {'slug': 'openai.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instatus/get-service-status", {
  "slug": "openai.com"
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
	result, err := c.Run(ctx, "instatus/get-service-status", sandbase.Params{
		"slug": "openai.com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instatus/get-service-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Instatus Now URL such as 'https://instatus.com/now/openai.com'.  |
| `slug` | string |  | Service domain or product slug (e.g. 'openai.com', 'github.com', 'anthropic.com').  |

## Details

This API returns the real-time operational status, user outage report volumes, and active incidents for third-party services tracked on Instatus Now. It requires either the service domain or slug as an input, or the full Instatus Now URL.

### Use cases

- Verify whether external dependencies like GitHub, Cloudflare, or OpenAI are currently down before diagnosing internal failures.
- Compare recent user incident reports against hourly baselines to detect emerging third-party degradations.
- Display live operational status and incident notifications on internal developer dashboards.
- Trigger automated failover routing when an integrated third-party service reports degraded performance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instatus/get-service-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "openai.com"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Service domain or product slug (e.g. 'openai.com', 'github.com', 'anthropic.com'). |
| `url` | string | No | Full Instatus Now URL such as 'https://instatus.com/now/openai.com'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "baseline_reports_per_hour": 126,
  "checked_at": "2026-12-28T16:46:19.526Z",
  "incidents": [
    {
      "impact": "DEGRADEDPERFORMANCE",
      "latest_message": "We’re investigating a potential issue for the listed services and checking how it affects users. We’ll share an update when we know more.",
      "name": "Degraded Performace on ChatGPT Work",
      "started_at": "2026-10-28 03:39:58",
      "status": "INVESTIGATING",
      "type": "incident"
    }
  ],
  "is_down": false,
  "name": "OpenAI",
  "reports_last_12_hours": 326,
  "reports_last_hour": 9,
  "slug": "openai.com",
  "status": "up",
  "status_page_url": "https://status.openai.com",
  "url": "https://instatus.com/now/openai.com",
  "website": "https://openai.com/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Current operational health of the service, such as 'up' or 'down'. |
| `is_down` | Boolean flag indicating whether the service is currently experiencing an outage. |
| `baseline_reports_per_hour` | Expected baseline number of user outage reports per hour during normal operation. |
| `reports_last_hour` | Total count of user outage reports submitted during the preceding hour. |
| `reports_last_12_hours` | Total count of user outage reports submitted over the past 12 hours. |
| `incidents[]` | List of active or recent incident notices associated with the service. |
| `incidents[].impact` | Severity level of the incident, such as 'DEGRADEDPERFORMANCE'. |
| `incidents[].latest_message` | Most recent status text or update note published regarding the incident. |
| `incidents[].started_at` | Timestamp indicating when the incident was opened, in 'YYYY-MM-DD HH:MM:SS' format. |
| `status_page_url` | Direct URL to the third-party service's official public status page. |

### Notes

- You can identify the service using either the domain `slug` (such as 'openai.com') or the complete `url` parameter.
- The `incidents` array returns an empty list if there are no ongoing or recent incidents recorded for the service.
- To review broader historical outage data across tracked services, use [instatus/list-outages](list-outages.md).
- Data comes from Instatus and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instatus/get-service-status.json`](../../../catalog/models/instatus/get-service-status.json) · Store page: https://www.sandbase.ai/model/instatus/get-service-status
