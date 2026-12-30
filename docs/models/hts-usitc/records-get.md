# USITC Harmonized Tariff Schedule Records Get API: pricing, parameters and code examples

`hts-usitc/records-get` · data API · USITC Harmonized Tariff Schedule · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usitc-harmonized-tariff-schedule.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hts-usitc%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up the description, units and duty rates of one HTS number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hts-usitc/records-get", "htsno": "8541.43.00.10"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hts-usitc/records-get', {'htsno': '8541.43.00.10'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hts-usitc/records-get", {
  "htsno": "8541.43.00.10"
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
	result, err := c.Run(ctx, "hts-usitc/records-get", sandbase.Params{
		"htsno": "8541.43.00.10",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hts-usitc/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `htsno` | string | yes | HTS number, dotted or bare digits (4, 6, 8 or 10 digits), or a `<chapter>:<ordinal>` heading id from `records_list`.  |

## Details

This endpoint returns a single Harmonized Tariff Schedule (HTS) record containing tariff descriptions, duty rates, and classification metadata. It requires an HTS number formatted as bare digits, a dotted code (4, 6, 8, or 10 digits), or a synthetic chapter identifier.

### Use cases

- Retrieve the full product description and reporting units for a 10-digit HTS code.
- Inspect the applicable general, special, and additional duty rates for an import classification.
- Determine the immediate parent heading or subheading within the tariff hierarchy using parent_htsno.
- Confirm the active USITC publication revision associated with a specific commodity line.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hts-usitc/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"htsno": "8541.43.00.10"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `htsno` | string | Yes | HTS number, dotted or bare digits (4, 6, 8 or 10 digits), or a `<chapter>:<ordinal>` heading id from `records_list`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_duties": null,
  "chapter": "85",
  "description": "Crystalline silicon photovoltaic cells of a kind described in statistical note 12 to this chapter",
  "footnotes": [],
  "general": "",
  "hs6": "854143",
  "hts_level": 10,
  "htsno": "8541.43.00.10",
  "indent": 3,
  "other": "",
  "parent_htsno": "8541.43.00",
  "publication_id": "2026HTSRev24",
  "quota_quantity": null,
  "retrieved_at": "2026-12-28T17:08:20Z",
  "source_record_id": "8541.43.00.10",
  "source_url": "https://hts.usitc.gov/reststop/exportList?from=8541&to=8541.99.99.99&format=JSON&styles=false",
  "special": "",
  "statistical_suffix": "10",
  "superior": false,
  "units": [
    "No."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `htsno` | The published Harmonized Tariff Schedule code formatted with standard period separators. |
| `description` | The text description defining the products covered by this tariff line. |
| `parent_htsno` | The HTS code of the direct parent category within the heading hierarchy. |
| `hts_level` | The digit depth of the tariff classification, such as 10 for a full statistical reporting number. |
| `units[]` | Standard statistical reporting units required for customs declarations, such as quantity count or wattage. |
| `general` | The general (column 1) rate of duty applied to imports from most trading partners. |
| `special` | Special preferential duty rates available under specific trade agreements or tariff programs. |
| `other` | The rate of duty applied to countries designated under column 2 trade restrictions. |
| `publication_id` | The specific USITC HTS revision release identifier that produced the record. |
| `retrieved_at` | An ISO 8601 UTC timestamp indicating when the underlying tariff data was pulled from the source. |

### Notes

- Inputs accept bare numbers (e.g. `8541430010`), dotted strings (`8541.43.00.10`), or `<chapter>:<ordinal>` unnumbered heading identifiers generated by [hts-usitc/records-list](records-list.md).
- Codes that lack their own distinct row and subdivide into multiple lines, such as intermediate subheadings, return a `not_found` status.
- If a shorter heading has no subdivisions, the endpoint automatically resolves to its deepest published line (for example, heading `3406` resolves to `3406.00.00.00`).
- Data comes from USITC Harmonized Tariff Schedule and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hts-usitc/records-get.json`](../../../catalog/models/hts-usitc/records-get.json) · Store page: https://www.sandbase.ai/model/hts-usitc/records-get
