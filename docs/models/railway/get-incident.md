# Railway Incident Details API: pricing, parameters and code examples

`railway/get-incident` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-incident#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Railway incident timelines, component impact levels, and chronological status changes using an incident code slug or status URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-incident#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-incident#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-incident", "slug": "UYOXX10V"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-incident', {'slug': 'UYOXX10V'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-incident", {
  "slug": "UYOXX10V"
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
	result, err := c.Run(ctx, "railway/get-incident", sandbase.Params{
		"slug": "UYOXX10V",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-incident` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively an incident URL, e.g. https://status.railway.com/incident/IFBXJTGG. Pattern: ^https?://.  |
| `slug` | string |  | Incident code, e.g. `IFBXJTGG` (case-insensitive).  |

## Details

This API retrieves detailed information and timeline history for a specific Railway incident. It returns the incident title, current status, worst impact level, affected infrastructure components, and chronological status updates. Requests require either an incident code slug or an incident status URL.

### Use cases

- Pulling the full timeline and resolution notes for a specific Railway outage.
- Correlating deployment failures in your applications with reported regional platform issues.
- Archiving incident reports and component impact details into internal observability tools.
- Displaying real-time updates for active incidents on internal engineering dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-incident" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "UYOXX10V"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Incident code, e.g. `IFBXJTGG` (case-insensitive). |
| `url` | string | No | Alternatively an incident URL, e.g. https://status.railway.com/incident/IFBXJTGG. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "components": [
    {
      "group": "Builds & Deployments",
      "id": "a83c1eb5-855a-46c3-af2c-da91887cffb9",
      "impact": "DEGRADED_PERFORMANCE",
      "name": "US East (Virginia, USA)"
    }
  ],
  "created_at": "2026-12-25T19:00:00+00:00",
  "id": "09dac9be-bd9f-4463-80e5-35062d077419",
  "latest_update": {
    "created_at": "2026-12-26T16:11:00+00:00",
    "id": "f92bbaff-0970-4cf8-aad5-d5ab1c518b2d",
    "message": "Between approximately 19:00 UTC on December 25 and 16:11 UTC on December 26, deployments of websites in US East (Virginia, USA) were failing. Users would hav...",
    "status": "RESOLVED"
  },
  "observed_at_ms": 1798478073331,
  "resolved_at": "2026-12-26T16:11:00+00:00",
  "slug": "UYOXX10V",
  "source_url": "https://api.railwaystatus.com/status/incidents/UYOXX10V",
  "status": "RESOLVED",
  "title": "Website deployments failing in US East",
  "update_count": 1,
  "updated_at": "2026-12-26T16:11:00+00:00",
  "updates": [
    {
      "created_at": "2026-12-26T16:11:00+00:00",
      "id": "f92bbaff-0970-4cf8-aad5-d5ab1c518b2d",
      "message": "Between approximately 19:00 UTC on December 25 and 16:11 UTC on December 26, deployments of websites in US East (Virginia, USA) were failing. Users would hav...",
      "status": "RESOLVED"
    }
  ],
  "url": "https://status.railway.com/incident/UYOXX10V",
  "worst_impact": "DEGRADED_PERFORMANCE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Summary headline describing the incident. |
| `status` | Current state of the incident, such as RESOLVED. |
| `worst_impact` | Highest severity of degradation recorded during the incident, such as DEGRADED_PERFORMANCE. |
| `created_at` | ISO 8601 timestamp when the incident was opened. |
| `resolved_at` | ISO 8601 timestamp when the incident was marked resolved, or null if unresolved. |
| `components[].name` | Name of the affected service or regional infrastructure component. |
| `components[].impact` | Level of disruption experienced by the individual component. |
| `updates[].message` | Text description of the incident status change or mitigation progress. |
| `updates[].created_at` | ISO 8601 timestamp when the update entry was posted. |

### Notes

- You can supply either a case-insensitive incident code in `slug` or a complete incident page link in `url`.
- Requests with invalid or unknown incident identifiers return a `not_found` error.
- Incident updates are listed chronologically with the newest updates appearing first.
- To find incident codes, query [railway/list-incidents](list-incidents.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-incident.json`](../../../catalog/models/railway/get-incident.json) · Store page: https://www.sandbase.ai/model/railway/get-incident
