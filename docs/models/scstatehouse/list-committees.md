# South Carolina General Assembly List Committees API: pricing, parameters and code examples

`scstatehouse/list-committees` · data API · South Carolina General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/south-carolina-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scstatehouse%2Flist-committees#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding South Carolina General Assembly committees, jurisdictions, and contact details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Flist-committees#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Flist-committees#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scstatehouse/list-committees"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scstatehouse/list-committees', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scstatehouse/list-committees", {});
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
	result, err := c.Run(ctx, "scstatehouse/list-committees", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scstatehouse/list-committees` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum committees to return (default 50).  |
| `query` | string |  | Optional case-insensitive filter on committee name or duties.  |
| `chamber` | string |  | Legislative chamber ('house' or 'senate', default 'house').  |

## Details

This API returns a list of standing committees in the South Carolina General Assembly, including office room numbers, phone numbers, policy duties, and official webpage links. Users can filter results by legislative chamber, apply a text query across names and duties, or set a result limit. If no chamber is specified, it defaults to the House of Representatives.

### Use cases

- Locate contact details and office room numbers for legislative committee offices.
- Identify which committee oversees specific policy topics by searching keyword duties.
- Link committee web pages to internal legislative tracking tools and civic portals.
- Cross-reference committee assignments with lawmakers fetched from [scstatehouse/list-members](list-members.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scstatehouse/list-committees" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chamber` | string | No | Legislative chamber ('house' or 'senate', default 'house'). |
| `limit` | number | No | Maximum committees to return (default 50). |
| `query` | string | No | Optional case-insensitive filter on committee name or duties. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chamber": "house",
  "items": [
    {
      "chamber": "H",
      "duties": "Fish, Game, Forestry, State Parks, Rural Development & Environmental Affairs",
      "name": "Agriculture, Natural Resources & Environmental Affairs",
      "room_number": "411",
      "sponsor_code": "2000000050",
      "telephone": "(803) 734-3022",
      "url": "https://www.scstatehouse.gov/CommitteeInfo/HouseAgriculture"
    }
  ],
  "returned": 13,
  "total": 13,
  "url": "https://rest.scstatehouse.gov/house/committees"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chamber` | The legislative chamber specified for the search, such as "house" or "senate". |
| `items[].name` | The official name of the legislative committee. |
| `items[].chamber` | The single-character chamber abbreviation, such as "H" for House. |
| `items[].duties` | Comma-separated policy subjects and jurisdictions covered by the committee, or null if unspecified. |
| `items[].room_number` | The office or hearing room number assigned to the committee in the state capitol complex. |
| `items[].telephone` | The office telephone number formatted as (XXX) XXX-XXXX. |
| `items[].sponsor_code` | The unique numeric identifier used to assign bill sponsorship to the committee. |
| `items[].url` | The direct URL to the committee's informational page on scstatehouse.gov. |
| `returned` | The number of committee records returned in the current response. |
| `total` | The total count of committees matching the chamber and query criteria. |

### Notes

- The `chamber` parameter accepts only 'house' or 'senate' and defaults to 'house' if omitted.
- The `query` parameter performs a case-insensitive search matching against both the `name` and `duties` fields.
- The maximum number of records returned defaults to 50, which can be adjusted with the `limit` parameter.
- To look up the legislative history or committee referrals for specific proposals, use [scstatehouse/get-bill](get-bill.md).
- Data comes from South Carolina General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scstatehouse/list-committees.json`](../../../catalog/models/scstatehouse/list-committees.json) · Store page: https://www.sandbase.ai/model/scstatehouse/list-committees
