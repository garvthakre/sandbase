# WHO Global Health Observatory Indicators API: pricing, parameters and code examples

`who-int/indicators` · data API · WHO Global Health Observatory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/who-global-health-observatory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=who-int%2Findicators#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the GHO indicator catalogue by words in the indicator name or code (case-insensitive substring; empty query lists everything).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=who-int%2Findicators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=who-int%2Findicators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "who-int/indicators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('who-int/indicators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("who-int/indicators", {});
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
	result, err := c.Run(ctx, "who-int/indicators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/who-int/indicators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Substring matched case-insensitively against IndicatorName and IndicatorCode. Empty lists all ~3100 indicators.  |
| `cursor` | string |  | next_cursor from the previous page of the same query and page_size.  |
| `page_size` | number |  | Page size.  |

## Details

This API searches and retrieves indicator metadata from the WHO Global Health Observatory (GHO) catalog. It accepts an optional case-insensitive text search query, a page size, and a pagination cursor. Results include indicator codes, official titles, language tags, and links to metadata definitions.

### Use cases

- Look up official WHO indicator codes by keyword before querying health statistics.
- Export the complete catalog of GHO health indicators for internal reference tables.
- Locate official Indicator Metadata Registry URLs to check calculation methodologies.
- Identify which mortality and disease burden indicators are tracked by the WHO.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/who-int/indicators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page of the same query and page_size. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Substring matched case-insensitively against IndicatorName and IndicatorCode. Empty lists all ~3100 indicators. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "license": {
    "attribution": "Source: World Health Organization, Global Health Observatory (https://www.who.int/data/gho). Licence: CC BY-NC-SA 3.0 IGO.",
    "name": "CC BY-NC-SA 3.0 IGO",
    "restrictions": [
      "non-commercial"
    ],
    "terms_url": "https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions",
    "url": "https://creativecommons.org/licenses/by-nc-sa/3.0/igo/"
  },
  "next_cursor": "g1:100:4bfb59e524d6781e",
  "page": {
    "size": 100,
    "skip": 0
  },
  "query": "",
  "records": [
    {
      "indicator_code": "AIR_11",
      "language": "EN",
      "metadata_url": "https://www.who.int/data/gho/indicator-metadata-registry/imr-details/3793",
      "name": "Household air pollution attributable deaths",
      "observed_at_ms": 1798474966994,
      "source_url": "https://xmart-api-public.who.int/GHO/REF_INDICATOR?$filter=INDICATOR_CODE%20eq%20'AIR_11'",
      "unit_from_name": null
    }
  ],
  "retrieved_at": "2026-12-28T16:22:46Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://xmart-api-public.who.int/GHO/REF_INDICATOR?$orderby=INDICATOR_CODE&$top=100&$skip=0&$count=true",
  "total_count": 2561,
  "upstream_requests": 1,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].indicator_code` | Unique alphanumeric code identifying the GHO indicator, such as 'AIR_11'. |
| `records[].name` | Official title and description of the indicator. |
| `records[].language` | Two-letter language code for the indicator name, such as 'EN'. |
| `records[].metadata_url` | URL pointing to the indicator's entry in the WHO Indicator Metadata Registry. |
| `records[].unit_from_name` | Measurement unit parsed from the indicator title, or null if not present. |
| `next_cursor` | Opaque pagination token required to fetch the next page of results. |
| `total_count` | Total count of indicators matching the query across all pages. |
| `page.size` | Number of indicator records requested per page. |

### Notes

- Passing an empty string for query or omitting it returns all available indicators in the catalog.
- To paginate, pass the next_cursor string into the cursor parameter of subsequent requests while keeping query and page_size identical.
- Indicator codes retrieved here can be passed to [who-int/data](data.md) to retrieve raw measurement records.
- Data comes from WHO Global Health Observatory and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/who-int/indicators.json`](../../../catalog/models/who-int/indicators.json) · Store page: https://www.sandbase.ai/model/who-int/indicators
