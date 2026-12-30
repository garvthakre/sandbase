# Federal Reserve Board Press Releases API: pricing, parameters and code examples

`federalreserve/press-releases` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Fpress-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find recent Federal Reserve Board announcements (FOMC statements, enforcement actions, banking orders, regulatory policy) and the slug to pass to `press_release`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fpress-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fpress-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/press-releases", {});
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
	result, err := c.Run(ctx, "federalreserve/press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Earliest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `type` | string |  | Exact press-release type as the site names it.  |
| `limit` | number |  | Rows per page, 1-100 (default 25).  |
| `query` | string |  | Case-insensitive substring matched against the title (and, for speeches, speaker and location).  |
| `offset` | number |  | Rows to skip; pass the previous page's `next_offset` to continue.  |

## Details

This API returns Federal Reserve Board press releases published since 2006, ordered from newest to oldest. Each record includes the release date, publication time, title, category type, URL, and unique slug. Users can query the listing without required parameters or filter by category type, date range, and title keywords.

### Use cases

- Monitor announcements for FOMC monetary policy statements and rate decisions.
- Track enforcement actions and terminations involving specific financial institutions.
- Retrieve release slugs to fetch full document text via the press-release endpoint.
- Filter historical regulatory announcements by keyword and release type.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Earliest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page, 1-100 (default 25). |
| `offset` | number | No | Rows to skip; pass the previous page's `next_offset` to continue. |
| `query` | string | No | Case-insensitive substring matched against the title (and, for speeches, speaker and location). |
| `to` | string | No | Latest date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `type` | string | No | Exact press-release type as the site names it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "2026-12-21",
      "external": false,
      "slug": "bcreg20261221a",
      "time": "4:00 PM",
      "title": "Federal Reserve Board announces that its additional capital requirement for the largest and most complex banks will be maintained at 2026 levels through Dece...",
      "type": "Banking and Consumer Regulatory Policy",
      "type_2": null,
      "url": "https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261221a.htm"
    }
  ],
  "last_update": "December 21, 2026",
  "limit": 25,
  "next_offset": 25,
  "observed_at_ms": 1798474861966,
  "offset": 0,
  "source_url": "https://www.federalreserve.gov/json/ne-press.json",
  "total_matches": 4673,
  "type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].date` | The publication date of the press release formatted as YYYY-MM-DD. |
| `items[].time` | The publication time of the press release, including AM or PM designation. |
| `items[].slug` | The unique identifier string used to look up the full press release. |
| `items[].title` | The headline of the press release. |
| `items[].type` | The primary category assigned to the release, such as 'Enforcement Actions' or 'Banking and Consumer Regulatory Policy'. |
| `items[].url` | The direct web URL to the published release on the Federal Reserve website. |
| `total_matches` | The total number of press releases matching the specified query filters. |
| `next_offset` | The offset integer to pass into the next request to retrieve the following page of results. |

### Notes

- Paginate through results by passing the value of `next_offset` into the `offset` parameter of the next request.
- Date filters for `from` and `to` must use the `YYYY-MM-DD` format.
- Use the returned `items[].slug` with [federalreserve/press-release](press-release.md) to retrieve the complete press release text.
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/press-releases.json`](../../../catalog/models/federalreserve/press-releases.json) · Store page: https://www.sandbase.ai/model/federalreserve/press-releases
