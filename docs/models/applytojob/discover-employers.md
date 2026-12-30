# JazzHR job boards (applytojob.com) Discover Employers API: pricing, parameters and code examples

`applytojob/discover-employers` · data API · JazzHR job boards (applytojob.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jazzhr-job-boards-applytojob-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=applytojob%2Fdiscover-employers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you do not know an employer's subdomain, or want employers hiring for a title across the whole platform.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fdiscover-employers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fdiscover-employers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "applytojob/discover-employers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('applytojob/discover-employers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("applytojob/discover-employers", {});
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
	result, err := c.Run(ctx, "applytojob/discover-employers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/applytojob/discover-employers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive filter applied by this program: an employer matches when its subdomain contains q (spaces and hyphens ignored) or one of its posting title slugs contains q (hyphens read as spaces, e.g. 'dental…  |
| `page` | number |  | 1-based page over the matched employers of this shard; pass next_page back here.  |
| `shard` | number |  | Sitemap shard index; robots.txt names 0-4 and an index past the end is not_found.  |
| `per_page` | number |  | Employers per page.  |

## Details

This API discovers employers hosting public job boards on JazzHR and lists their postings partitioned by sitemap shards. It accepts a shard index, pagination options, and an optional text query to filter by company subdomain or job title slug. The returned data provides employer board links, posting counts, and sample job identifiers.

### Use cases

- Find unknown employer subdomains hosting public JazzHR job boards.
- Identify companies currently hiring for specific roles across the platform by matching job title slugs.
- Enumerate all active JazzHR employers by paginating through each shard.
- Collect employer board URLs and job IDs to feed downstream board scraping or job detail endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/applytojob/discover-employers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page over the matched employers of this shard; pass next_page back here. |
| `per_page` | number | No | Employers per page. |
| `q` | string | No | Case-insensitive filter applied by this program: an employer matches when its subdomain contains q (spaces and hyphens ignored) or one of its posting title slugs contains q (hyphens read as spaces, e.g. 'dental hygienist'). |
| `shard` | number | No | Sitemap shard index; robots.txt names 0-4 and an index past the end is not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "employer_count": 4315,
  "items": [
    {
      "board_url": "https://easeinc.applytojob.com/apply/",
      "employer": "easeinc",
      "jobs_in_shard": 1,
      "lastmod": "2026-12-28T00:00:00+00:00",
      "matched_jobs": 1,
      "sample_jobs": [
        {
          "job_id": "vMHpWDZa3l",
          "slug": "Account-Executive",
          "title": "Account Executive",
          "url": "https://easeinc.applytojob.com/apply/vMHpWDZa3l/Account-Executive"
        }
      ]
    }
  ],
  "matched": 4315,
  "next_page": 2,
  "next_shard": 1,
  "observed_at_ms": 1798436694318,
  "page": 1,
  "per_page": 50,
  "query": null,
  "shard": 0,
  "skipped_urls": 0,
  "source": "applytojob.com",
  "source_url": "https://app.jazz.co/feeds/google/xml/0",
  "total_pages": 87,
  "url_count": 20998
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].employer` | The employer subdomain on applytojob.com. |
| `items[].board_url` | The absolute URL to the employer's public career board. |
| `items[].jobs_in_shard` | The count of postings for this employer present in the current shard. |
| `items[].lastmod` | The ISO 8601 timestamp indicating when the employer's listings in this shard were last modified. |
| `items[].sample_jobs[].job_id` | The unique identifier string for the individual job posting. |
| `items[].sample_jobs[].title` | The parsed title of the job listing derived from its URL slug. |
| `next_page` | The 1-based index of the next page within the current shard, or null if on the last page. |
| `next_shard` | The integer index of the next sitemap shard to query once page traversal is complete. |
| `shard` | The current sitemap shard index being read, matching indices 0 through 4. |

### Notes

- Pagination within a shard uses the 1-based page parameter with per_page controlling result batch size, advancing via next_page until null.
- To read all platform data, start at shard 0, cycle through pages, and increment shard using next_shard until the endpoint returns a not_found error.
- Job counts in jobs_in_shard reflect only postings found in the requested shard; use [applytojob/list-jobs](list-jobs.md) with items[].employer to retrieve an employer's full catalog.
- Extracted sample_jobs[].job_id values can be passed directly to [applytojob/get-job](get-job.md) for complete posting details.
- Data comes from JazzHR job boards (applytojob.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/applytojob/discover-employers.json`](../../../catalog/models/applytojob/discover-employers.json) · Store page: https://www.sandbase.ai/model/applytojob/discover-employers
