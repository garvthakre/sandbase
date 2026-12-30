# UK Health and Safety Executive List Press Releases API: pricing, parameters and code examples

`hse-gov-uk/list-press-releases` · data API · UK Health and Safety Executive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-health-and-safety-executive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hse-gov-uk%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring UK workplace safety prosecutions, enforcement announcements, and HSE media releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hse-gov-uk/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hse-gov-uk/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hse-gov-uk/list-press-releases", {});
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
	result, err := c.Run(ctx, "hse-gov-uk/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hse-gov-uk/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (default 1).  |
| `limit` | number |  | Maximum press releases to return per page (default 10).  |
| `query` | string |  | Optional keyword search query.  |

## Details

This API lists and searches official press releases and prosecution news published by the UK Health and Safety Executive (HSE). It accepts optional parameters for keyword queries, pagination page number, and results per page limit. The response returns an array of press release summaries including titles, publication timestamps, excerpts, and URLs.

### Use cases

- Tracking workplace safety prosecution outcomes and regulatory fines issued against UK employers.
- Searching historical and recent HSE investigation announcements by company name or industry keywords.
- Feeding UK occupational safety news into internal compliance and risk management dashboards.
- Retrieving press release IDs to fetch full article details using [hse-gov-uk/get-press-release](get-press-release.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hse-gov-uk/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum press releases to return per page (default 10). |
| `page` | number | No | 1-based results page (default 1). |
| `query` | string | No | Optional keyword search query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "excerpt": "Wayne Tideswell, 62, fell approximately 13 feet through defective grate into empty storage tank Despite his injuries he managed to raise alarm using his smar...",
      "id": 8963,
      "published_at": "2026-12-23T13:32:49",
      "slug": "united-utilities-fined-600000-after-man-fell-into-storage-tank-and-raised-alarm-with-smart-watch",
      "title": "United Utilities fined £600,000 after man fell into storage tank and raised alarm with smart watch",
      "url": "https://press.hse.gov.uk/2026/12/23/united-utilities-fined-600000-after-man-fell-into-storage-tank-and-raised-alarm-with-smart-watch/"
    }
  ],
  "page": 1,
  "returned": 10,
  "url": "https://press.hse.gov.uk/wp-json/wp/v2/posts?per_page=10&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of press release records matching the request parameters. |
| `items[].id` | Unique integer identifier for the press release post. |
| `items[].title` | Headline of the press release. |
| `items[].excerpt` | Short text summary or opening snippet of the press release. |
| `items[].published_at` | Publication date and time formatted as an ISO 8601 string without a timezone offset. |
| `items[].slug` | URL-friendly string identifier derived from the title. |
| `items[].url` | Full web address to the published press release on press.hse.gov.uk. |
| `page` | Current 1-based page number of the returned results. |
| `returned` | Total number of press release items returned in this response page. |
| `url` | Upstream query URL constructed to retrieve this set of results. |

### Notes

- Pagination is 1-based using the `page` parameter, with `limit` defaulting to 10 items per page.
- The `query` parameter performs a text search across HSE press releases.
- To retrieve the full article body for a specific post, pass `items[].id` or `items[].slug` to [hse-gov-uk/get-press-release](get-press-release.md).
- Data comes from UK Health and Safety Executive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hse-gov-uk/list-press-releases.json`](../../../catalog/models/hse-gov-uk/list-press-releases.json) · Store page: https://www.sandbase.ai/model/hse-gov-uk/list-press-releases
