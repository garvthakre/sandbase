# eCFR (Code of Federal Regulations) Corrections API: pricing, parameters and code examples

`ecfr/corrections` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Fcorrections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To audit the published text of a title: what was wrong, where, and when it was fixed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fcorrections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fcorrections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/corrections", "title": "14"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/corrections', {'title': '14'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/corrections", {
  "title": "14"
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
	result, err := c.Run(ctx, "ecfr/corrections", sandbase.Params{
		"title": "14",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/corrections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Corrections whose error occurred on or before this date and was corrected on or after it (i.e. outstanding on the date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `title` | string |  | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$.  |
| `error_corrected_date` | string |  | Only corrections made on this exact date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns errata and corrections made to the Code of Federal Regulations by the Office of the Federal Register, including the corrective action taken, affected citations, and relevant publication dates. Requests require at least one filter: a CFR `title` number (1–50), a `date` to find errors active on that day, or an `error_corrected_date` for fixes made on a specific day. Supplying only `title` returns every recorded correction for that entire CFR title.

### Use cases

- Auditing historical publication errors and errata across a specific CFR title.
- Identifying all regulatory text corrections implemented on a single date using `error_corrected_date`.
- Checking which published regulatory errors were outstanding on a specific historical date during legal audits.
- Connecting errata entries directly to the correcting Federal Register notice via `fr_citation`.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/corrections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "14"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Corrections whose error occurred on or before this date and was corrected on or after it (i.e. outstanding on the date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `error_corrected_date` | string | No | Only corrections made on this exact date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `title` | string | No | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "corrections": [
    {
      "cfr_references": [
        {
          "cfr_reference": "14 CFR Part 21",
          "hierarchy": {
            "appendix": null,
            "chapter": "I",
            "part": "21",
            "section": null,
            "subchapter": "C",
            "subject_group": null,
            "subpart": null,
            "subtitle": null,
            "title": "14"
          },
          "url": "https://www.ecfr.gov/current/title-14/part-21"
        }
      ],
      "corrective_action": "Authority citation revised",
      "display_in_toc": false,
      "error_corrected": "2006-09-25",
      "error_occurred": "2006-09-01",
      "fr_citation": "71 FR 52258",
      "id": 96,
      "last_modified": "2021-12-22",
      "position": 1,
      "title": 14,
      "year": 2006
    }
  ],
  "count": 84,
  "filters": {
    "date": null,
    "error_corrected_date": null,
    "title": "14"
  },
  "observed_at_ms": 1798442099713,
  "source_url": "https://www.ecfr.gov/api/admin/v1/corrections.json?title=14"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of correction records matching the query parameters. |
| `corrections[].corrective_action` | Description of the editorial fix applied to the CFR, such as 'Authority citation revised' or 'Added'. |
| `corrections[].error_occurred` | Date the error was introduced into the CFR text, formatted as YYYY-MM-DD. |
| `corrections[].error_corrected` | Date the error was officially corrected in the CFR, formatted as YYYY-MM-DD. |
| `corrections[].fr_citation` | Federal Register citation associated with the correction, formatted as volume and page (e.g., '71 FR 52258'). |
| `corrections[].cfr_references[].cfr_reference` | Standard legal citation string for the affected CFR provision, such as '14 CFR Part 21'. |
| `corrections[].cfr_references[].hierarchy` | Structural placement of the corrected text, including chapter, subchapter, part, and section identifiers. |
| `corrections[].cfr_references[].url` | Direct URL to view the affected CFR section or part on ecfr.gov. |

### Notes

- Requests require at least one of `title`, `date`, or `error_corrected_date`.
- Date parameters must use the YYYY-MM-DD format; setting `date` returns errors that occurred on or before that date and were corrected on or after it.
- To view full regulatory text or examine changes over time for a referenced section, use [ecfr/section](section.md) or [ecfr/versions](versions.md).
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/corrections.json`](../../../catalog/models/ecfr/corrections.json) · Store page: https://www.sandbase.ai/model/ecfr/corrections
