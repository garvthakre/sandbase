# US Department of Justice API List Blog Entries API: pricing, parameters and code examples

`justice/list-blog-entries` · data API · US Department of Justice API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-department-of-justice-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justice%2Flist-blog-entries#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving official DOJ blog posts (Justice Blog, FOIA Post, etc.) or filtering them by title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justice%2Flist-blog-entries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justice%2Flist-blog-entries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justice/list-blog-entries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justice/list-blog-entries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justice/list-blog-entries", {});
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
	result, err := c.Run(ctx, "justice/list-blog-entries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justice/list-blog-entries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page number (default 0).  |
| `sort` | string |  | Field to sort results by (default: date).  |
| `limit` | number |  | Results per page (pagesize, default 20, max 50).  |
| `title` | string |  | Optional title substring filter (parameters[title]).  |
| `direction` | string |  | Sort direction: DESC (newest first, default) or ASC.  |
| `continuation` | string |  | Opaque page cursor returned by a previous call.  |

## Details

This API retrieves official blog entries published across United States Department of Justice components, such as the Justice Blog and FOIA Post. It accepts optional filters for title keywords, sorting field, sort order, and pagination parameters. Responses include post metadata, full URLs, topic tags, and article excerpts.

### Use cases

- Monitoring announcements and policy updates on FOIA administration from the Office of Information Policy.
- Archiving monthly environmental crime summaries from the Environment and Natural Resources Division.
- Ingesting DOJ historical spotlights and leadership insights into legal research platforms.
- Alerting legal and compliance teams to new enforcement trends discussed across departmental blogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justice/list-blog-entries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor returned by a previous call. |
| `direction` | string | No | Sort direction: DESC (newest first, default) or ASC. |
| `limit` | number | No | Results per page (pagesize, default 20, max 50). |
| `page` | number | No | Zero-based page number (default 0). |
| `sort` | string | No | Field to sort results by (default: date). |
| `title` | string | No | Optional title substring filter (parameters[title]). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "1",
  "items": [
    {
      "body": "View All Environmental Crimes BulletinsThe Environmental Crimes Bulletin is a monthly publication produced by the Environmental Crimes Section.LeadershipJose...",
      "changed_at": "2026-12-17T17:34:17-05:00",
      "components": [
        "Energy and Natural Resources Division"
      ],
      "created_at": "2026-12-17T16:19:49-05:00",
      "published_epoch": 1797508800,
      "teaser": "This issue of the Bulletin includes cases involving refrigerant smuggling, wastewater discharges, dog fighting, animal killing, reptile smuggling, and more.",
      "title": "Environmental Crimes Bulletin – October 2026",
      "topics": [
        "Animal Welfare , Environment , Wildlife"
      ],
      "url": "https://www.justice.gov/enrd/blog/environmental-crimes-bulletin-october-2026",
      "uuid": "67e73f08-1c5d-46ac-8234-3ed698a16cd5"
    }
  ],
  "limit": 20,
  "page": 0,
  "source_url": "https://www.justice.gov/api/v1/blog_entries.json?pagesize=20&page=0&sort=date&direction=DESC",
  "total_count": 3347
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title` | The headline of the blog entry. |
| `items[].body` | The text content or excerpt of the blog entry. |
| `items[].created_at` | An ISO 8601 timestamp with timezone offset indicating when the entry was created. |
| `items[].published_epoch` | The publication date and time represented as a Unix epoch timestamp in seconds. |
| `items[].components[]` | The name of the DOJ division, section, or office that authored the post. |
| `items[].topics[]` | Subject matter categories assigned to the blog entry. |
| `items[].url` | The canonical URL pointing to the full article on justice.gov. |
| `continuation` | An opaque token representing the cursor for retrieving the subsequent page of results. |
| `total_count` | The total count of blog entries matching the query. |

### Notes

- Pagination can be controlled using zero-based `page` numbers or by passing the `continuation` string token received in the previous response.
- The `limit` parameter controls the page size, defaulting to 20 with a maximum value of 50 items per request.
- For official agency announcements and legal filings rather than blog posts, use [justice/list-press-releases](list-press-releases.md).
- Data comes from US Department of Justice API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justice/list-blog-entries.json`](../../../catalog/models/justice/list-blog-entries.json) · Store page: https://www.sandbase.ai/model/justice/list-blog-entries
