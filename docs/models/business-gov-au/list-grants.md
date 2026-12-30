# Australian Government Business Portal List Grants API: pricing, parameters and code examples

`business-gov-au/list-grants` · data API · Australian Government Business Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-government-business-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=business-gov-au%2Flist-grants#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Australian federal, state, and territory business grants, rebates, and funding programs by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Flist-grants#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Flist-grants#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "business-gov-au/list-grants"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('business-gov-au/list-grants', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("business-gov-au/list-grants", {});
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
	result, err := c.Run(ctx, "business-gov-au/list-grants", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/business-gov-au/list-grants` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum grants to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive slug or title keyword filter (e.g. victorian, export, clean energy).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API returns a list of Australian federal, state, and territory business grants, rebates, and funding assistance programs. It accepts an optional case-insensitive text search parameter alongside limit and offset controls for pagination.

### Use cases

- Search for industry-specific funding opportunities, such as export or clean energy initiatives, using keyword queries.
- Populate a searchable directory of Australian business support programs and funding options.
- Monitor newly updated funding schemes by sorting or checking program modification dates.
- Collect program slugs to query detailed grant specifications and eligibility criteria using [business-gov-au/get-grant](get-grant.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/business-gov-au/list-grants" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum grants to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive slug or title keyword filter (e.g. victorian, export, clean energy). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "lastmod": "2026-08-14T06:37:31+10:00",
      "slug": "10000-gigs-the-victorian-gig-fund",
      "title": "10000 Gigs The Victorian Gig Fund",
      "url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://business.gov.au/sitemap.xml",
  "total": 574
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | Total number of grant records returned in the current page. |
| `items[]` | List of grant program summaries matching the search query. |
| `items[].lastmod` | ISO 8601 timestamp with timezone offset indicating when the grant entry was last updated. |
| `items[].slug` | Unique URL slug identifier for the grant program. |
| `items[].title` | Official title of the grant or support program. |
| `items[].url` | Direct URL to the grant page on business.gov.au. |
| `limit` | Maximum number of records returned for the page. |
| `offset` | Zero-based index of the first record returned. |
| `total` | Total count of grants available matching the query across all pages. |

### Notes

- Pagination uses a zero-based `offset` and a `limit` that defaults to 25 with a maximum of 100 items per request.
- The `query` parameter applies a case-insensitive keyword search against grant titles and slugs.
- To retrieve full details and eligibility criteria for a specific program, pass the `items[].slug` to [business-gov-au/get-grant](get-grant.md).
- Data comes from Australian Government Business Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/business-gov-au/list-grants.json`](../../../catalog/models/business-gov-au/list-grants.json) · Store page: https://www.sandbase.ai/model/business-gov-au/list-grants
