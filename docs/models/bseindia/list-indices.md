# BSE India Market Indices API: pricing, parameters and code examples

`bseindia/list-indices` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Flist-indices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current level of SENSEX or any other BSE index, or the list of index names and codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Flist-indices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Flist-indices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/list-indices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/list-indices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/list-indices", {});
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
	result, err := c.Run(ctx, "bseindia/list-indices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bseindia/list-indices` with the body above minus `model`.

## Details

This endpoint returns a snapshot of all BSE market indices along with their latest levels, point changes, and percentage movements. It requires an empty request body and accepts no filtering or pagination parameters.

### Use cases

- Displaying a live or end-of-day market overview dashboard showing SENSEX and sectoral indices.
- Looking up official BSE index codes and short ticker aliases for index tracking.
- Screening for top-performing or declining market sectors based on daily percentage change.
- Capturing index closing levels for daily portfolio benchmark comparisons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/list-indices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 86,
  "indices": [
    {
      "alias": "SENSEX",
      "as_of": "2026-12-28T16:00:00",
      "change": 339.88,
      "code": 16,
      "ltp": 82519.08,
      "name": "BSE SENSEX",
      "pct_change": 0.41
    }
  ],
  "observed_at_ms": 1798474666462
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of indices returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the feed observation was captured. |
| `indices[].code` | The numeric identifier assigned to the index by BSE. |
| `indices[].name` | The full name of the index. |
| `indices[].alias` | The short symbol or abbreviation for the index. |
| `indices[].ltp` | The last traded price or current index point level. |
| `indices[].change` | The absolute point change compared to the previous trading session's close. |
| `indices[].pct_change` | The percentage change in the index level relative to the previous close. |
| `indices[].as_of` | The ISO 8601 timestamp corresponding to when the index value was recorded. |

### Notes

- The request body is an empty JSON object with no required or optional parameters.
- The full list of indices is returned in a single array without pagination.
- To track equity securities rather than broad market indices, use [bseindia/get-quote](get-quote.md) or [bseindia/search-securities](search-securities.md).
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/list-indices.json`](../../../catalog/models/bseindia/list-indices.json) · Store page: https://www.sandbase.ai/model/bseindia/list-indices
