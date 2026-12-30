# U.S. National Science Foundation Source Status API: pricing, parameters and code examples

`nsf/source-status` · data API · U.S. National Science Foundation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-national-science-foundation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nsf%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a full awards_list or opportunities_list crawl, to see whether the publication moved.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nsf/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nsf/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nsf/source-status", {});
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
	result, err := c.Run(ctx, "nsf/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nsf/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `month` | string |  | Award-date month segment, YYYY-MM (the API's dateStart/dateEnd span that month). Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |
| `include_opportunity_hash` | boolean |  | Also fetch every sitemap page and hash the opportunity landing set (8 x ~400 KB). Default false.  |

## Details

This endpoint returns current publication timestamps and sitemap status for NSF funding opportunities, as well as award counts for a selected calendar month. It requires no parameters by default, but accepts an optional award month string and a boolean flag to compute a full content hash across opportunity sitemaps.

### Use cases

- Check whether funding opportunity listings have changed before triggering a comprehensive crawl.
- Verify whether new awards were logged for a specific calendar month without pulling all individual records.
- Monitor upstream sitemap modification timestamps to detect publication schedule changes.
- Generate a SHA-256 verification hash across all current opportunity landing URLs to validate local mirror freshness.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nsf/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_opportunity_hash` | boolean | No | Also fetch every sitemap page and hash the opportunity landing set (8 x ~400 KB). Default false. |
| `month` | string | No | Award-date month segment, YYYY-MM (the API's dateStart/dateEnd span that month). Pattern: ^[0-9]{4}-(0[1-9]/1[0-2])$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "awards": null,
  "opportunities": {
    "changes_supported": false,
    "content_hash": null,
    "content_hash_scope": "sha256 of the sorted `url\\tlastmod\\n` lines of the opportunity landing URLs",
    "landing_sitemap_pages": null,
    "publication_id": "opportunities-sitemap@2026-12-27T12:30:06-05:00",
    "published_at": "2026-12-27T12:30:06-05:00",
    "record_count": null,
    "sitemap_index_url": "https://www.nsf.gov/sitemap.xml",
    "sitemap_pages": [
      {
        "lastmod": "2026-12-27T12:30:06-05:00",
        "url": "https://www.nsf.gov/sitemap.xml?page=1"
      }
    ]
  },
  "retrieved_at": "2026-12-28T15:58:25Z",
  "upstream_requests": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `awards` | Award metrics for the requested month segment, or null if no month parameter was supplied. |
| `opportunities.publication_id` | Identifier combining the opportunity sitemap name and its publication timestamp. |
| `opportunities.published_at` | ISO 8601 timestamp with timezone offset indicating when the opportunity sitemap was last published. |
| `opportunities.sitemap_index_url` | Direct URL to the main NSF sitemap index XML file. |
| `opportunities.sitemap_pages[].url` | Direct URL of an individual partitioned sitemap XML page. |
| `opportunities.sitemap_pages[].lastmod` | ISO 8601 timestamp with timezone offset recording the last modified date of the specific sitemap page. |
| `opportunities.content_hash` | SHA-256 digest of sorted opportunity URLs and modification dates, or null if include_opportunity_hash is false. |
| `retrieved_at` | ISO 8601 UTC timestamp indicating when the status check was generated. |
| `upstream_requests` | Total count of external HTTP requests made to upstream NSF services to satisfy this request. |

### Notes

- Pass `month` in `YYYY-MM` format to return award totals for that month; if omitted, `awards` remains null.
- Setting `include_opportunity_hash` to true fetches all linked sitemap pages (~3.2 MB total) to compute the SHA-256 hash, increasing response latency and upstream requests.
- Run this check prior to executing high-volume crawls via [nsf/opportunities-list](opportunities-list.md) or [nsf/awards-list](awards-list.md).
- Data comes from U.S. National Science Foundation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nsf/source-status.json`](../../../catalog/models/nsf/source-status.json) · Store page: https://www.sandbase.ai/model/nsf/source-status
