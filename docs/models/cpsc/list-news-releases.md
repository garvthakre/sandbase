# U.S. CPSC (cpsc.gov) List News Releases API: pricing, parameters and code examples

`cpsc/list-news-releases` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Flist-news-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find CPSC press releases, safety alerts, civil penalties and enforcement actions; pass a row's url to get_news_release.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Flist-news-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Flist-news-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/list-news-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/list-news-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/list-news-releases", {});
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
	result, err := c.Run(ctx, "cpsc/list-news-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/list-news-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `type` | string |  | Release type facet as the site names it.  |
| `year` | number |  | Year.  |
| `month` | string |  | Two-digit month, 01-12. Pattern: ^(0[1-9]\|1[0-2])$.  |
| `query` | string |  | Query.  |

## Details

This API retrieves paginated press releases, safety alerts, enforcement actions, and legal decisions published by the U.S. Consumer Product Safety Commission (CPSC). Results are returned in reverse chronological order at 10 items per page. Requests can optionally filter by keyword query, year, two-digit month, release type, and page index.

### Use cases

- Monitor newly published product safety warnings and seasonal consumer advisories.
- Track legal and enforcement actions, such as civil penalties or filed complaints.
- Archive historical CPSC communications by filtering across specific years and months.
- Retrieve release URLs to fetch full text and details using the [cpsc/get-news-release](get-news-release.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/list-news-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `month` | string | No | Two-digit month, 01-12. Pattern: ^(0[1-9]/1[0-2])$. |
| `page` | number | No | Page. |
| `query` | string | No | Query. |
| `type` | string | No | Release type facet as the site names it. |
| `year` | number | No | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "filters": {
    "month": null,
    "query": null,
    "type": null,
    "year": null
  },
  "last_page": 233,
  "next_page": 1,
  "observed_at_ms": 1798441374198,
  "page": 0,
  "releases": [
    {
      "date": "2026-12-03",
      "summary": "WASHINGTON, D.C. – As millions of Americans prepare to celebrate the holidays, the U.S. Consumer Product Safety Commission (CPSC) is reminding families that ...",
      "title": "Wrap Up the Holidays with Safety: CPSC Offers Shopping Tips for the Season",
      "url": "https://www.cpsc.gov/Newsroom/News-Releases/2027/Wrap-Up-the-Holidays-with-Safety-CPSC-Offers-Shopping-Tips-for-the-Season"
    }
  ],
  "source_url": "https://www.cpsc.gov/Newsroom/News-Releases?nnr_search=&month=all&year=all&nnr_type=All&page=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of release records returned on the current page. |
| `filters` | An object reflecting the filter parameters applied to the query. |
| `last_page` | The zero-indexed number of the final available page for the query. |
| `next_page` | The zero-indexed number of the subsequent page, or null if on the last page. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `page` | The current zero-indexed page number. |
| `releases[].date` | The publication date of the news release in YYYY-MM-DD format. |
| `releases[].summary` | An introductory snippet or lead paragraph of the release, when provided by the site. |
| `releases[].title` | The headline of the news release. |
| `releases[].url` | The full canonical URL pointing to the news release on cpsc.gov. |

### Notes

- Pagination is zero-indexed, starting at `page: 0`, and returns up to 10 releases per page.
- The `month` parameter requires a two-digit zero-padded string from `01` to `12`.
- To retrieve the complete article body and media assets, provide `releases[].url` to [cpsc/get-news-release](get-news-release.md).
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/list-news-releases.json`](../../../catalog/models/cpsc/list-news-releases.json) · Store page: https://www.sandbase.ai/model/cpsc/list-news-releases
