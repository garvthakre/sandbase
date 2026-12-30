# Florida Senate List Committees API: pricing, parameters and code examples

`flsenate/list-committees` · data API · Florida Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flsenate%2Flist-committees#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering Florida Senate committees, their short codes, and committee pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Flist-committees#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Flist-committees#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flsenate/list-committees"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flsenate/list-committees', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flsenate/list-committees", {});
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
	result, err := c.Run(ctx, "flsenate/list-committees", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flsenate/list-committees` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional substring filter matched against committee name or code.  |

## Details

This API returns a list of standing Florida Senate committees along with their official codes and web page links. It accepts an optional substring filter to search committees by name or code. Leaving the query parameter empty retrieves all committees.

### Use cases

- Looking up official committee codes needed for downstream legislative tracking and bill research.
- Filtering Florida Senate committees by topic keyword to find relevant bodies.
- Generating links to official Florida Senate committee landing pages on a public policy dashboard.
- Populating dropdown menus or lookup tables in applications that track Florida state government proceedings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flsenate/list-committees" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional substring filter matched against committee name or code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "code": "AG",
      "name": "Agriculture",
      "url": "https://www.flsenate.gov/Committees/Show/AG/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of committee records returned in the response matching the request criteria. |
| `items` | List of committee records. |
| `items[].code` | Short abbreviation or identifier assigned to the committee, such as AG or AP. |
| `items[].name` | Full formal name of the Florida Senate committee. |
| `items[].url` | Full HTTPS URL linking to the committee's official page on flsenate.gov. |

### Notes

- Pass an optional string in the `query` parameter to perform a case-insensitive substring match across committee names and codes.
- Leaving the request body empty (`{}`) returns all available standing committees without filtering.
- Committee codes retrieved here can be used to contextualize legislative assignments when calling [flsenate/list-bills](list-bills.md) or [flsenate/get-bill](get-bill.md).
- Data comes from Florida Senate and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flsenate/list-committees.json`](../../../catalog/models/flsenate/list-committees.json) · Store page: https://www.sandbase.ai/model/flsenate/list-committees
