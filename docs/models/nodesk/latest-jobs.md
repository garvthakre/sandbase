# NoDesk Latest Jobs API: pricing, parameters and code examples

`nodesk/latest-jobs` · data API · NoDesk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nodesk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nodesk%2Flatest-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Monitor new postings or seed a crawl without a keyword; use search_jobs for filtering beyond the newest ten.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Flatest-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Flatest-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nodesk/latest-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nodesk/latest-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nodesk/latest-jobs", {});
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
	result, err := c.Run(ctx, "nodesk/latest-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nodesk/latest-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string |  | Optional listing path under /remote-jobs/ (engineering, python, europe/engineering, ...). Unknown paths are not_found. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*(/[a-z0-9]+(-[a-z0-9]+)*)?$.  |

## Details

This API returns the ten most recently published remote job listings from NoDesk's feed, including job titles, hiring companies, publication timestamps, and description excerpts. Requests accept an optional category path to narrow the listings by role, skill tag, region, or employment type. If omitted, it returns the latest ten listings across all categories.

### Use cases

- Check for newly posted remote jobs on a scheduled polling interval.
- Seed a job crawling pipeline with the newest listings without specifying search keywords.
- Display a live widget of the latest engineering or regional remote job openings.
- Trigger alerts in a messaging channel whenever a new job appears in a specific category path.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nodesk/latest-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional listing path under /remote-jobs/ (engineering, python, europe/engineering, ...). Unknown paths are not_found. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*(/[a-z0-9]+(-[a-z0-9]+)*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "feed_title": "Remote Jobs on NoDesk",
  "observed_at_ms": 1798441357760,
  "records": [
    {
      "company_name": "CrowdStrike",
      "description_text": "As a global leader in cybersecurity, CrowdStrike protects the people, processes and technologies that drive modern organizations. Since 2011, our mission has...",
      "published_at": "Sat, 26 Dec 2026 04:30:22 +0200",
      "slug": "crowdstrike-detection-engineer-iii-falcon-complete-remote",
      "title": "Detection Engineer III, Falcon Complete (Remote)",
      "url": "https://nodesk.co/remote-jobs/crowdstrike-detection-engineer-iii-falcon-complete-remote/"
    }
  ],
  "source_url": "https://nodesk.co/remote-jobs/index.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The requested category filter path, or null if fetching the global feed. |
| `feed_title` | The display name of the remote jobs feed. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the feed was retrieved. |
| `source_url` | The direct URL to the source XML feed. |
| `records[].company_name` | The name of the company hiring for the position. |
| `records[].description_text` | A truncated text excerpt from the job posting's description. |
| `records[].published_at` | The publication date and time formatted as an RFC 2822 date string with timezone offset. |
| `records[].slug` | The unique URL identifier for the job posting. |
| `records[].title` | The full title of the remote job role. |
| `records[].url` | The full web link to the job posting on NoDesk. |

### Notes

- Results are capped at the ten most recently published jobs; use [nodesk/search-jobs](search-jobs.md) for keyword search and pagination beyond the latest ten items.
- The optional `category` parameter accepts lower-case hyphenated paths matching `^[a-z0-9]+(-[a-z0-9]+)*(/[a-z0-9]+(-[a-z0-9]+)*)?$` (e.g., `engineering` or `europe/engineering`).
- Supplying an unknown category path returns a not_found error rather than an empty listing.
- You can retrieve the full details of an individual posting using its slug with [nodesk/get-job](get-job.md).
- Data comes from NoDesk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nodesk/latest-jobs.json`](../../../catalog/models/nodesk/latest-jobs.json) · Store page: https://www.sandbase.ai/model/nodesk/latest-jobs
