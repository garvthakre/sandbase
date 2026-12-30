# PennBid public procurement portal List Open Opportunities API: pricing, parameters and code examples

`pennbid-bonfirehub/list-open-opportunities` · data API · PennBid public procurement portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennbid-public-procurement-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pennbid-bonfirehub%2Flist-open-opportunities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find currently open bids/RFPs on PennBid by keyword (project name or awarding agency) or closing window, then pass `project_id` to `get_opportunity`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pennbid-bonfirehub%2Flist-open-opportunities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pennbid-bonfirehub%2Flist-open-opportunities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pennbid-bonfirehub/list-open-opportunities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pennbid-bonfirehub/list-open-opportunities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pennbid-bonfirehub/list-open-opportunities", {});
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
	result, err := c.Run(ctx, "pennbid-bonfirehub/list-open-opportunities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pennbid-bonfirehub/list-open-opportunities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive substring matched against the project name and the reference (awarding agency / county) text.  |
| `limit` | number |  | Page size applied locally (default 50).  |
| `offset` | number |  | Zero-based position in the filtered, sorted list; pass `next_offset` from the previous page.  |
| `closing_to` | string |  | Keep opportunities closing at or before this UTC instant. A date alone means the end of that day (23:59:59Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$.  |
| `closing_from` | string |  | Keep opportunities closing at or after this UTC instant. A date alone means the start of that day (00:00:00Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$.  |

## Details

This API returns a list of currently open public procurement opportunities and bids published on PennBid. It supports optional query parameters for text searches across titles and agencies, submission closing date windows, and pagination limits.

### Use cases

- Monitor upcoming Pennsylvania municipal contract deadlines across specific date ranges.
- Search for open public works bids matching specific keywords such as roofing or road repair.
- Filter active solicitations by awarding agency, authority, or county.
- Collect project IDs to retrieve detailed bid documents and requirements using the opportunity detail endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pennbid-bonfirehub/list-open-opportunities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `closing_from` | string | No | Keep opportunities closing at or after this UTC instant. A date alone means the start of that day (00:00:00Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$. |
| `closing_to` | string | No | Keep opportunities closing at or before this UTC instant. A date alone means the end of that day (23:59:59Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$. |
| `limit` | number | No | Page size applied locally (default 50). |
| `offset` | number | No | Zero-based position in the filtered, sorted list; pass `next_offset` from the previous page. |
| `q` | string | No | Case-insensitive substring matched against the project name and the reference (awarding agency / county) text. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "items": [
    {
      "date_close": "2026-12-28T16:00:00Z",
      "department_id": "15449",
      "name": "Coleman Court Roof Replacement Project",
      "private_project_id": "625c2fa9826000ba4268f7b803b3284a",
      "project_id": "264333",
      "reference": "Better Homes Inc. of Bucks County, PA",
      "status_id": 2,
      "sub_status_id": 1,
      "url": "https://pennbid.bonfirehub.com/opportunities/264333",
      "visibility_id": 1
    }
  ],
  "limit": 50,
  "matched": 146,
  "next_offset": 50,
  "observed_at_ms": 1798473546644,
  "offset": 0,
  "total": 146
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of opportunity records returned in the current response page. |
| `items[].project_id` | The public identifier for the opportunity, used to query details or construct the portal link. |
| `items[].name` | The title or description of the procurement project. |
| `items[].reference` | The issuing agency, municipality, or county reference for the bid. |
| `items[].date_close` | The bid submission deadline as an ISO 8601 UTC timestamp. |
| `items[].url` | The direct public web address to view the opportunity on the PennBid Bonfire portal. |
| `items[].department_id` | The internal PennBid department identifier associated with the procurement. |
| `matched` | The total number of opportunities matching the query and date filters. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of results. |
| `observed_at_ms` | The Unix millisecond timestamp recording when the data was retrieved. |

### Notes

- Date filters `closing_from` and `closing_to` accept UTC strings in YYYY-MM-DD or full ISO 8601 format (YYYY-MM-DDTHH:MM:SSZ).
- Pagination is controlled by `limit` (defaulting to 50) and `offset`, with `next_offset` indicating the position for the next page.
- Results are sorted by closing deadline in ascending order, followed by `project_id`.
- Use the `project_id` from the results to look up comprehensive details via [pennbid-bonfirehub/get-opportunity](get-opportunity.md).
- Data comes from PennBid public procurement portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pennbid-bonfirehub/list-open-opportunities.json`](../../../catalog/models/pennbid-bonfirehub/list-open-opportunities.json) · Store page: https://www.sandbase.ai/model/pennbid-bonfirehub/list-open-opportunities
