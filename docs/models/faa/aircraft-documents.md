# FAA public records Aircraft Documents API: pricing, parameters and code examples

`faa/aircraft-documents` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Faircraft-documents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check recorded liens, security agreements or bills of sale on an aircraft.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Faircraft-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Faircraft-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/aircraft-documents", "n_number": "N637JB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/aircraft-documents', {'n_number': 'N637JB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/aircraft-documents", {
  "n_number": "N637JB"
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
	result, err := c.Run(ctx, "faa/aircraft-documents", sandbase.Params{
		"n_number": "N637JB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/aircraft-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `n_number` | string | yes | US registration with or without the N prefix, e.g. N637JB.  |

## Details

This API returns the FAA registry document index of recorded conveyances, security agreements, and liens associated with a specific aircraft. It requires a US registration N-number and accepts an optional page number for paginated results.

### Use cases

- Verifying whether an aircraft has active recorded liens or encumbrances prior to purchase.
- Auditing historical bills of sale and ownership conveyance records for a specific airframe.
- Confirming collateral filings and security interest registrations during aircraft financing reviews.
- Automating pre-closing title checks and legal clearance workflows for aviation escrow agents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/aircraft-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"n_number": "N637JB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `n_number` | string | Yes | US registration with or without the N prefix, e.g. N637JB. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "documents": [],
  "n_number": "N637JB",
  "observed_at_ms": 1798441140556,
  "page": 1,
  "pages": 0,
  "showing_from": 0,
  "showing_to": 0,
  "source_url": "https://registry.faa.gov/AircraftInquiry/Search/DocumentIndexResult?Colltxt=N637JB&Page=1",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of document records included in the current response page. |
| `n_number` | The queried US aircraft registration identifier. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the registry data was fetched. |
| `page` | Current page number of the returned results. |
| `pages` | Total count of result pages available for this registration. |
| `showing_from` | Row index of the first record displayed on this page. |
| `showing_to` | Row index of the final record displayed on this page. |
| `source_url` | Direct FAA Registry web URL for the underlying document inquiry search. |
| `total` | Total number of recorded documents on file for this N-number across all pages. |

### Notes

- Registration inputs accept values with or without the leading 'N' prefix (for example, 'N637JB' or '637JB').
- Many registered aircraft have no recorded liens or conveyances; an empty documents array with a total of 0 is an expected and valid response.
- Results paginate up to 50 records per page; increment the page parameter when pages exceeds 1.
- For general registration status, owner details, and engine specifications, query [faa/aircraft](aircraft.md).
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/aircraft-documents.json`](../../../catalog/models/faa/aircraft-documents.json) · Store page: https://www.sandbase.ai/model/faa/aircraft-documents
