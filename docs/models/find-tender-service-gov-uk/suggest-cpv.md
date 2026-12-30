# Find a Tender (UK) Suggest Cpv API: pricing, parameters and code examples

`find-tender-service-gov-uk/suggest-cpv` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Fsuggest-cpv#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a product or service phrase into CPV codes for the cpv_codes filter of the search functions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsuggest-cpv#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsuggest-cpv#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/suggest-cpv", "query": "catering"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/suggest-cpv', {'query': 'catering'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/suggest-cpv", {
  "query": "catering"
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/suggest-cpv", sandbase.Params{
		"query": "catering",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/suggest-cpv` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Text to match against CPV descriptions and codes.  |

## Details

This API searches the UK Find a Tender Common Procurement Vocabulary (CPV) database and returns matching classification codes, descriptions, and parent codes. It takes a single text query to perform autocomplete matching against CPV titles and numbers. The resulting codes are typically used to construct category filters for tender and contract searches.

### Use cases

- Convert free-text product or service descriptions into standardized CPV classification codes.
- Power autocomplete dropdowns in procurement search interfaces.
- Identify higher-level parent CPV codes to broaden procurement category filters.
- Retrieve valid code identifiers to supply to the category filters of tender search endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/suggest-cpv" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "catering"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Text to match against CPV descriptions and codes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codes": [
    {
      "code": "39220000",
      "description": "Kitchen equipment, household and domestic items and catering supplies",
      "parent_code": "39200000"
    }
  ],
  "count": 12,
  "country": "GB",
  "language": "en",
  "observed_at_ms": 1798437030706,
  "query": "catering",
  "source_url": "https://www.find-tender.service.gov.uk/api/cpv-codes/search?query=catering"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codes[]` | List of CPV code entries matching the submitted search term. |
| `codes[].code` | The 8-digit Common Procurement Vocabulary code as a string. |
| `codes[].description` | Official title and classification description associated with the CPV code. |
| `codes[].parent_code` | The 8-digit CPV code of the immediate parent category in the hierarchy. |
| `count` | Total number of matching CPV codes found for the query. |
| `country` | Two-letter country code for the vocabulary scope, such as "GB". |
| `language` | Two-letter language code of the descriptions, such as "en". |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was generated. |
| `query` | The search string submitted in the request. |

### Notes

- The search query matches partial text within both CPV descriptions and numeric codes.
- Codes retrieved from this endpoint can be used in the `cpv_codes` filters for [find-tender-service-gov-uk/search-opportunities](search-opportunities.md) and [find-tender-service-gov-uk/search-contracts](search-contracts.md).
- Results are returned in a single array without pagination parameters.
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/suggest-cpv.json`](../../../catalog/models/find-tender-service-gov-uk/suggest-cpv.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/suggest-cpv
