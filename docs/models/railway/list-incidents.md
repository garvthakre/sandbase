# Railway Incident History API: pricing, parameters and code examples

`railway/list-incidents` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Flist-incidents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List recent Railway status page incidents ordered newest first. Filter records by resolution state, title search keywords, and result limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-incidents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-incidents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/list-incidents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/list-incidents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/list-incidents", {});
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
	result, err := c.Run(ctx, "railway/list-incidents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/list-incidents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in the incident title, e.g. `builds`.  |
| `limit` | number |  | Maximum records, 1-30. Defaults to 30.  |
| `state` | string |  | Which incidents to keep. Defaults to `all`.  |

## Details

This API returns up to 30 of the most recent incidents recorded on Railway's status page, ordered newest first. It accepts optional filters for incident resolution state, title search keywords, and result limits.

### Use cases

- Monitor for active outages affecting Railway infrastructure before triggering deployments.
- Audit historical incidents across specific regions like US East or Southeast Asia.
- Filter for build and deployment disruptions to correlate against automated pipeline failures.
- Retrieve incident slugs to fetch detailed status update timelines via downstream tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/list-incidents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum records, 1-30. Defaults to 30. |
| `q` | string | No | Text to match in the incident title, e.g. `builds`. |
| `state` | string | No | Which incidents to keep. Defaults to `all`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "incidents": [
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
      "resolved_at": "2026-12-26T16:11:00+00:00",
      "slug": "UYOXX10V",
      "status": "RESOLVED",
      "title": "Website deployments failing in US East",
      "update_count": 1,
      "updated_at": "2026-12-26T16:11:00+00:00",
      "url": "https://status.railway.com/incident/UYOXX10V",
      "worst_impact": "DEGRADED_PERFORMANCE"
    }
  ],
  "observed_at_ms": 1798475322766,
  "source_url": "https://api.railwaystatus.com/status/incidents",
  "state": "all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of incident records returned in the response. |
| `incidents[].id` | Unique UUID identifier for the incident. |
| `incidents[].slug` | Short alphanumeric identifier for the incident used in URLs and detail queries. |
| `incidents[].title` | Human-readable summary describing the incident. |
| `incidents[].status` | Current state of the incident, such as RESOLVED. |
| `incidents[].worst_impact` | Highest severity impact recorded across affected components, such as DEGRADED_PERFORMANCE, or null if unspecified. |
| `incidents[].components[].name` | Name and region of the affected infrastructure component. |
| `incidents[].latest_update.message` | Text message from the most recent status update posted for the incident. |
| `incidents[].created_at` | ISO 8601 timestamp with timezone offset indicating when the incident was opened. |
| `observed_at_ms` | Unix timestamp in milliseconds when the status information was retrieved. |

### Notes

- The endpoint returns a maximum of 30 records and does not support page-based pagination.
- Use the `state` parameter to filter by `active`, `resolved`, or `all` incidents.
- To retrieve the complete update timeline for an incident, pass its `slug` to [railway/get-incident](get-incident.md).
- To check overall platform component health rather than incident history, use [railway/get-status](get-status.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/list-incidents.json`](../../../catalog/models/railway/list-incidents.json) · Store page: https://www.sandbase.ai/model/railway/list-incidents
