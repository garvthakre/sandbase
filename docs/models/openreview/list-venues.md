# OpenReview Venue Directory API: pricing, parameters and code examples

`openreview/list-venues` · data API · OpenReview · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openreview.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openreview%2Flist-venues#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List OpenReview venue IDs and URLs across the catalog. Filter conferences and journals by substring queries, scope selectors, limits, and offsets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Flist-venues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Flist-venues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openreview/list-venues"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openreview/list-venues', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openreview/list-venues", {});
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
	result, err := c.Run(ctx, "openreview/list-venues", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openreview/list-venues` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Entries per page (default 100).  |
| `scope` | string |  | `active` (default): venues OpenReview lists as currently active; `all`: every venue group ever hosted.  |
| `filter` | string |  | Case-insensitive substring the venue id must contain, e.g. `ICLR.cc`, `2025`, `Workshop`.  |
| `offset` | number |  | Zero-based offset into the filtered list; pass the previous page's `next_offset` to continue.  |

## Details

Returns a paginated list of venue group identifiers and their OpenReview URLs from the active or complete venue catalog. Requests take optional substring filters, page offsets, limits, and scope selectors to refine the list of conferences and journals. The resulting venue IDs can be used to query specific submissions or venue profiles.

### Use cases

- Find valid venue IDs for conferences like ICLR or NeurIPS to query their papers.
- Retrieve the list of all currently active peer-review venues hosted on OpenReview.
- Search for specific annual iterations or workshops using year or organization substrings.
- Populate conference selection dropdowns or automated scraping target lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openreview/list-venues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filter` | string | No | Case-insensitive substring the venue id must contain, e.g. `ICLR.cc`, `2025`, `Workshop`. |
| `limit` | number | No | Entries per page (default 100). |
| `offset` | number | No | Zero-based offset into the filtered list; pass the previous page's `next_offset` to continue. |
| `scope` | string | No | `active` (default): venues OpenReview lists as currently active; `all`: every venue group ever hosted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "filter": null,
  "limit": 100,
  "next_offset": 100,
  "observed_at_ms": 1798441390391,
  "offset": 0,
  "scope": "active",
  "source_url": "https://api2.openreview.net/groups?id=active_venues",
  "total": 987,
  "venues": [
    {
      "id": "TMLR",
      "url": "https://openreview.net/group?id=TMLR"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of venue entries returned in the current page. |
| `filter` | The active substring filter applied to venue IDs, or null if unfiltered. |
| `limit` | The maximum number of venue records requested per page. |
| `next_offset` | The zero-based offset value to provide in the next request to fetch the subsequent page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds when the venue data was observed from the upstream service. |
| `offset` | The zero-based starting index for the current page of results. |
| `scope` | The venue scope queried, indicating either active venues ('active') or all historical venues ('all'). |
| `total` | The total number of venues matching the specified scope and filter. |
| `venues[].id` | The unique OpenReview group identifier for the venue, such as 'TMLR' or a conference path. |
| `venues[].url` | The direct HTTPS web URL to the venue's group page on OpenReview. |

### Notes

- Pagination uses zero-based `offset` and `limit` parameters; supply `next_offset` from the response as the `offset` for the next page.
- The `filter` parameter performs a case-insensitive substring match against the venue group ID.
- Venue IDs returned by this endpoint can be passed directly to [openreview/get-venue](get-venue.md) for metadata or [openreview/search-submissions](search-submissions.md) to locate papers.
- Data comes from OpenReview and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openreview/list-venues.json`](../../../catalog/models/openreview/list-venues.json) · Store page: https://www.sandbase.ai/model/openreview/list-venues
