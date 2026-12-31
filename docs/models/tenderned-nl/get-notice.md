# TenderNed Notice Details API: pricing, parameters and code examples

`tenderned-nl/get-notice` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Fget-notice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass `publication_id` from a search_notices row or the public URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/get-notice", "publication_id": "443070"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/get-notice', {'publication_id': '443070'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/get-notice", {
  "publication_id": "443070"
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
	result, err := c.Run(ctx, "tenderned-nl/get-notice", sandbase.Params{
		"publication_id": "443070",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.tenderned.nl/aankondigingen/overzicht/{publicatieId} URL (tabs, query strings and fragments are ignored).  |
| `publication_id` | string |  | TenderNed `publicatieId` of one notice version, e.g. `443070` (from a search_notices row or the public URL). Pattern: ^[0-9]{1,12}$.  |
| `include_related` | boolean |  | Also fetch /gerelateerd: the other publications of the same procedure.  |

## Details

This endpoint returns the full metadata for a single TenderNed procurement notice, including authority details, CPV classifications, procedures, deadlines, and reference identifiers. It requires either a numeric TenderNed publication ID or a direct TenderNed announcement URL. You can optionally include sibling publications to track related notices and rectifications across the same procurement procedure.

### Use cases

- Retrieve comprehensive metadata and submission deadlines for a specific procurement notice found via search.
- Obtain the official PDF export URL to review detailed tender specifications and lot structures.
- Track rectifications, prior notices, and award publications linked to an overarching procedure ID.
- Cross-reference Dutch public tenders against European notices using the TED publication number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication_id": "443070"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_related` | boolean | No | Also fetch /gerelateerd: the other publications of the same procedure. |
| `publication_id` | string | No | TenderNed `publicatieId` of one notice version, e.g. `443070` (from a search_notices row or the public URL). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted https://www.tenderned.nl/aankondigingen/overzicht/{publicatieId} URL (tabs, query strings and fragments are ignored). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "award_only_procedure": false,
  "awarded": false,
  "closing_date": "2026-10-29T13:00:00",
  "completed": false,
  "contract_nature": {
    "code": "OOP",
    "label": "Overheidsopdracht"
  },
  "contract_type": {
    "code": "D",
    "label": "Diensten"
  },
  "contracting_authority": "Gemeente Teylingen",
  "country": "NL",
  "cpv_codes": [
    {
      "code": "71300000",
      "label": "Dienstverlening door ingenieurs",
      "main": true
    }
  ],
  "days_until_closing": -1,
  "description": "Deze opdracht betreft de herinrichting van de drie dorpscentra van de gemeente Teylingen. Doelstelling van de nieuwe centrumplannen is om de drie centra toek...",
  "digital_submission": {
    "code": "TEN",
    "label": "TenderNed"
  },
  "early_termination": null,
  "form_code": "EF16",
  "form_type": "competition",
  "imported": false,
  "language": "nl",
  "latest_rectification_id": "443070",
  "legal_framework": {
    "code": "NAW",
    "label": "Aanbestedingswet 2012"
  },
  "notice_type": {
    "code": "REC",
    "label": "Rectificatie"
  },
  "nuts_codes": [
    {
      "code": "NL363",
      "label": "Agglomeratie Leiden en Bollenstreek"
    }
  ],
  "observed_at_ms": 1798476629127,
  "pdf_document_id": null,
  "pdf_url": "https://www.tenderned.nl/papi/tenderned-rs-tns/v2/publicaties/443070/pdf",
  "procedure": {
    "code": "OPE",
    "label": "Openbaar"
  },
  "procedure_id": 608893,
  "publication_date": "2026-10-05T17:16:00.720063",
  "publication_id": "443070",
  "publication_type_label": "Aankondiging van een opdracht - algemene richtlijn, standaardregeling",
  "reference_number": "HLT TEY 202605 PRJ-2600171",
  "related": null,
  "scope": {
    "code": "EU",
    "label": "Europees"
  },
  "source_url": "https://www.tenderned.nl/aankondigingen/overzicht/443070",
  "ted_number": "690542-2026",
  "time_zone": "Europe/Amsterdam",
  "title": "Uitwerking centrumplannen Teylingen"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | The unique identifier of the specific notice publication version as a numeric string. |
| `procedure_id` | The numeric identifier of the overall procurement procedure grouping related notices. |
| `contracting_authority` | The legal name of the public organization or entity issuing the tender. |
| `closing_date` | The submission deadline for the notice in ISO 8601 date-time format (Europe/Amsterdam). |
| `cpv_codes[].code` | The Common Procurement Vocabulary classification code indicating the nature of the procurement. |
| `nuts_codes[].code` | The NUTS regional classification code identifying the location of contract execution. |
| `pdf_url` | Direct link to download the complete official notice document as a PDF. |
| `ted_number` | The Tenders Electronic Daily identifier formatted as notice-year for European-scope tenders. |
| `latest_rectification_id` | The publication identifier of the most recent modification or correction to this notice. |

### Notes

- Identifiers can be supplied as a direct `publication_id` (digits up to 12 characters) or extracted from a standard TenderNed URL using `url`.
- Setting `include_related` to true performs an additional lookup to populate sibling notices and rectifications under the `related` field.
- Detailed award winners, lot values, and tender forms are only rendered in HTML or PDF; use `pdf_url` or fetch procedure files using [tenderned-nl/get-notice-documents](get-notice-documents.md).
- To discover notice identifiers across procurement categories, query [tenderned-nl/search-notices](search-notices.md).
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/get-notice.json`](../../../catalog/models/tenderned-nl/get-notice.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/get-notice
