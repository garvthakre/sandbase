# Florida Senate List Bills API: pricing, parameters and code examples

`flsenate/list-bills` · data API · Florida Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flsenate%2Flist-bills#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or filtering Florida legislative bills by session, bill number, title, or sponsor.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Flist-bills#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Flist-bills#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flsenate/list-bills"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flsenate/list-bills', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flsenate/list-bills", {});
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
	result, err := c.Run(ctx, "flsenate/list-bills", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flsenate/list-bills` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive substring filter matched against bill number, title, or sponsor.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `continuation` | string |  | Opaque offset cursor from a previous call.  |
| `session_param` | string |  | Legislative session code (e.g. 2026, default 2026).  |

## Details

This API lists Florida Senate legislative bills for a specified legislative session, returning metadata such as bill identifiers, titles, sponsors, and recent actions. It accepts optional parameters to filter results by keyword or session code, as well as arguments to manage pagination. If no parameters are provided, it defaults to returning bills from the 2026 session.

### Use cases

- Searching for all bills filed by a specific Florida senator in a given session.
- Tracking proposed legislation related to a specific topic or keyword across bill titles.
- Populating a paginated legislative catalog of Florida Senate bills.
- Discovering bill numbers and session codes to retrieve comprehensive bill details with [flsenate/get-bill](get-bill.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flsenate/list-bills" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous call. |
| `limit` | number | No | Results per page (default 25, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Optional case-insensitive substring filter matched against bill number, title, or sponsor. |
| `session_param` | string | No | Legislative session code (e.g. 2026, default 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "25",
  "has_more": true,
  "items": [
    {
      "bill_number": "SB 2",
      "filed_by": "Jones",
      "last_action": "Last Action: 3/13/2026 S Died in Appropriations",
      "title": "Relief of the Estate of Danielle Maudsley by the Department of Highway Safety and Motor Vehicles",
      "url": "https://www.flsenate.gov/Session/Bill/2026/2"
    }
  ],
  "limit": 25,
  "next_offset": 25,
  "offset": 0,
  "returned": 25,
  "session": "2026",
  "total": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].bill_number` | The official identifier assigned to the bill, such as 'SB 2'. |
| `items[].filed_by` | The surname of the senator who introduced or filed the bill. |
| `items[].last_action` | A text summary of the most recent legislative action taken on the bill, including the date and chamber outcome. |
| `items[].title` | The official title and subject summary of the bill. |
| `items[].url` | The full URL to the bill's page on the official Florida Senate website. |
| `has_more` | A boolean indicating whether additional items are available beyond the current page. |
| `continuation` | An opaque string token to pass into the continuation parameter of subsequent requests to fetch the next page. |
| `session` | The legislative session code corresponding to the returned bills, such as '2026'. |
| `total` | The total number of bills matching the given session and query criteria. |

### Notes

- Results default to 25 items per page with a maximum `limit` of 100, and can be paginated using either `offset` or `continuation`.
- The `query` parameter executes a case-insensitive substring search matching against bill numbers, titles, and sponsor names.
- You can take the bill number and session code from this list to retrieve full legislative history and bill text via [flsenate/get-bill](get-bill.md).
- Data comes from Florida Senate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flsenate/list-bills.json`](../../../catalog/models/flsenate/list-bills.json) · Store page: https://www.sandbase.ai/model/flsenate/list-bills
