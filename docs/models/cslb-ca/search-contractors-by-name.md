# California CSLB Search Contractors by Name API: pricing, parameters and code examples

`cslb-ca/search-contractors-by-name` · data API · California CSLB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-cslb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cslb-ca%2Fsearch-contractors-by-name#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You know (the start of) a California contractor's business name and need the license number(s) to look up.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cslb-ca%2Fsearch-contractors-by-name#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cslb-ca%2Fsearch-contractors-by-name#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cslb-ca/search-contractors-by-name", "name": "Swimming Pool"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cslb-ca/search-contractors-by-name', {'name': 'Swimming Pool'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cslb-ca/search-contractors-by-name", {
  "name": "Swimming Pool"
});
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
	result, err := c.Run(ctx, "cslb-ca/search-contractors-by-name", sandbase.Params{
		"name": "Swimming Pool",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cslb-ca/search-contractors-by-name` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Start of the business name (case-insensitive), or a NameSearch.aspx URL carrying NextName=.  |
| `continuation` | string |  | Opaque cursor returned by the previous page.  |

## Details

Business-name search of the CSLB license database (NameSearch.aspx): one page of up to 49 name rows whose business name starts with the given text, in the board's order, each with name type (Print = the name as printed on the license, Name = the business name of record, DBA, Previous), license number, city and status word. The board's result list is an alphabetical cursor over all names; rows outside the prefix are filtered out and an empty page is a successful empty result. A continuation is returned while every row on the page still matched the prefix.

### When to use

You know (the start of) a California contractor's business name and need the license number(s) to look up.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cslb-ca/search-contractors-by-name" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Swimming Pool"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor returned by the previous page. |
| `name` | string | Yes | Start of the business name (case-insensitive), or a NameSearch.aspx URL carrying NextName=. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "observed_at_ms": 1791148431645,
  "query": "Turner Pools",
  "results": [
    {
      "business_name": "TURNER POOLS",
      "city": "ENCINITAS",
      "detail_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/LicenseDetail.aspx?LicNum=838212",
      "license_number": "838212",
      "name_type": "DBA",
      "status": "Inactive"
    }
  ],
  "source_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/NameSearch.aspx?NextName=Turner+Pools&NextLicNum="
}
```

### Notes

- Data comes from California CSLB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cslb-ca/search-contractors-by-name.json`](../../../catalog/models/cslb-ca/search-contractors-by-name.json) · Store page: https://www.sandbase.ai/model/cslb-ca/search-contractors-by-name
