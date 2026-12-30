# OECD Data Explorer SDMX API Codelist Get API: pricing, parameters and code examples

`sdmx-oecd/codelist-get` · data API · OECD Data Explorer SDMX API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oecd-data-explorer-sdmx-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sdmx-oecd%2Fcodelist-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To label codes seen in records (SECTOR S1311 = Central government, STANDARD_REVENUE T_1100 = Taxes on income, profits and capital gains of individuals, ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sdmx-oecd%2Fcodelist-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sdmx-oecd%2Fcodelist-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sdmx-oecd/codelist-get", "agency": "OECD", "id": "CL_SECTOR"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sdmx-oecd/codelist-get', {'agency': 'OECD', 'id': 'CL_SECTOR'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sdmx-oecd/codelist-get", {
  "agency": "OECD",
  "id": "CL_SECTOR"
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
	result, err := c.Run(ctx, "sdmx-oecd/codelist-get", sandbase.Params{
		"agency": "OECD",
		"id": "CL_SECTOR",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sdmx-oecd/codelist-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Codelist id, e.g. CL_SECTOR, CL_STANDARD_REVENUE, CL_AREA. Pattern: ^[A-Za-z0-9_@-]{1,120}$.  |
| `agency` | string | yes | Codelist agency, e.g. OECD, OECD.CTP.TPS, SDMX. Pattern: ^[A-Za-z0-9_.]{1,64}$.  |
| `cursor` | string |  | Cursor.  |
| `version` | string |  | Pattern: ^(latest\|[0-9]+(\.[0-9]+){0,2})$.  |
| `page_size` | number |  | Page size.  |

## Details

This API retrieves the code definitions, English labels, and hierarchical relationships for a specific SDMX codelist. It requires the codelist identifier and maintaining agency, with optional parameters to specify a version, page size, or cursor.

### Use cases

- Translate encoded dimension values retrieved from records into human-readable English labels.
- Construct parent-child taxonomy trees for sectoral, geographic, or financial classifications.
- Validate custom classification schemes against standardized OECD statistical definitions.
- Sync reference metadata into local database lookup tables for reporting dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sdmx-oecd/codelist-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "OECD", "id": "CL_SECTOR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | Yes | Codelist agency, e.g. OECD, OECD.CTP.TPS, SDMX. Pattern: ^[A-Za-z0-9_.]{1,64}$. |
| `cursor` | string | No | Cursor. |
| `id` | string | Yes | Codelist id, e.g. CL_SECTOR, CL_STANDARD_REVENUE, CL_AREA. Pattern: ^[A-Za-z0-9_@-]{1,120}$. |
| `page_size` | number | No | Page size. |
| `version` | string | No | Pattern: ^(latest/[0-9]+(\.[0-9]+){0,2})$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_id": "OECD",
  "attribution": "Source: OECD Data Explorer, https://data-explorer.oecd.org/ (SDMX API https://sdmx.oecd.org/public/rest/). OECD terms: https://www.oecd.org/en/about/terms-co...",
  "codelist_ref": "OECD:CL_SECTOR(1.3)",
  "codes": [
    {
      "code": "_Z",
      "name": "Not applicable",
      "parent": null
    }
  ],
  "count": 220,
  "id": "CL_SECTOR",
  "is_partial": false,
  "name": "Codelist for institutional sectors",
  "next_cursor": null,
  "observed_at_ms": 1798476785461,
  "retrieved_at": "2026-12-28T16:53:05Z",
  "source_url": "https://sdmx.oecd.org/public/rest/codelist/OECD/CL_SECTOR/latest",
  "total": 220,
  "version": "1.3"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency_id` | Identifier of the agency maintaining the codelist, such as OECD. |
| `id` | Identifier of the codelist, such as CL_SECTOR. |
| `name` | Human-readable English title describing the codelist. |
| `version` | Version string of the codelist definition. |
| `codes[].code` | Unique alphanumeric value representing a specific category or classification. |
| `codes[].name` | English label describing the code. |
| `codes[].parent` | Identifier of the parent code in the hierarchy, or null if it is a top-level item. |
| `count` | Number of code items returned in the current response page. |
| `total` | Total number of codes available across all pages for this codelist. |
| `next_cursor` | Pagination token to supply in subsequent requests, or null if no further pages exist. |

### Notes

- The `version` parameter accepts either 'latest' or an exact version string matching semantic patterns like `1.3`.
- When a codelist exceeds the `page_size`, pass the returned `next_cursor` value into the next request to iterate through remaining items.
- Use this API alongside [sdmx-oecd/records-list](records-list.md) to resolve dimensional codes into plain-language categories.
- Data comes from OECD Data Explorer SDMX API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sdmx-oecd/codelist-get.json`](../../../catalog/models/sdmx-oecd/codelist-get.json) · Store page: https://www.sandbase.ai/model/sdmx-oecd/codelist-get
