# METR Research Updates API: pricing, parameters and code examples

`metr/list-feed` · data API · METR · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/metr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=metr%2Flist-feed#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring latest METR AI capability evaluations, time-horizon benchmarks, and threat research updates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=metr%2Flist-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=metr%2Flist-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "metr/list-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('metr/list-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("metr/list-feed", {});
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
	result, err := c.Run(ctx, "metr/list-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/metr/list-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of feed items to return (default 20).  |
| `query` | string |  | Optional case-insensitive substring filter on title or URL.  |

## Details

This API retrieves blog posts, benchmark reports, and safety updates from METR's RSS feed. It accepts optional parameters to limit the number of returned items and to filter results by title or URL keywords.

### Use cases

- Tracking new METR AI capability evaluations and time-horizon benchmark releases.
- Filtering METR publication history for specific model providers or research topics.
- Powering automated notifications and internal RSS reader integrations for AI safety research.
- Collecting article URLs to fetch complete report texts with [metr/get-article](get-article.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/metr/list-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of feed items to return (default 20). |
| `query` | string | No | Optional case-insensitive substring filter on title or URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "published_at": "Tue, 22 Dec 2026 00:00:00 -0800",
      "title": "Independent Assessment of Anthropic’s Agent Control and Monitoring Systems",
      "url": "https://metr.org/blog/2026-12-22-anthropic-control-assessment/"
    }
  ],
  "returned": 20,
  "total": 118,
  "url": "https://metr.org/feed.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of feed entries representing published posts, assessments, and reports. |
| `items[].published_at` | Publication date and time string formatted according to RFC 822. |
| `items[].title` | Headline or title of the published update. |
| `items[].url` | Canonical web URL linking to the full post on metr.org. |
| `returned` | Number of feed items included in the current response. |
| `total` | Total number of feed items available in the source feed matching the query. |
| `url` | Web address of the source RSS 2.0 feed. |

### Notes

- The `limit` parameter controls response size and defaults to 20 when omitted.
- The `query` parameter executes a case-insensitive substring match against both `title` and `url` fields.
- Individual article contents can be retrieved by passing an item's `url` to [metr/get-article](get-article.md).
- Data comes from METR and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/metr/list-feed.json`](../../../catalog/models/metr/list-feed.json) · Store page: https://www.sandbase.ai/model/metr/list-feed
