# Federal Trade Commission List Press Releases API: pricing, parameters and code examples

`ftc/list-press-releases` · data API · Federal Trade Commission · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-trade-commission.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ftc%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking Federal Trade Commission enforcement actions, antitrust cases, consumer protection settlements, and press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ftc%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ftc%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ftc/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ftc/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ftc/list-press-releases", {});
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
	result, err := c.Run(ctx, "ftc/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ftc/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items per page (default 20, max 100).  |
| `query` | string |  | Optional substring filter on title or summary.  |
| `topic` | string |  | Press release feed topic (default all).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `continuation` | string |  | Opaque pagination token from a previous response.  |

## Details

This API retrieves recent press releases and enforcement announcements published across Federal Trade Commission (FTC) feeds. It accepts optional parameters for text querying, topic filtering, pagination limits, and result offsets. All request parameters are optional, and an empty request returns the latest releases across all topics.

### Use cases

- Monitor newly filed antitrust enforcement actions and merger challenge announcements.
- Track settlements and regulatory penalties related to consumer privacy and data security violations.
- Incorporate official FTC announcements into internal compliance alert systems.
- Search historical press releases for specific company names or legal statutes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ftc/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque pagination token from a previous response. |
| `limit` | number | No | Maximum items per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Optional substring filter on title or summary. |
| `topic` | string | No | Press release feed topic (default all). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "Press Release Feed",
  "items": [
    {
      "author": "ndrayton",
      "guid": "340482",
      "published_at": "Tue, 22 Dec 2026 07:00:00 -0500",
      "summary": "Collection and use of persistent identifiers may violate the FTC’s COPPA Rule The Federal Trade Commission sent letters to four operators of apps and website...",
      "title": "FTC Warns Four Companies About Compliance with Children’s Privacy Law",
      "url": "https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-warns-four-companies-about-compliance-childrens-privacy-law"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://www.ftc.gov/feeds/press-release.xml",
  "topic": "all",
  "total": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | Name of the source press release feed. |
| `items[].author` | Username or identifier of the FTC staff member who published the announcement. |
| `items[].guid` | Unique numeric identifier string for the press release item. |
| `items[].published_at` | Publication date and time formatted as an RFC 2822 timestamp with timezone offset. |
| `items[].title` | Headline of the press release. |
| `items[].summary` | Brief summary or opening excerpt of the press release text. |
| `items[].url` | Direct link to the complete press release on the official FTC website. |
| `source_url` | URL of the originating FTC RSS feed. |
| `total` | Total count of matching items available in the feed. |

### Notes

- Pagination is supported through offset-based parameters (`offset`, `limit` up to 100, default 20) as well as an opaque `continuation` token.
- The `query` parameter performs a substring search across the `title` and `summary` fields.
- For non-enforcement articles and consumer guidance, query [ftc/list-blog-posts](list-blog-posts.md).
- Data comes from Federal Trade Commission and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ftc/list-press-releases.json`](../../../catalog/models/ftc/list-press-releases.json) · Store page: https://www.sandbase.ai/model/ftc/list-press-releases
