# Federal Register Search Documents API: pricing, parameters and code examples

`federalregister/search-documents` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fsearch-documents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding rules, proposed rules and notices on a subject or from an agency, monitoring open comment periods (`comment_date_from` = today) or listing what an agency published in a date window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fsearch-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fsearch-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/search-documents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/search-documents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/search-documents", {});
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
	result, err := c.Run(ctx, "federalregister/search-documents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/search-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rin` | string |  | Regulation Identifier Number (e.g. `1653-AB01`). Pattern: ^[0-9]{4}-[A-Z0-9]{4}$.  |
| `page` | number |  | Page number; the site caps every query at 50 pages, narrow by date to go deeper.  |
| `term` | string |  | Full-text search term; the site's boolean grammar (`\|`, `-`, quotes) is passed through.  |
| `order` | string |  | Sort order; the site defaults to relevance for a term and newest otherwise.  |
| `types` | array |  | RULE (final rule), PRORULE (proposed rule), NOTICE, PRESDOCU.  |
| `cursor` | string |  | Continuation from a previous result (`next_cursor`). When set, every other property must be absent.  |
| `neural` | boolean |  | Use the site's semantic (neural) ranking instead of keyword matching. Counts and order differ between the two modes; default false for determinism.  |
| `topics` | array |  | CFR indexing topic slugs (`aircraft`, `air-pollution-control`).  |
| `agencies` | array |  | Agency slugs (`federal-aviation-administration`); see `agencies`.  |
| `cfr_part` | string |  | CFR part or part range (`107`, `1-50`). Pattern: ^[0-9]+(-[0-9]+)?$.  |
| `per_page` | number |  | Results per page (default 20).  |
| `sections` | array |  | federalregister.gov sections: business-and-industry, environment, health-and-public-welfare, money, science-and-technology, world.  |
| `cfr_title` | number |  | CFR title affected; required when `cfr_part` is set.  |
| `docket_id` | string |  | Agency docket number (e.g. `ICEB-2026-0100`).  |
| `presidents` | array |  | Signing president slugs (`donald-trump`, `joe-biden`, `barack-obama`, ...).  |
| `near_within` | number |  | Miles from `near_location` (default 25 on the site).  |
| `significant` | boolean |  | Deemed significant under EO 12866 (true) or not (false).  |
| `near_location` | string |  | Location search: ZIP code or `City, ST`.  |
| `comment_date_to` | string |  | Comment period closes on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `comment_date_from` | string |  | Comment period closes on or after (YYYY-MM-DD): open comment periods when set to today. Undocumented but served by the site's own search. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `effective_date_to` | string |  | Effective on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `effective_date_from` | string |  | Effective on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_on` | string |  | Exact publication date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_to` | string |  | Published on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_from` | string |  | Published on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_year` | number |  | Published in this year.  |
| `presidential_document_types` | array |  | Presidential document subtype; only meaningful with `types: ["PRESDOCU"]`.  |

## Details

Searches Federal Register documents published since 1994, returning metadata such as document titles, types, affected agencies, publication dates, and full-text excerpts. All search parameters are optional, allowing queries by keyword terms, agency slugs, publication dates, comment windows, or regulatory identifiers like RIN and CFR references.

### Use cases

- Track active proposed rules by filtering for comment periods closing on or after the current date.
- Retrieve all notices, rules, and executive orders published by a specific agency within a defined calendar year.
- Find regulatory documents impacting specific Code of Federal Regulations titles and parts.
- Search historical documents tied to specific agency docket IDs or Regulation Identifier Numbers (RIN).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/search-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agencies` | array<string> | No | Agency slugs (`federal-aviation-administration`); see `agencies`. |
| `cfr_part` | string | No | CFR part or part range (`107`, `1-50`). Pattern: ^[0-9]+(-[0-9]+)?$. |
| `cfr_title` | number | No | CFR title affected; required when `cfr_part` is set. |
| `comment_date_from` | string | No | Comment period closes on or after (YYYY-MM-DD): open comment periods when set to today. Undocumented but served by the site's own search. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `comment_date_to` | string | No | Comment period closes on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `cursor` | string | No | Continuation from a previous result (`next_cursor`). When set, every other property must be absent. |
| `docket_id` | string | No | Agency docket number (e.g. `ICEB-2026-0100`). |
| `effective_date_from` | string | No | Effective on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `effective_date_to` | string | No | Effective on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `near_location` | string | No | Location search: ZIP code or `City, ST`. |
| `near_within` | number | No | Miles from `near_location` (default 25 on the site). |
| `neural` | boolean | No | Use the site's semantic (neural) ranking instead of keyword matching. Counts and order differ between the two modes; default false for determinism. |
| `order` | string | No | Sort order; the site defaults to relevance for a term and newest otherwise. |
| `page` | number | No | Page number; the site caps every query at 50 pages, narrow by date to go deeper. |
| `per_page` | number | No | Results per page (default 20). |
| `presidential_document_types` | array<string> | No | Presidential document subtype; only meaningful with `types: ["PRESDOCU"]`. |
| `presidents` | array<string> | No | Signing president slugs (`donald-trump`, `joe-biden`, `barack-obama`, ...). |
| `publication_date_from` | string | No | Published on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `publication_date_on` | string | No | Exact publication date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `publication_date_to` | string | No | Published on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `publication_date_year` | number | No | Published in this year. |
| `rin` | string | No | Regulation Identifier Number (e.g. `1653-AB01`). Pattern: ^[0-9]{4}-[A-Z0-9]{4}$. |
| `sections` | array<string> | No | federalregister.gov sections: business-and-industry, environment, health-and-public-welfare, money, science-and-technology, world. |
| `significant` | boolean | No | Deemed significant under EO 12866 (true) or not (false). |
| `term` | string | No | Full-text search term; the site's boolean grammar (`/`, `-`, quotes) is passed through. |
| `topics` | array<string> | No | CFR indexing topic slugs (`aircraft`, `air-pollution-control`). |
| `types` | array<string> | No | RULE (final rule), PRORULE (proposed rule), NOTICE, PRESDOCU. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10000,
  "description": "All Documents",
  "is_neural": false,
  "next_cursor": "https://www.federalregister.gov/api/v1/documents?fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=type&fields%5B%5D=subtype&fields%5B%5D=abstract...",
  "observed_at_ms": 1798437654203,
  "page": 1,
  "per_page": 20,
  "results": [
    {
      "abstract": "In this document, the Federal Communications Commission (FCC or Commission) adopted a Fourth Notice of Proposed Rulemaking that seeks comment on a proposed f...",
      "action": "Proposed rule.",
      "agencies": [
        {
          "id": 161,
          "name": "Federal Communications Commission",
          "parent_id": null,
          "raw_name": "FEDERAL COMMUNICATIONS COMMISSION",
          "slug": "federal-communications-commission",
          "url": "https://www.federalregister.gov/agencies/federal-communications-commission"
        }
      ],
      "citation": "91 FR 86120",
      "comments_close_on": "2027-03-29",
      "docket_ids": [
        "GN Docket No. 13-111"
      ],
      "document_number": "2026-26380",
      "effective_on": "2027-02-26",
      "excerpts": "In this document, the Federal Communications Commission (FCC or Commission) adopted a Fourth Notice of Proposed Rulemaking that seeks comment on a proposed f...",
      "executive_order_number": null,
      "html_url": "https://www.federalregister.gov/documents/2026/12/28/2026-26380/promoting-technological-solutions-to-combat-contraband-wireless-device-use-in-correctional",
      "pdf_url": "https://www.govinfo.gov/content/pkg/FR-2026-12-28/pdf/2026-26380.pdf",
      "public_inspection_pdf_url": "https://public-inspection.federalregister.gov/2026-26380.pdf?1798033529",
      "publication_date": "2026-12-28",
      "regulation_id_numbers": [],
      "significant": null,
      "signing_date": null,
      "subtype": null,
      "title": "Promoting Technological Solutions To Combat Contraband Wireless Device Use in Correctional Facilities",
      "type": "Proposed Rule"
    }
  ],
  "source_url": "https://www.federalregister.gov/api/v1/documents.json?fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=type&fields%5B%5D=subtype&fields%5B%5D=abs...",
  "total_pages": 500
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of documents matching the search criteria across all pages. |
| `next_cursor` | Opaque URL string used as the cursor parameter to fetch the next page of results. |
| `results[].document_number` | Unique identifier assigned to the document by the Federal Register. |
| `results[].citation` | Official Federal Register citation specifying the volume and page number (e.g., '91 FR 86120'). |
| `results[].type` | Publication classification, such as 'Proposed Rule', 'Rule', 'Notice', or 'Presidential Document'. |
| `results[].publication_date` | Date the document was published in the Federal Register, formatted as YYYY-MM-DD. |
| `results[].comments_close_on` | Deadline for public comments on the document, formatted as YYYY-MM-DD, or null if not applicable. |
| `results[].agencies[].slug` | URL-safe identifier string for the publishing agency, matching the slugs used in [federalregister/agencies](agencies.md). |
| `results[].docket_ids` | Array of agency docket numbers associated with the regulatory proceeding. |
| `results[].pdf_url` | Direct URL to download the official published version as a PDF on GovInfo. |

### Notes

- When using cursor-based pagination with `cursor`, all other search parameters must be omitted from the request.
- Standard page-number queries via `page` are capped at 50 pages; use narrower date ranges or `cursor` to access deeper result sets.
- Setting `cfr_part` requires `cfr_title` to be provided as well.
- Use document numbers from the search results to fetch full document metadata and text via [federalregister/get-document](get-document.md) or [federalregister/get-document-text](get-document-text.md).
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/search-documents.json`](../../../catalog/models/federalregister/search-documents.json) · Store page: https://www.sandbase.ai/model/federalregister/search-documents
