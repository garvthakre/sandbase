# Alberta Purchasing Connection Search Unspsc Codes API: pricing, parameters and code examples

`purchasing-alberta-ca/search-unspsc-codes` · data API · Alberta Purchasing Connection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-purchasing-connection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=purchasing-alberta-ca%2Fsearch-unspsc-codes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find UNSPSC codes for a product or service area before filtering search_postings, or expand a code seen in a posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Fsearch-unspsc-codes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Fsearch-unspsc-codes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "purchasing-alberta-ca/search-unspsc-codes", "prefix": "77"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('purchasing-alberta-ca/search-unspsc-codes', {'prefix': '77'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("purchasing-alberta-ca/search-unspsc-codes", {
  "prefix": "77"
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
	result, err := c.Run(ctx, "purchasing-alberta-ca/search-unspsc-codes", sandbase.Params{
		"prefix": "77",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/purchasing-alberta-ca/search-unspsc-codes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | 1 to 8 leading digits of the UNSPSC code, e.g. '77' (environmental services) or '7710'. One digit returns a whole segment group (hundreds of KB); two or more digits is the practical minimum. Pattern: ^[0-9]{1,8}$.  |

## Details

This API returns UNSPSC commodity codes that match a given numeric prefix, including their descriptive title, classification level, and equivalent Canadian GSIN code. It requires a single numeric string parameter containing 1 to 8 leading digits of a UNSPSC code. The returned codes represent the standard categorization values accepted and displayed on Alberta Purchasing Connection procurement postings.

### Use cases

- Find valid UNSPSC codes for a specific commodity area before filtering queries in purchasing-alberta-ca/search-postings.
- Resolve an 8-digit code retrieved from a procurement posting into its descriptive title and hierarchy level.
- Map UNSPSC codes to corresponding Canadian Goods and Services Identification Number (GSIN) codes.
- Explore all sub-commodities and classes under a specific two- or four-digit industry segment prefix.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/purchasing-alberta-ca/search-unspsc-codes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "77"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | 1 to 8 leading digits of the UNSPSC code, e.g. '77' (environmental services) or '7710'. One digit returns a whole segment group (hundreds of KB); two or more digits is the practical minimum. Pattern: ^[0-9]{1,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codes": [
    {
      "code": "77101801",
      "gsin_code": "R010",
      "id": 6443,
      "level": "Commodity",
      "title": "Environmental information systems"
    }
  ],
  "count": 124,
  "observed_at_ms": 1798441850537,
  "prefix": "77",
  "source_url": "https://purchasing.alberta.ca/api/lookup/unspsc-codes/prefix-search?prefix=77"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codes[]` | List of UNSPSC classification entries matching the requested prefix. |
| `codes[].code` | Eight-digit numeric UNSPSC code as a string. |
| `codes[].gsin_code` | Corresponding Canadian Goods and Services Identification Number (GSIN) code string. |
| `codes[].id` | Internal integer identifier for the UNSPSC entry. |
| `codes[].level` | Hierarchy depth of the classification, such as 'Segment', 'Family', 'Class', or 'Commodity'. |
| `codes[].title` | Official name or description of the commodity classification. |
| `count` | Total number of code records returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the query was recorded. |
| `prefix` | The numeric prefix string used to query the codes. |

### Notes

- The `prefix` parameter accepts 1 to 8 digits matching the regex `^[0-9]{1,8}$`; providing at least two digits is recommended to avoid very large responses.
- If no UNSPSC codes match the requested prefix, the endpoint returns an empty `codes` array with `count` equal to 0.
- The resulting values can be passed to the `unspsc_codes` parameter in [purchasing-alberta-ca/search-postings](search-postings.md) to filter public tenders.
- Data comes from Alberta Purchasing Connection and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/purchasing-alberta-ca/search-unspsc-codes.json`](../../../catalog/models/purchasing-alberta-ca/search-unspsc-codes.json) · Store page: https://www.sandbase.ai/model/purchasing-alberta-ca/search-unspsc-codes
