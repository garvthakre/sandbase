# FDA Records Orange Book API: pricing, parameters and code examples

`fda/records-orange-book` · data API · FDA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fda.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fda%2Frecords-orange-book#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search FDA Orange Book records for TE codes, RLD status, patents, and exclusivities by drug trade name, active ingredient, or application number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fda%2Frecords-orange-book#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fda%2Frecords-orange-book#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fda/records-orange-book", "application_number": "NDA020702"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fda/records-orange-book', {'application_number': 'NDA020702'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fda/records-orange-book", {
  "application_number": "NDA020702"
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
	result, err := c.Run(ctx, "fda/records-orange-book", sandbase.Params{
		"application_number": "NDA020702",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fda/records-orange-book` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `skip` | number |  | Skip.  |
| `limit` | number |  | Products per page, ordered by application then product number.  |
| `ingredient` | string |  | Active ingredient words, e.g. tirzepatide or atorvastatin calcium; matches ingredient names containing them. Pattern: ^[^"\\]+$.  |
| `trade_name` | string |  | Proprietary name words, e.g. Lipitor. Pattern: ^[^"\\]+$.  |
| `application_number` | string |  | Orange Book application, e.g. NDA020702, ANDA076477 or 020702; returns every product of that application. No match is not_found. Pattern: ^(NDA\|ANDA\|N\|A)?[0-9]{6}$.  |

## Details

This API retrieves FDA Orange Book drug product records, including therapeutic equivalence (TE) codes, Reference Listed Drug (RLD) status, and approval dates. It also returns listed patents, patent use codes, and regulatory exclusivities along with their expiration dates. Queries accept an application number, active ingredient name, or trade name.

### Use cases

- Verify therapeutic equivalence ratings and reference standard designations for generic drug substitution.
- Check drug patent expiration dates and patent use codes to model generic entry timelines.
- Track active regulatory exclusivity periods attached to specific approved brand products.
- Retrieve every approved dosage form, strength, and product line item under a specific NDA.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fda/records-orange-book" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"application_number": "NDA020702"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `application_number` | string | No | Orange Book application, e.g. NDA020702, ANDA076477 or 020702; returns every product of that application. No match is not_found. Pattern: ^(NDA/ANDA/N/A)?[0-9]{6}$. |
| `ingredient` | string | No | Active ingredient words, e.g. tirzepatide or atorvastatin calcium; matches ingredient names containing them. Pattern: ^[^"\\]+$. |
| `limit` | number | No | Products per page, ordered by application then product number. |
| `skip` | number | No | Skip. |
| `trade_name` | string | No | Proprietary name words, e.g. Lipitor. Pattern: ^[^"\\]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "disclaimer": "Do not rely on openFDA to make decisions regarding medical care. While we make every effort to ensure that data is accurate, you should assume all results ar...",
  "last_updated": "2026-12-11",
  "next_skip": null,
  "observed_at_ms": 1797263104906,
  "orange_book_file": {
    "file_name": "EOBZIP_2026_11.zip",
    "last_modified": "Fri, 11 Dec 2026 17:28:09 GMT",
    "source_url": "https://www.fda.gov/media/76860/download"
  },
  "pagination_truncated": false,
  "products": [
    {
      "applicant": "UPJOHN",
      "applicant_full_name": "UPJOHN MANUFACTURING IRELAND UNLTD",
      "application_number": "NDA020702",
      "approval_date": "1996-12-17",
      "approved_prior_to_1982": false,
      "dosage_form": "TABLET",
      "exclusivities": [],
      "ingredients": [
        {
          "name": "ATORVASTATIN CALCIUM",
          "strength": "EQ 10MG BASE"
        }
      ],
      "marketing_status": "HUMAN PRESCRIPTION DRUG",
      "orange_book_url": "https://www.accessdata.fda.gov/scripts/cder/ob/patent_info.cfm?Product_No=001&Appl_No=020702&Appl_type=N",
      "patents": [],
      "product_number": "001",
      "reference_listed_drug": true,
      "reference_standard": false,
      "route": "ORAL",
      "te_codes": [
        "AB"
      ],
      "trade_name": "LIPITOR"
    }
  ],
  "skip": 0,
  "source_url": "https://api.fda.gov/drug/orangebook.json?search=products.application_number%3A%22020702%22+AND+products.application_type%3A%22N%22&sort=products.application_...",
  "total_matching": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].application_number` | The FDA application identifier, formatted with the application type prefix and a six-digit number (e.g., NDA020702). |
| `products[].product_number` | The three-digit sequence number identifying a specific strength or formulation within the application. |
| `products[].approval_date` | The date FDA approved the product, formatted as YYYY-MM-DD. |
| `products[].te_codes[]` | Therapeutic equivalence evaluation codes assigned by the FDA, such as AB. |
| `products[].reference_listed_drug` | Boolean flag indicating whether the FDA considers this product the reference listed drug for generic equivalence. |
| `products[].reference_standard` | Boolean flag indicating whether this specific drug product is the reference standard selected for bioequivalence studies. |
| `products[].ingredients[].strength` | The potency and dosage strength of the active ingredient, such as EQ 10MG BASE. |
| `total_matching` | The total number of product records matching the query parameters. |

### Notes

- Accepts searches by application_number (pattern `^(NDA|ANDA|N|A)?[0-9]{6}$`), ingredient, or trade_name.
- Abbreviated New Drug Applications (ANDAs) do not carry patent listings, and biologics are not recorded here; consult [fda/biologics-purple-book](biologics-purple-book.md) for biological products.
- Use limit and skip to paginate through matching products, monitoring next_skip to determine if more pages exist.
- Listed patents represent applicant submissions to the FDA and are not administrative findings on patent validity or infringement.
- Data comes from FDA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fda/records-orange-book.json`](../../../catalog/models/fda/records-orange-book.json) · Store page: https://www.sandbase.ai/model/fda/records-orange-book
