# PennBid public procurement portal List Past Opportunities API: pricing, parameters and code examples

`pennbid-bonfirehub/list-past-opportunities` · data API · PennBid public procurement portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennbid-public-procurement-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pennbid-bonfirehub%2Flist-past-opportunities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up closed PennBid solicitations by keyword, closing window or public-award flag, for example to find awarded projects of an agency; pass `project_id` to `get_opportunity` for the detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pennbid-bonfirehub%2Flist-past-opportunities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pennbid-bonfirehub%2Flist-past-opportunities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pennbid-bonfirehub/list-past-opportunities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pennbid-bonfirehub/list-past-opportunities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pennbid-bonfirehub/list-past-opportunities", {});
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
	result, err := c.Run(ctx, "pennbid-bonfirehub/list-past-opportunities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pennbid-bonfirehub/list-past-opportunities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive substring matched against the project name and the reference (awarding agency / county) text.  |
| `limit` | number |  | Page size applied locally (default 50).  |
| `offset` | number |  | Zero-based position in the filtered, sorted list; pass `next_offset` from the previous page.  |
| `awarded` | boolean |  | true keeps only projects with a public award (IsPublicAward), false only those without.  |
| `closed_to` | string |  | Keep opportunities that closed at or before this UTC instant. A date alone means the end of that day (23:59:59Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$.  |
| `status_id` | number |  | Keep only this Bonfire ProjectStatusID (3, 4 and 5 observed on past projects).  |
| `closed_from` | string |  | Keep opportunities that closed at or after this UTC instant. A date alone means the start of that day (00:00:00Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$.  |

## Details

This endpoint returns past and closed public procurement opportunities published on the PennBid portal dating back to late 2023. Requests require no mandatory parameters, but accept optional filters for search keywords, closing date ranges, award status, and pagination offsets. Results are sorted in descending order by closing date, followed by project ID.

### Use cases

- Identify closed procurement solicitations issued by a specific county or public agency.
- Find past projects that resulted in a public award using the awarded filter.
- Track historical bid closing patterns within a specified date window.
- Gather project IDs to fetch detailed procurement documentation and item breakdowns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pennbid-bonfirehub/list-past-opportunities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `awarded` | boolean | No | true keeps only projects with a public award (IsPublicAward), false only those without. |
| `closed_from` | string | No | Keep opportunities that closed at or after this UTC instant. A date alone means the start of that day (00:00:00Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$. |
| `closed_to` | string | No | Keep opportunities that closed at or before this UTC instant. A date alone means the end of that day (23:59:59Z). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)?$. |
| `limit` | number | No | Page size applied locally (default 50). |
| `offset` | number | No | Zero-based position in the filtered, sorted list; pass `next_offset` from the previous page. |
| `q` | string | No | Case-insensitive substring matched against the project name and the reference (awarding agency / county) text. |
| `status_id` | number | No | Keep only this Bonfire ProjectStatusID (3, 4 and 5 observed on past projects). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "items": [
    {
      "date_close": "2026-12-23T18:00:00Z",
      "department_id": "16715",
      "is_public_award": false,
      "name": "New ADA Ramp and Renovations to the Retaining Wall 2",
      "private_project_id": "038e50da0a583544a00fad72cdff9236",
      "project_id": "264721",
      "reference": "Danville Area Community Center, Montour County",
      "status_id": 3,
      "sub_status_id": 1,
      "url": "https://pennbid.bonfirehub.com/opportunities/264721",
      "visibility_id": 1
    }
  ],
  "limit": 50,
  "matched": 8426,
  "next_offset": 50,
  "observed_at_ms": 1798473547892,
  "offset": 0,
  "total": 8426
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].project_id` | Unique string identifier for the opportunity on PennBid. |
| `items[].name` | Title or scope description of the procurement solicitation. |
| `items[].reference` | Name of the issuing municipality, agency, or county. |
| `items[].date_close` | Submission deadline in ISO 8601 UTC format. |
| `items[].is_public_award` | True if an award decision has been made public, otherwise false. |
| `items[].url` | Direct link to the opportunity's web page on the Bonfire portal. |
| `items[].status_id` | Numeric project status code assigned by the portal (typically 3, 4, or 5 for past projects). |
| `matched` | Total number of closed opportunities matching the request parameters. |
| `next_offset` | Offset integer to supply in the subsequent request to fetch the next page of results. |

### Notes

- Date filters ('closed_from' and 'closed_to') accept full ISO 8601 UTC timestamps or bare dates formatted as 'YYYY-MM-DD', which expand to the start or end of the specified day.
- To retrieve comprehensive files, submission details, and vendor awards for an entry, pass 'items[].project_id' to [pennbid-bonfirehub/get-opportunity](get-opportunity.md).
- To view active solicitations that have not yet closed, use [pennbid-bonfirehub/list-open-opportunities](list-open-opportunities.md).
- Data comes from PennBid public procurement portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pennbid-bonfirehub/list-past-opportunities.json`](../../../catalog/models/pennbid-bonfirehub/list-past-opportunities.json) · Store page: https://www.sandbase.ai/model/pennbid-bonfirehub/list-past-opportunities
