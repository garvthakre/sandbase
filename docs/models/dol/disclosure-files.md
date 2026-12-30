# US DOL Labor Certification Disclosure Files API: pricing, parameters and code examples

`dol/disclosure-files` · data API · US DOL Labor Certification · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-dol-labor-certification.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dol%2Fdisclosure-files#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find which fiscal years and quarters are available before searching, or get the official file URL for a program and period.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fdisclosure-files#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fdisclosure-files#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dol/disclosure-files"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dol/disclosure-files', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dol/disclosure-files", {});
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
	result, err := c.Run(ctx, "dol/disclosure-files", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dol/disclosure-files` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Only this kind: disclosure, worksites, appendix_a, appendix_b, appendix_c, appendix_d, addendum_a, addendum_b_housing, addendum_b_employment.  |
| `program` | string |  | Only this program.  |
| `fiscal_year` | number |  | Only this fiscal year.  |

## Details

This API lists official Office of Foreign Labor Certification (OFLC) disclosure files published by the U.S. Department of Labor. It accepts optional filters for fiscal year, file kind, and visa program. It returns file metadata, direct download URLs, search compatibility flags, and the most recently released reporting period per program.

### Use cases

- Verify which fiscal years and quarters are currently published before querying [dol/search-filings](search-filings.md).
- Obtain direct download links to official raw Excel and data files for specific programs such as PERM or LCA.
- Identify supplementary dataset files such as worksite lists or program-specific addenda.
- Track the latest available reporting periods across DOL foreign labor certification programs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dol/disclosure-files" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fiscal_year` | number | No | Only this fiscal year. |
| `kind` | string | No | Only this kind: disclosure, worksites, appendix_a, appendix_b, appendix_c, appendix_d, addendum_a, addendum_b_housing, addendum_b_employment. |
| `program` | string | No | Only this program. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 210,
  "files": [
    {
      "fiscal_year": 2026,
      "kind": "disclosure",
      "name": "PERM_Disclosure_Data_FY2026_Q4.xlsx",
      "period": "FY2026 Q4",
      "program": "perm",
      "program_name": "PERM permanent labor certifications",
      "quarter": 4,
      "searchable": true,
      "url": "https://www.dol.gov/media/PERM_Disclosure_Data_FY2026_Q4.xlsx",
      "variant": null
    }
  ],
  "latest": {
    "lca": "FY2026 Q4",
    "perm": "FY2026 Q4",
    "pw": "FY2026 Q4"
  },
  "note": "Each file is cumulative for its fiscal year (October to September) per OFLC; records are unique by case number at the most recent determination. searchable f...",
  "source": {
    "license": "U.S. Government work; public domain (DOL web policies: https://www.dol.gov/general/aboutdol/copyright). Values are employer-reported as published by OFLC.",
    "name": "U.S. Department of Labor, Employment and Training Administration, Office of Foreign Labor Certification (OFLC) disclosure data",
    "publisher": "U.S. Department of Labor",
    "url": "https://www.dol.gov/agencies/eta/foreign-labor/performance"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of file records returned matching the query criteria. |
| `files[].name` | The standard filename of the disclosure spreadsheet or document. |
| `files[].program` | The short code representing the labor program, such as perm, pw, or lca. |
| `files[].kind` | The dataset type, such as disclosure, worksites, appendix, or addendum. |
| `files[].period` | The fiscal year and quarter represented by the file, formatted as 'FY' followed by year and quarter (e.g., 'FY2026 Q4'). |
| `files[].searchable` | A boolean indicating whether the file contents can be indexed and queried by associated search tools. |
| `files[].url` | The direct HTTP/HTTPS link to download the file from the Department of Labor website. |
| `latest` | A key-value map showing the most recent reporting period published for each primary program. |
| `source.url` | The URL of the official DOL performance data webpage where the files originate. |

### Notes

- Filter by `fiscal_year` (integer), `program` (e.g., 'lca', 'perm'), or `kind` (e.g., 'disclosure', 'worksites'); an empty request body returns all tracked files.
- Files are cumulative for each fiscal year, meaning later quarters supersede earlier data within the same year.
- Use this catalog to locate periods and programs before running individual searches in [dol/case](case.md) or [dol/search-filings](search-filings.md).
- Data comes from US DOL Labor Certification and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dol/disclosure-files.json`](../../../catalog/models/dol/disclosure-files.json) · Store page: https://www.sandbase.ai/model/dol/disclosure-files
