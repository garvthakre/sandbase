# USITC Harmonized Tariff Schedule Keyword Search API: pricing, parameters and code examples

`hts-usitc/search` · data API · USITC Harmonized Tariff Schedule · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usitc-harmonized-tariff-schedule.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hts-usitc%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find candidate HTS numbers for an article by keyword, then `records_get` for the row in its heading context.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hts-usitc/search", "keyword": "copper"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hts-usitc/search', {'keyword': 'copper'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hts-usitc/search", {
  "keyword": "copper"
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
	result, err := c.Run(ctx, "hts-usitc/search", sandbase.Params{
		"keyword": "copper",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hts-usitc/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hits to return, in the server's order. Default 100.  |
| `keyword` | string | yes | Word, phrase or HTS number fragment; must contain a non-whitespace character.  |

## Details

This API performs a keyword search across article descriptions and Harmonized Tariff Schedule (HTS) numbers in the active tariff schedule revision. It requires a search keyword and accepts an optional limit parameter to cap the number of returned records. The response includes an array of matching tariff items containing duty rates, statistical suffixes, and derived identifiers such as HS6 and chapter numbers.

### Use cases

- Identify candidate HTS numbers for commercial goods by searching common product terms or materials.
- Look up applicable General, Special, and Column 2 duty rates for specific trade commodities.
- Find HTS line items associated with a specific partial tariff code or 6-digit HS code prefix.
- Determine reporting statistical suffixes and required units of quantity for customs classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hts-usitc/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "copper"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Word, phrase or HTS number fragment; must contain a non-whitespace character. |
| `limit` | number | No | Maximum hits to return, in the server's order. Default 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hits": [
    {
      "additional_duties": null,
      "chapter": "26",
      "description": "Copper ores and concentrates",
      "effective_period": null,
      "footnotes": [],
      "general": "1.7¢/kg on lead content",
      "hs6": "260300",
      "hts_level": 8,
      "htsno": "2603.00.00",
      "indent": 0,
      "other": "8.8¢/kg on copper content + 3.3¢/kg on lead content + 3.7¢/kg on zinc content",
      "publication_id": "2026HTSRev24",
      "quota_quantity": null,
      "retrieved_at": "2026-12-28T16:18:53Z",
      "source_record_id": "2603.00.00",
      "source_url": "https://hts.usitc.gov/reststop/search?keyword=copper",
      "special": "Free (A,AU,BH,CL,CO,D,E,IL,JO,KR,MA,OM,P,PA,PE,S,SG)",
      "statistical_suffix": null,
      "units": []
    }
  ],
  "keyword": "copper",
  "publication_id": "2026HTSRev24",
  "retrieved_at": "2026-12-28T16:18:53Z",
  "source_url": "https://hts.usitc.gov/reststop/search?keyword=copper",
  "total_hits": 152,
  "truncated": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hits[].htsno` | The formatted Harmonized Tariff Schedule classification number for the matched entry. |
| `hits[].description` | The item description or category text for the tariff line. |
| `hits[].general` | The General Column 1 duty rate applied to imports from countries with normal trade relations. |
| `hits[].special` | Preferential tariff rates and applicable free trade agreement program indicators. |
| `hits[].hs6` | The derived 6-digit international Harmonized System code. |
| `hits[].hts_level` | The classification depth of the record, such as 8 for tariff rate lines or 10 for statistical reporting lines. |
| `hits[].units[]` | Measurement units required for reporting import quantities, such as kilograms or number of items. |
| `total_hits` | The total number of matching records found by the search query before applying the result limit. |
| `truncated` | A boolean indicating whether the returned hits array was capped by the limit parameter. |

### Notes

- The keyword parameter must contain at least one non-whitespace character and performs a substring match on both text descriptions and HTS numbers.
- Searches that yield no matching records return a 200 response with an empty hits array and total_hits equal to 0.
- The limit parameter controls how many hits are returned (defaulting to 100); compare length of hits to total_hits or inspect truncated to determine if more records exist.
- After finding a candidate HTS code, use [hts-usitc/records-get](records-get.md) to inspect the record within its complete heading hierarchy and indent context.
- Data comes from USITC Harmonized Tariff Schedule and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hts-usitc/search.json`](../../../catalog/models/hts-usitc/search.json) · Store page: https://www.sandbase.ai/model/hts-usitc/search
