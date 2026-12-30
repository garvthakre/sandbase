# South Carolina General Assembly List Sessions API: pricing, parameters and code examples

`scstatehouse/list-sessions` · data API · South Carolina General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/south-carolina-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scstatehouse%2Flist-sessions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List South Carolina General Assembly legislative sessions with official session numbers and active year ranges using an optional record limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Flist-sessions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Flist-sessions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scstatehouse/list-sessions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scstatehouse/list-sessions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scstatehouse/list-sessions", {});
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
	result, err := c.Run(ctx, "scstatehouse/list-sessions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scstatehouse/list-sessions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum sessions to return (default 20).  |

## Details

This API returns a list of South Carolina General Assembly legislative sessions, including their official session numbers and active calendar year ranges. It requires no mandatory parameters, but accepts an optional numeric limit to control the number of records returned.

### Use cases

- Find the active South Carolina session number before querying legislative bills.
- Map a calendar year to its corresponding historical legislative session number.
- Build a dropdown menu of legislative sessions for user-facing legislative tracking interfaces.
- Determine the start and end years for upcoming or past legislative terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scstatehouse/list-sessions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum sessions to return (default 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "end_year": "2028",
      "session_number": "127",
      "start_year": "2027"
    }
  ],
  "returned": 20,
  "total": 28,
  "url": "https://rest.scstatehouse.gov/sessions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | An array of legislative session records. |
| `items[].session_number` | The sequential number of the legislative session represented as a string (such as "126"). |
| `items[].start_year` | The four-digit calendar year in which the legislative session begins. |
| `items[].end_year` | The four-digit calendar year in which the legislative session concludes. |
| `returned` | The total count of session records included in this response. |
| `total` | The total number of available session records across the entire dataset. |
| `url` | The source endpoint URL that provided the session data. |

### Notes

- The `limit` parameter defaults to 20 when omitted from the request.
- Years and session identifiers in the `items` array are formatted as strings rather than integers.
- Use the retrieved `session_number` as an input identifier when looking up legislation via [scstatehouse/get-bill](get-bill.md).
- Data comes from South Carolina General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scstatehouse/list-sessions.json`](../../../catalog/models/scstatehouse/list-sessions.json) · Store page: https://www.sandbase.ai/model/scstatehouse/list-sessions
