# Asian Development Bank List Projects API: pricing, parameters and code examples

`adb/list-projects` · data API · Asian Development Bank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/asian-development-bank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adb%2Flist-projects#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking ADB sovereign and non-sovereign loans, grants, and technical assistance projects.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adb/list-projects"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adb/list-projects', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adb/list-projects", {});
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
	result, err := c.Run(ctx, "adb/list-projects", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adb/list-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of projects to return (default 15).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against project title, ID, and description.  |
| `status` | string |  | Project pipeline stage: 'approved' or 'proposed'.  |

## Details

This API retrieves recent Asian Development Bank development projects, covering loans, grants, and technical assistance initiatives. It accepts optional parameters to filter by pipeline stage, search by keyword, and limit the number of returned records.

### Use cases

- Monitoring newly approved sovereign and non-sovereign development loans.
- Tracking proposed projects early in the preparation and review pipeline.
- Searching for regional initiatives by matching keywords against project titles and descriptions.
- Extracting ADB project numbers to correlate with development finance and contract datasets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adb/list-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of projects to return (default 15). |
| `query` | string | No | Optional case-insensitive keyword filter matched against project title, ID, and description. |
| `status` | string | No | Project pipeline stage: 'approved' or 'proposed'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_url": "https://www.adb.org/rss/approved-projects",
  "items": [
    {
      "description": "The proposed subproject will support Ningxia Hui Autonomous Region in promoting service-sector development and consumption through evidence-based and locally...",
      "project_number": "10014960-003",
      "published_at": "2026-12-23",
      "title": "Enhancing Service Sector Development and Consumption in Ningxia Hui Autonomous Region",
      "url": "https://www.adb.org/projects/10014960-003/main"
    }
  ],
  "status": "approved",
  "total_in_feed": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_url` | The URL of the source RSS feed corresponding to the requested project status. |
| `status` | The project pipeline stage filter that was queried, such as approved or proposed. |
| `total_in_feed` | The total number of project items currently available in the source feed. |
| `items[]` | A list of project records matching the query parameters. |
| `items[].project_number` | The unique Asian Development Bank project identifier. |
| `items[].title` | The official title of the project or technical assistance subproject. |
| `items[].description` | A text summary outlining the project objectives, scope, and financing context. |
| `items[].published_at` | The publication date of the project record in YYYY-MM-DD format. |
| `items[].url` | The web link to the official project detail page on the ADB website. |

### Notes

- The status parameter accepts either 'approved' or 'proposed' to target specific pipeline stages.
- The query parameter performs a case-insensitive search across the project title, project ID, and description.
- The limit parameter restricts the number of items returned, defaulting to 15.
- To track procurement and bidding activity tied to these projects, use [adb/list-procurement-notices](list-procurement-notices.md).
- Data comes from Asian Development Bank and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adb/list-projects.json`](../../../catalog/models/adb/list-projects.json) · Store page: https://www.sandbase.ai/model/adb/list-projects
