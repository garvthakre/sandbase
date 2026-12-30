# TenderNed List Nuts Codes API: pricing, parameters and code examples

`tenderned-nl/list-nuts-codes` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Flist-nuts-codes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To translate a municipality or region name into the `nuts_codes` value search_notices expects (a NUTS3 code such as `NL32B`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Flist-nuts-codes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Flist-nuts-codes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/list-nuts-codes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/list-nuts-codes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/list-nuts-codes", {});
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
	result, err := c.Run(ctx, "tenderned-nl/list-nuts-codes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/list-nuts-codes` with the body above minus `model`.

## Details

Returns the complete list of NUTS (Nomenclature of Territorial Units for Statistics) location codes recognized by TenderNed, covering Dutch national, provincial, and regional levels alongside supported foreign country codes. The endpoint requires no input parameters and returns a flattened vocabulary of codes, labels, hierarchy levels, and parent relationships.

### Use cases

- Translating a Dutch municipality or province name into a NUTS3 code to filter tender notices.
- Populating regional and national location filters in procurement search interfaces.
- Mapping hierarchical relationships between Dutch administrative areas from country level down to NUTS3 regions.
- Validating location codes before submitting search requests to tender search endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/list-nuts-codes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codes": [
    {
      "code": "NL",
      "label": "NEDERLAND",
      "level": 0,
      "municipalities": [],
      "parent_code": null
    }
  ],
  "count": 96,
  "country": "NL",
  "language": "nl",
  "observed_at_ms": 1798473291662,
  "source_url": "https://www.tenderned.nl/aankondigingen/overzicht",
  "time_zone": "Europe/Amsterdam"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codes[]` | List of NUTS location entries and supported country codes. |
| `codes[].code` | Alphanumeric NUTS or country identifier (such as 'NL' or 'NL11'). |
| `codes[].label` | Human-readable name of the country, area, province, or region. |
| `codes[].level` | Integer depth in the geographic hierarchy, where 0 is country level, 1 is landsdeel, 2 is province, and 3 is region. |
| `codes[].parent_code` | Code of the parent administrative unit, or null for root-level country entries. |
| `count` | Total number of location code records returned in the array. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the dataset was captured. |

### Notes

- The request body and query parameters are empty.
- Values from `codes[].code` can be passed to the `nuts_codes` filter in [tenderned-nl/search-notices](search-notices.md).
- Because NUTS geographic classifications are standardized and static, responses should be cached locally rather than queried repeatedly.
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/list-nuts-codes.json`](../../../catalog/models/tenderned-nl/list-nuts-codes.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/list-nuts-codes
