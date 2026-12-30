# South Carolina General Assembly List Members API: pricing, parameters and code examples

`scstatehouse/list-members` · data API · South Carolina General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/south-carolina-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scstatehouse%2Flist-members#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding South Carolina State Senators or House Representatives by name, party, or district number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Flist-members#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Flist-members#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scstatehouse/list-members"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scstatehouse/list-members', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scstatehouse/list-members", {});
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
	result, err := c.Run(ctx, "scstatehouse/list-members", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scstatehouse/list-members` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum legislators to return (default 50).  |
| `party` | string |  | Optional party code filter (e.g. 'R' or 'D').  |
| `query` | string |  | Optional case-insensitive filter on member name, city, or occupation.  |
| `chamber` | string |  | Legislative chamber ('house' or 'senate', default 'senate').  |
| `district` | string |  | Optional district number filter (e.g. '44').  |

## Details

Returns a list of legislators in the South Carolina General Assembly, including their chamber, district number, party affiliation, contact information, and profession. It defaults to querying the Senate, but accepts optional parameters to target the House, limit result counts, or filter by district, party, and search keywords.

### Use cases

- Looking up contact information and email addresses for South Carolina state legislators.
- Filtering representatives or senators by their district number to map constituents to lawmakers.
- Generating lists of lawmakers partitioned by political party within a specific chamber.
- Searching for members across chambers by profession, hometown, or name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scstatehouse/list-members" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chamber` | string | No | Legislative chamber ('house' or 'senate', default 'senate'). |
| `district` | string | No | Optional district number filter (e.g. '44'). |
| `limit` | number | No | Maximum legislators to return (default 50). |
| `party` | string | No | Optional party code filter (e.g. 'R' or 'D'). |
| `query` | string | No | Optional case-insensitive filter on member name, city, or occupation. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chamber": "senate",
  "items": [
    {
      "chamber": "S",
      "columbia_phone": null,
      "district": "44",
      "email": "BrianAdams@scsenate.gov",
      "home_city": null,
      "name": "Brian Adams",
      "occupation": "Retired Police Officer/Co-owner, Tri-County Appraisals",
      "office_name": null,
      "party": "R",
      "sponsor_code": "2272727",
      "title": "Senator"
    }
  ],
  "returned": 46,
  "total": 46,
  "url": "https://rest.scstatehouse.gov/senate/bios"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chamber` | The legislative chamber queried for the results, such as 'senate' or 'house'. |
| `returned` | The total number of member records returned in the current response. |
| `total` | The total number of legislators matching the query criteria. |
| `items[].chamber` | A single-letter code representing the member's chamber, such as 'S' for Senate. |
| `items[].district` | The legislative district number represented by the member as a string. |
| `items[].email` | The official legislative email address of the member. |
| `items[].name` | The full name of the legislator. |
| `items[].party` | The single-letter political party code of the member, such as 'R' or 'D'. |
| `items[].sponsor_code` | The numeric identifier string assigned to the legislator for bill sponsorship tracking. |
| `items[].title` | The official title of the member, such as 'Senator' or 'President'. |

### Notes

- The `chamber` parameter accepts either 'house' or 'senate' and defaults to 'senate' if omitted.
- Use the `limit` parameter to adjust the number of returned records, which defaults to 50.
- The `query` parameter performs a case-insensitive search across member names, cities, and occupations.
- To track legislation introduced by these members, use the member's details alongside [scstatehouse/get-bill](get-bill.md).
- Data comes from South Carolina General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scstatehouse/list-members.json`](../../../catalog/models/scstatehouse/list-members.json) · Store page: https://www.sandbase.ai/model/scstatehouse/list-members
