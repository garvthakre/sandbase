# Paycom career pages Search API: pricing, parameters and code examples

`paycomonline/search` · data API · Paycom career pages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/paycom-career-pages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=paycomonline%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To list or search one employer's openings; get filter ids from board first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "paycomonline/search", "clientkey": "870330F1FA6B5B9A3317D134FFAF1355"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('paycomonline/search', {'clientkey': '870330F1FA6B5B9A3317D134FFAF1355'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("paycomonline/search", {
  "clientkey": "870330F1FA6B5B9A3317D134FFAF1355"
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
	result, err := c.Run(ctx, "paycomonline/search", sandbase.Params{
		"clientkey": "870330F1FA6B5B9A3317D134FFAF1355",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/paycomonline/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer recruitment URL on paycomonline.net that carries the clientkey: .../v4/ats/web.php/jobs?clientkey=..., .../v4/ats/web.php/portal/{clientkey}/career-page or .../portal/{clientkey}/jobs/{job_id}.…  |
| `sort` | string |  | Sort order; the board's default (hot jobs first, then newest) otherwise.  |
| `limit` | number |  | Page size (the board's UI offers 10/25/50/100).  |
| `offset` | number |  | 0-based offset; pass next_offset back here.  |
| `keyword` | string |  | Full-text keyword (matches titles and description text).  |
| `hot_only` | boolean |  | Only postings the employer flags as Hot Jobs.  |
| `clientkey` | string |  | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$.  |
| `location_id` | string |  | A board.locations[].id. Pattern: ^locationId-[0-9]{1,12}$.  |
| `category_ids` | array |  | board.filters.categories[].id values (any of).  |
| `distance_miles` | number |  | Radius around location_id; needs location_id. Omit for an exact location match.  |
| `shift_type_ids` | array |  | board.filters.shift_types[].id values (any of).  |
| `travel_type_ids` | array |  | board.filters.travel_types[].id values (any of).  |
| `position_type_ids` | array |  | board.filters.position_types[].id values (any of).  |
| `work_environments` | array |  | R fully remote, F optional work from home, H hybrid, T temporary remote (board.filters.work_environments).  |
| `education_level_ids` | array |  | board.filters.education_levels[].id values (any of).  |

## Details

This API returns a paginated list of job openings from a specific employer's Paycom career portal, including job titles, location strings, and description snippets. Requests require either the employer's 32-character hexadecimal client key or a valid Paycom recruitment URL. Results can be filtered by keyword, location, radius, category, position type, education level, shift type, travel requirements, and remote work environment.

### Use cases

- Syncing all current open positions for a target employer hosted on Paycom.
- Searching an organization's listings by title or description keyword.
- Filtering openings by specific location identifiers and radius distances.
- Isolating priority openings flagged by the employer as hot jobs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/paycomonline/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"clientkey": "870330F1FA6B5B9A3317D134FFAF1355"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_ids` | array<string> | No | board.filters.categories[].id values (any of). |
| `clientkey` | string | No | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$. |
| `distance_miles` | number | No | Radius around location_id; needs location_id. Omit for an exact location match. |
| `education_level_ids` | array<string> | No | board.filters.education_levels[].id values (any of). |
| `hot_only` | boolean | No | Only postings the employer flags as Hot Jobs. |
| `keyword` | string | No | Full-text keyword (matches titles and description text). |
| `limit` | number | No | Page size (the board's UI offers 10/25/50/100). |
| `location_id` | string | No | A board.locations[].id. Pattern: ^locationId-[0-9]{1,12}$. |
| `offset` | number | No | 0-based offset; pass next_offset back here. |
| `position_type_ids` | array<string> | No | board.filters.position_types[].id values (any of). |
| `shift_type_ids` | array<string> | No | board.filters.shift_types[].id values (any of). |
| `sort` | string | No | Sort order; the board's default (hot jobs first, then newest) otherwise. |
| `travel_type_ids` | array<string> | No | board.filters.travel_types[].id values (any of). |
| `url` | string | No | A pasted employer recruitment URL on paycomonline.net that carries the clientkey: .../v4/ats/web.php/jobs?clientkey=..., .../v4/ats/web.php/portal/{clientkey}/career-page or .../portal/{clientkey}/jobs/{job_id}. Exactly one of clientkey or url. Pattern: ^https?://(www\.)?paycomonline\.net/v4/ats/. |
| `work_environments` | array<string> | No | R fully remote, F optional work from home, H hybrid, T temporary remote (board.filters.work_environments). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "career_page_url": "https://www.paycomonline.net/v4/ats/web.php/portal/870330F1FA6B5B9A3317D134FFAF1355/career-page",
  "clientkey": "870330F1FA6B5B9A3317D134FFAF1355",
  "count": 7,
  "jobs": [
    {
      "description_snippet": " \r\n\r\nThe Center for Family Representation Inc. (CFR) is an award-winning, innovative law and policy organization that serves primarily Black and Brown...",
      "is_hot_job": true,
      "job_id": 345653,
      "locations": "Manhattan, Queens, Bronx, Staten Island - New York, NY 10013",
      "position_type": "Full-Time",
      "posted_on": null,
      "remote_type": null,
      "title": "Internal Legal Counsel",
      "url": "https://www.paycomonline.net/v4/ats/web.php/portal/870330F1FA6B5B9A3317D134FFAF1355/jobs/345653"
    }
  ],
  "keyword": null,
  "limit": 25,
  "next_offset": null,
  "observed_at_ms": 1798442279306,
  "offset": 0,
  "source": "paycomonline.net",
  "total": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of job openings on the board matching the supplied search and filter criteria. |
| `count` | Number of job listings included in the current response page. |
| `offset` | Zero-based index offset for the current page. |
| `next_offset` | Zero-based index offset to supply for the next page of results, or null when all results have been retrieved. |
| `jobs[].job_id` | Numeric identifier for the individual job posting. |
| `jobs[].title` | Position title of the opening. |
| `jobs[].description_snippet` | Short plain-text excerpt of the job description. |
| `jobs[].locations` | Location names, city, state, and postal code string associated with the opening. |
| `jobs[].is_hot_job` | Boolean flag indicating whether the employer marked the listing as a high-priority hot job. |
| `jobs[].url` | Web address of the individual job posting on paycomonline.net. |

### Notes

- Requests must include exactly one of 'clientkey' (a 32-character hexadecimal string) or 'url' pointing to the employer's Paycom portal.
- To paginate through results, pass the returned 'next_offset' into the 'offset' parameter of the next call until 'next_offset' is null.
- Filter IDs for 'location_id', 'category_ids', and 'position_type_ids' can be obtained from [paycomonline/board](board.md).
- Use [paycomonline/job](job.md) with a listing's 'job_id' to retrieve the full posting details and un-truncated description.
- Data comes from Paycom career pages and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/paycomonline/search.json`](../../../catalog/models/paycomonline/search.json) · Store page: https://www.sandbase.ai/model/paycomonline/search
