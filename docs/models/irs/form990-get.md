# IRS Form990 Get API: pricing, parameters and code examples

`irs/form990-get` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fform990-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one return (a funder's 990-PF with its grants and application info, or a 990 with Schedule I) when the OBJECT_ID is known from the index CSV, a list page or a TEOS link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/form990-get", "object_id": "202602059349200000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/form990-get', {'object_id': '202602059349200000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/form990-get", {
  "object_id": "202602059349200000"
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
	result, err := c.Run(ctx, "irs/form990-get", sandbase.Params{
		"object_id": "202602059349200000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/form990-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `batch` | string |  | Where to look first. The index CSV labels 05B rows as 05A, so a miss in the hinted batch falls through to the year's other batches. Pattern: ^[A-Za-z0-9_-]{6,64}$.  |
| `object_id` | string | yes | 18-digit OBJECT_ID (zip member stem; digits 1-4 are the filing year). Pattern: ^[0-9]{18}$.  |

## Details

This API retrieves a single IRS Form 990 tax return by its 18-digit object ID. It extracts and parses the underlying XML filing into structured data, returning organization details, tax periods, and grant information. An optional batch identifier can be provided to optimize the search across filing archives.

### Use cases

- Retrieve the full parsed contents of a specific Form 990-PF filing discovered through an IRS index file.
- Look up grant distribution records and application guidelines for a specific foundation using its object ID.
- Verify organization address and EIN data against an electronic filing reference ID obtained from [irs/form990-list](form990-list.md).
- Inspect Schedule I or private foundation attachments for an identified non-profit tax return.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/form990-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"object_id": "202602059349200000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `batch` | string | No | Where to look first. The index CSV labels 05B rows as 05A, so a miss in the hinted batch falls through to the year's other batches. Pattern: ^[A-Za-z0-9_-]{6,64}$. |
| `object_id` | string | Yes | 18-digit OBJECT_ID (zip member stem; digits 1-4 are the filing year). Pattern: ^[0-9]{18}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_info": null,
  "batch": "2026_TEOS_XML_08A",
  "form": "990EZ",
  "funder": {
    "address": {
      "city": "AGUA DULCE",
      "country": "US",
      "line1": "33325 BARBER RD",
      "line2": null,
      "postal_code": "91390",
      "state": "CA"
    },
    "ein": "922860624",
    "name": "ANTELOPE VALLEY BOOTS ON THE GROUND ALLIANCE",
    "state": "CA"
  },
  "grants_paid": [],
  "member_name": "202602059349200000_public.xml",
  "object_id": "202602059349200000",
  "pf": null,
  "publication_id": "2026_TEOS_XML_08A@12c20342-65b9948927a78",
  "retrieved_at": "2026-12-28T06:58:02Z",
  "return_ts": "2026-07-23T21:23:48-07:00",
  "return_type": "990EZ",
  "return_version": "2025v4.1",
  "schedule_i": null,
  "source_record_id": "202602059349200000",
  "source_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_08A.zip#202602059349200000_public.xml",
  "tax_period_begin": "2025-01-01",
  "tax_period_end": "2025-12-31",
  "tax_year": "2025",
  "total_grants_paid": null,
  "year": 2026,
  "zip_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_08A.zip"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `object_id` | The unique 18-digit identifier for the filing where the first four digits represent the filing year. |
| `form` | The specific IRS form variant filed by the organization, such as 990, 990EZ, or 990PF. |
| `funder.ein` | The 9-digit Employer Identification Number of the filing organization. |
| `funder.name` | The legal name of the filing organization. |
| `funder.address.line1` | The primary street address of the filing organization. |
| `tax_year` | The four-digit calendar tax year covered by the return. |
| `return_ts` | The ISO 8601 timestamp with timezone offset indicating when the return was submitted or processed. |
| `source_url` | The direct URL to the source ZIP archive containing the return XML, including the fragment identifier for the member file. |
| `grants_paid` | A list of grant records disbursed during the tax period, empty if none were reported on this form type. |
| `batch` | The archive batch name where the filing XML file was located. |

### Notes

- The `object_id` parameter must be an 18-digit string where the first four digits indicate the filing year.
- Providing the optional `batch` string speeds up retrieval by designating which archive to search first before checking other batches for that year.
- To discover valid `object_id` values across bulk filings, use [irs/form990-list](form990-list.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/form990-get.json`](../../../catalog/models/irs/form990-get.json) · Store page: https://www.sandbase.ai/model/irs/form990-get
