# Hacker News Hiring Jobs API: pricing, parameters and code examples

`news-ycombinator/hiring-jobs` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Fhiring-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find jobs posted on Hacker News for a month, filter them by keyword (stack, city, company) or remote.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fhiring-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fhiring-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/hiring-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/hiring-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/hiring-jobs", {});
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
	result, err := c.Run(ctx, "news-ycombinator/hiring-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/hiring-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | news.ycombinator.com/item?id=... URL of the thread  |
| `limit` | number |  | Limit.  |
| `month` | string |  | YYYY-MM; resolves that month's thread Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |
| `query` | string |  | Keep posts whose text contains every word (case-insensitive)  |
| `cursor` | string |  | next_cursor from a previous page  |
| `thread_id` | number |  | HN item id of a Who is hiring? thread  |
| `remote_only` | boolean |  | Keep only posts whose header says remote  |

## Details

This API retrieves parsed job listings submitted as top-level comments in Hacker News "Ask HN: Who is hiring?" threads. Requests can target a specific thread using a month (YYYY-MM), thread ID, or URL, and fall back to the most recent thread by default. It also provides optional parameters to filter by text keywords or remote status and supports cursor-based pagination.

### Use cases

- Filter monthly Hacker News hiring threads for remote software positions.
- Search top-level job comments for specific technical skills, programming languages, or company names.
- Extract structured hiring details such as role titles, work arrangements, and external application links into a database.
- Track and notify users of new job listings posted in the active month's thread.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/hiring-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from a previous page |
| `limit` | number | No | Limit. |
| `month` | string | No | YYYY-MM; resolves that month's thread Pattern: ^[0-9]{4}-(0[1-9]/1[0-2])$. |
| `query` | string | No | Keep posts whose text contains every word (case-insensitive) |
| `remote_only` | boolean | No | Keep only posts whose header says remote |
| `thread_id` | number | No | HN item id of a Who is hiring? thread |
| `url` | string | No | news.ycombinator.com/item?id=... URL of the thread |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "deleted_posts": 0,
  "jobs": [
    {
      "author": "aradulescu",
      "company": "Tasig",
      "created_at": "2026-12-01T16:02:00.000Z",
      "created_at_i": 1796140920,
      "employment_types": [],
      "header": "Tasig | Founding engineer, as an owner | REMOTE (US; East Coast time preferred) | Starting when our first funding closes, likely 2027",
      "hn_url": "https://news.ycombinator.com/item?id=50716612",
      "html": "Tasig | Founding engineer, as an owner | REMOTE (US; East Coast time preferred) | Starting when our first funding closes, likely 2027<p>AI agent launching in...",
      "id": 50716612,
      "location": "REMOTE (US; East Coast time preferred)",
      "remote": true,
      "replies": 1,
      "role": "Founding engineer, as an owner",
      "salary": null,
      "text": "Tasig | Founding engineer, as an owner | REMOTE (US; East Coast time preferred) | Starting when our first funding closes, likely 2027\n\nAI agent launching in ...",
      "urls": [
        "https://tasig.ai"
      ],
      "visa_sponsorship": "no",
      "work_arrangements": [
        "remote"
      ]
    }
  ],
  "matched": 225,
  "next_cursor": "25",
  "observed_at_ms": 1798472882424,
  "offset": 0,
  "query": null,
  "remote_only": false,
  "source_url": "https://hn.algolia.com/api/v1/items/50716606",
  "thread": {
    "created_at": "2026-12-01T16:01:40.000Z",
    "hn_url": "https://news.ycombinator.com/item?id=50716606",
    "id": 50716606,
    "month": "2026-12",
    "title": "Ask HN: Who is hiring? (December 2026)"
  },
  "total_posts": 225
}
```

### Response fields

| Field | Meaning |
|---|---|
| `jobs[].company` | Parsed name of the hiring company mentioned in the post header. |
| `jobs[].role` | Parsed job title or position name, or null if not detected. |
| `jobs[].remote` | Boolean flag indicating whether the listing header identifies the role as remote. |
| `jobs[].work_arrangements` | List of work arrangement classifications extracted from the post, such as remote or onsite. |
| `jobs[].visa_sponsorship` | Parsed indication of visa sponsorship availability, or null if not specified. |
| `jobs[].urls` | Array of web links extracted directly from the post content. |
| `thread.month` | The target hiring thread's calendar month in YYYY-MM format. |
| `next_cursor` | Cursor string to pass into the cursor parameter to fetch the next page of results. |

### Notes

- To target an older thread, supply the `month` parameter as `YYYY-MM` or pass the numeric `thread_id`.
- Valid thread IDs and months can be looked up using the [news-ycombinator/hiring-threads](hiring-threads.md) API.
- Pagination is handled by setting `limit` and passing the returned `next_cursor` into subsequent requests.
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/hiring-jobs.json`](../../../catalog/models/news-ycombinator/hiring-jobs.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/hiring-jobs
