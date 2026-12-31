# Pennsylvania General Assembly Member Directory API: pricing, parameters and code examples

`palegis-us/list-members` · data API · Pennsylvania General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennsylvania-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=palegis-us%2Flist-members#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Pennsylvania State Senators or Representatives by name, party, or district.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Flist-members#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Flist-members#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "palegis-us/list-members"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('palegis-us/list-members', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("palegis-us/list-members", {});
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
	result, err := c.Run(ctx, "palegis-us/list-members", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/palegis-us/list-members` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum members to return (default 50).  |
| `party` | string |  | Optional party filter (e.g. 'Democrat', 'Republican', 'D', 'R').  |
| `query` | string |  | Optional case-insensitive filter on legislator name.  |
| `chamber` | string |  | Legislative chamber ('senate' or 'house', default 'senate').  |
| `district` | string |  | Optional district number filter (e.g. '6').  |

## Details

Returns a list of current members of the Pennsylvania General Assembly, including their legislative district, party affiliation, and biography page URL. It defaults to listing Senate members, but can be filtered by chamber, district number, political party, or legislator name.

### Use cases

- Identify the current state representative or senator for a specific legislative district number.
- Filter Pennsylvania legislators by political party to analyze chamber composition.
- Search for a lawmaker by name to retrieve their official legislative profile and biography link.
- Populate constituent advocacy tools with active Pennsylvania General Assembly rosters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/palegis-us/list-members" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chamber` | string | No | Legislative chamber ('senate' or 'house', default 'senate'). |
| `district` | string | No | Optional district number filter (e.g. '6'). |
| `limit` | number | No | Maximum members to return (default 50). |
| `party` | string | No | Optional party filter (e.g. 'Democrat', 'Republican', 'D', 'R'). |
| `query` | string | No | Optional case-insensitive filter on legislator name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chamber": "senate",
  "items": [
    {
      "chamber": "senate",
      "district": "29",
      "name": "David G. Argall",
      "party": "Republican",
      "url": "https://www.palegis.us/senate/members/bio/69/sen-argall"
    }
  ],
  "returned": 50,
  "total": 50,
  "url": "https://www.palegis.us/senate/members"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chamber` | The legislative chamber queried, such as 'senate' or 'house'. |
| `items[]` | A list of legislator profile objects matching the request criteria. |
| `items[].chamber` | The legislative chamber the member serves in ('senate' or 'house'). |
| `items[].district` | The legislative district number represented by the member, expressed as a string. |
| `items[].name` | The full name of the legislator. |
| `items[].party` | The political party affiliation of the member, such as 'Republican' or 'Democrat'. |
| `items[].url` | The absolute URL to the member's biography page on palegis.us. |
| `returned` | The count of member records included in this response. |
| `total` | The total number of members matching the query. |
| `url` | The source roster URL on palegis.us corresponding to the request. |

### Notes

- The `chamber` parameter defaults to 'senate' if not specified, and `limit` defaults to 50 records.
- The `party` filter accepts full names like 'Democrat' or 'Republican' as well as single-character abbreviations like 'D' or 'R'.
- The `query` parameter performs a case-insensitive substring search on legislator names.
- To inspect specific legislative voting records for these members, use [palegis-us/list-roll-call-votes](list-roll-call-votes.md).
- Data comes from Pennsylvania General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/palegis-us/list-members.json`](../../../catalog/models/palegis-us/list-members.json) · Store page: https://www.sandbase.ai/model/palegis-us/list-members
