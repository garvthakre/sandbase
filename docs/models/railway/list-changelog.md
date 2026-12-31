# Railway Changelog History API: pricing, parameters and code examples

`railway/list-changelog` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Flist-changelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find when a Railway feature shipped or what changed in a given week.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/list-changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/list-changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/list-changelog", {});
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
	result, err := c.Run(ctx, "railway/list-changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/list-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in the entry title, e.g. `postgres`.  |
| `limit` | number |  | Maximum records, 1-400. Defaults to 50.  |
| `since` | string |  | Earliest date, YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `until` | string |  | Latest date, YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `offset` | number |  | Records to skip; pass the previous call's continuation. Defaults to 0.  |

## Details

This API returns an index of weekly Railway product changelog entries ordered from newest to oldest. It accepts optional filters for title keywords and date ranges, along with standard pagination parameters.

### Use cases

- Identify when a specific platform feature or database update was released by searching entry titles.
- List all product updates published during a specific month or year.
- Collect changelog slugs to fetch complete release markdown using [railway/get-changelog-entry](get-changelog-entry.md).
- Track weekly development progress and changes for internal release digests.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/list-changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum records, 1-400. Defaults to 50. |
| `offset` | number | No | Records to skip; pass the previous call's continuation. Defaults to 0. |
| `q` | string | No | Text to match in the entry title, e.g. `postgres`. |
| `since` | string | No | Earliest date, YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `until` | string | No | Latest date, YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "entries": [
    {
      "date": "2026-12-25",
      "markdown_url": "https://railway.com/changelog/2026-12-25-2026-in-review.md",
      "slug": "2026-12-25-2026-in-review",
      "title": "2026 in review, things to try over the break, happy holidays",
      "url": "https://railway.com/changelog/2026-12-25-2026-in-review"
    }
  ],
  "observed_at_ms": 1798475318503,
  "offset": 0,
  "source_url": "https://railway.com/changelog.md",
  "total": 322
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of changelog entries returned in this response page. |
| `entries[]` | List of weekly changelog summaries matching the query. |
| `entries[].date` | Publication date of the entry in YYYY-MM-DD format. |
| `entries[].slug` | Unique URL-safe identifier for the changelog entry. |
| `entries[].title` | Headline summarizing the key features and changes in the release. |
| `entries[].url` | Public web URL for the changelog entry on the Railway website. |
| `entries[].markdown_url` | Direct URL to the raw Markdown file for the entry. |
| `offset` | Number of records skipped before returning this page. |
| `total` | Total number of changelog entries matching the request filters. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the source changelog was processed. |

### Notes

- Date filters `since` and `until` require inclusive `YYYY-MM-DD` format strings.
- Pagination is handled via `limit` (integer between 1 and 400, default 50) and `offset` (default 0).
- Use the `slug` field from any entry to fetch its full text using [railway/get-changelog-entry](get-changelog-entry.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/list-changelog.json`](../../../catalog/models/railway/list-changelog.json) · Store page: https://www.sandbase.ai/model/railway/list-changelog
