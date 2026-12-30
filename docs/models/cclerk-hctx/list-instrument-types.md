# Harris County Clerk records search List Instrument Types API: pricing, parameters and code examples

`cclerk-hctx/list-instrument-types` · data API · Harris County Clerk records search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/harris-county-clerk-records-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cclerk-hctx%2Flist-instrument-types#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the exact instrument type code for `search_real_property` or want to decode a code in a record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Flist-instrument-types#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Flist-instrument-types#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cclerk-hctx/list-instrument-types"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cclerk-hctx/list-instrument-types', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cclerk-hctx/list-instrument-types", {});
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
	result, err := c.Run(ctx, "cclerk-hctx/list-instrument-types", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cclerk-hctx/list-instrument-types` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against the code and the description.  |

## Details

This API returns the reference table of Harris County Clerk real property instrument type codes along with their official descriptions. It accepts an optional query parameter to filter results by matching against code identifiers or description text. Calling the endpoint without parameters returns the full catalog of available instrument types.

### Use cases

- Looking up valid instrument type codes before filtering queries in the cclerk-hctx/search-real-property endpoint.
- Translating abbreviated instrument codes from deed and lien records into human-readable document titles.
- Populating instrument classification dropdown menus or reference tables in real estate research applications.
- Searching for document categories using keywords like deed, judgment, or abandonment to identify relevant codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cclerk-hctx/list-instrument-types" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Case-insensitive substring matched against the code and the description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codes": [
    {
      "code": "A/A",
      "description": "Abstract of Assessment"
    }
  ],
  "count": 279,
  "observed_at_ms": 1798473572915,
  "query": null,
  "source": "https://www.cclerk.hctx.net/Applications/WebSearch/Codes.aspx?DTI=1",
  "total": 279
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codes[]` | List of instrument type code entries matching the query. |
| `codes[].code` | The abbreviated document type identifier used by the county clerk. |
| `codes[].description` | The full plain-text description or document title associated with the code. |
| `count` | The number of code entries returned in the current response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the data table was observed. |
| `query` | The search substring applied to filter the results, or null if no filter was supplied. |
| `source` | The Harris County Clerk web page URL from which the code table was retrieved. |
| `total` | The total number of matching instrument code entries available. |

### Notes

- The `query` parameter performs a case-insensitive substring match against both `code` and `description` values.
- A single instrument code can appear multiple times in the list paired with distinct descriptions.
- The retrieved codes can be passed into [cclerk-hctx/search-real-property](search-real-property.md) to restrict searches to specific document types.
- Data comes from Harris County Clerk records search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cclerk-hctx/list-instrument-types.json`](../../../catalog/models/cclerk-hctx/list-instrument-types.json) · Store page: https://www.sandbase.ai/model/cclerk-hctx/list-instrument-types
