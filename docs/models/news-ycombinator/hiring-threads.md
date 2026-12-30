# Hacker News Hiring Threads API: pricing, parameters and code examples

`news-ycombinator/hiring-threads` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Fhiring-threads#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the thread id for a month, or list past hiring threads.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fhiring-threads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fhiring-threads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/hiring-threads"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/hiring-threads', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/hiring-threads", {});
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
	result, err := c.Run(ctx, "news-ycombinator/hiring-threads", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/hiring-threads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Thread kind (default who_is_hiring)  |
| `year` | number |  | Only threads whose title month falls in this year  |
| `limit` | number |  | Limit.  |
| `cursor` | string |  | next_cursor from a previous page  |

## Details

This API lists monthly Hacker News hiring threads posted by the 'whoishiring' account, ordered newest first from April 2011 to the present. You can request threads without parameters or filter results by thread kind, publication year, result limit, and a pagination cursor.

### Use cases

- Find the thread ID for a specific month to retrieve individual job postings.
- Retrieve historical thread IDs for monthly 'Who wants to be hired?' or freelancer discussions.
- Track hiring engagement trends over time by comparing comment counts and upvotes across years.
- Archive and index all monthly hiring discussions published in a selected calendar year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/hiring-threads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from a previous page |
| `kind` | string | No | Thread kind (default who_is_hiring) |
| `limit` | number | No | Limit. |
| `year` | number | No | Only threads whose title month falls in this year |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "kind": "who_is_hiring",
  "next_cursor": "12",
  "observed_at_ms": 1798472885285,
  "offset": 0,
  "source_url": "https://hn.algolia.com/api/v1/search_by_date?tags=story,author_whoishiring&hitsPerPage=1000&attributesToRetrieve=%5B%22title%22,%22author%22,%22created_at%22...",
  "threads": [
    {
      "created_at": "2026-12-01T16:01:40Z",
      "created_at_i": 1796140900,
      "hn_url": "https://news.ycombinator.com/item?id=50716606",
      "id": 50716606,
      "kind": "who_is_hiring",
      "month": "2026-12",
      "num_comments": 397,
      "points": 246,
      "title": "Ask HN: Who is hiring? (December 2026)"
    }
  ],
  "total": 186,
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `threads[].id` | The unique numeric Hacker News item ID of the thread. |
| `threads[].title` | The title of the thread, including the category and month. |
| `threads[].month` | The calendar month of the thread formatted as YYYY-MM. |
| `threads[].created_at` | The creation date and time of the thread in ISO 8601 UTC format. |
| `threads[].num_comments` | The total number of comments posted to the thread. |
| `threads[].points` | The current upvote score of the thread. |
| `threads[].hn_url` | The direct web URL to the thread on news.ycombinator.com. |
| `next_cursor` | The cursor string to pass into the cursor parameter to retrieve the next page of results, or null when at the end. |
| `total` | The total number of threads matching the given filter criteria across all pages. |

### Notes

- To fetch individual job listings contained in a thread, pass the thread's numeric ID to [news-ycombinator/hiring-jobs](hiring-jobs.md).
- Pagination is offset-based; supply the string from `next_cursor` into the `cursor` parameter to request the subsequent page.
- The `kind` parameter defaults to `who_is_hiring`; change it to retrieve job seeker or freelancer threads.
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/hiring-threads.json`](../../../catalog/models/news-ycombinator/hiring-threads.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/hiring-threads
