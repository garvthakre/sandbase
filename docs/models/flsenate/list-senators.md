# Florida Senate List Senators API: pricing, parameters and code examples

`flsenate/list-senators` · data API · Florida Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flsenate%2Flist-senators#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up current Florida State Senators by name, county, district, or party.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Flist-senators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Flist-senators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flsenate/list-senators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flsenate/list-senators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flsenate/list-senators", {});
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
	result, err := c.Run(ctx, "flsenate/list-senators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flsenate/list-senators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `party` | string |  | Optional party filter (e.g. Republican, Democrat).  |
| `query` | string |  | Optional filter matched against senator name, county, or district number.  |

## Details

This API returns a list of Florida State Senators along with their district numbers, political parties, counties represented, and official profile links. It accepts optional filter parameters for political party and a general query string matching against name, county, or district number. Passing an empty request returns all current senators.

### Use cases

- Identify the state senator representing a specific Florida county or district number.
- Filter active Florida senators by political party affiliation.
- Embed direct links to official Florida Senate member profile pages in civic applications.
- Cross-reference legislative committee rosters from flsenate/list-committees with district representations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flsenate/list-senators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `party` | string | No | Optional party filter (e.g. Republican, Democrat). |
| `query` | string | No | Optional filter matched against senator name, county, or district number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 40,
  "items": [
    {
      "counties": "Consists of Charlotte, DeSoto, Hardee counties and parts of Lee, Polk counties",
      "district": 27,
      "name": "Albritton, Ben",
      "party": "Republican",
      "profile_url": "https://www.flsenate.gov/Senators/2026-2028/S27"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of senator records returned in the response. |
| `items[]` | A list of senator profile records matching the query parameters. |
| `items[].counties` | A text description of the whole and partial Florida counties included in the district. |
| `items[].district` | The legislative district number represented by the senator. |
| `items[].name` | The senator's full name, typically formatted as last name followed by first name. |
| `items[].party` | The political party affiliation of the senator, such as Republican or Democrat. |
| `items[].profile_url` | The complete URL to the senator's official page on the Florida Senate website. |

### Notes

- The party parameter accepts standard political party names, such as "Republican" or "Democrat".
- The query parameter matches substring values against senator names, district numbers, and county descriptions.
- When no senators match the specified filters, count returns 0 and items returns an empty array.
- To view Senate committees and leadership assignments, use [flsenate/list-committees](list-committees.md).
- Data comes from Florida Senate and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flsenate/list-senators.json`](../../../catalog/models/flsenate/list-senators.json) · Store page: https://www.sandbase.ai/model/flsenate/list-senators
