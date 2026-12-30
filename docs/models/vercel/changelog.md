# Vercel Changelog API: pricing, parameters and code examples

`vercel/changelog` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Fchangelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what Vercel shipped recently or find when a feature launched; read a full entry with `get_page` using `changelog/<slug>`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fchangelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fchangelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/changelog", {});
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
	result, err := c.Run(ctx, "vercel/changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in the title, e.g. `ai gateway`.  |
| `limit` | number |  | Results per call, 1 to 100. Defaults to 10.  |
| `since` | string |  | Only entries on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `until` | string |  | Only entries on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Skip this many matches; pass the previous `next_offset` (also the continuation).  |

## Details

Returns Vercel changelog entries sorted newest first, covering releases since 2020. It accepts optional text query terms to filter by title keywords as well as start and end date bounds. Results provide entry titles, slugs, publication dates, and web and markdown URLs.

### Use cases

- Track recent product releases and feature updates shipped by Vercel.
- Look up the launch date and announcement for a specific tool like AI Gateway.
- Filter changelog updates within a custom historical date range.
- Retrieve changelog slugs to fetch complete post markdown using [vercel/get-page](get-page.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per call, 1 to 100. Defaults to 10. |
| `offset` | number | No | Skip this many matches; pass the previous `next_offset` (also the continuation). |
| `q` | string | No | Words that must all appear in the title, e.g. `ai gateway`. |
| `since` | string | No | Only entries on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `until` | string | No | Only entries on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "entries": [
    {
      "date": "2026-12-26",
      "markdown_url": "https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway.md",
      "slug": "auto-routing-now-available-on-ai-gateway",
      "summary": "Auto Routing is now available in public beta on AI Gateway.",
      "title": "Auto Routing is now available on AI Gateway",
      "url": "https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway"
    }
  ],
  "listed_count": 1680,
  "next_offset": 10,
  "observed_at_ms": 1798475370175,
  "query": {
    "limit": 10,
    "offset": 0,
    "q": null,
    "since": null,
    "until": null
  },
  "source_url": "https://vercel.com/changelog/sitemap.md",
  "total_count": 1680
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of changelog entries returned in this response page. |
| `entries[].date` | Publication date formatted as YYYY-MM-DD. |
| `entries[].title` | Headline of the changelog entry. |
| `entries[].slug` | URL slug identifying the changelog entry. |
| `entries[].summary` | One-line description of the update, available for recent feed entries. |
| `entries[].url` | Public web URL of the changelog entry on Vercel's site. |
| `entries[].markdown_url` | Direct URL to the markdown source of the changelog entry. |
| `next_offset` | Offset value to pass in subsequent requests to fetch the next page of results. |
| `total_count` | Total number of changelog entries matching the query criteria. |

### Notes

- Paginates using `offset` and `limit` (between 1 and 100, default 10); pass `next_offset` to retrieve the next page.
- The `since` and `until` date filter parameters must match the `YYYY-MM-DD` format.
- The `q` parameter matches words that must all appear inside the entry's title.
- To read the complete text of an entry, pass `changelog/<slug>` to [vercel/get-page](get-page.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/changelog.json`](../../../catalog/models/vercel/changelog.json) · Store page: https://www.sandbase.ai/model/vercel/changelog
