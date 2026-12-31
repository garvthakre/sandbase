# GOV.UK Manual Contents API: pricing, parameters and code examples

`gov-uk/get-manual` · data API · GOV.UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-uk%2Fget-manual#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse an HMRC internal manual or a guidance manual's contents, find the section to read with get_page, or see what changed in a manual recently.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Fget-manual#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Fget-manual#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-uk/get-manual", "path": "/hmrc-internal-manuals/inheritance-tax-manual"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-uk/get-manual', {'path': '/hmrc-internal-manuals/inheritance-tax-manual'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-uk/get-manual", {
  "path": "/hmrc-internal-manuals/inheritance-tax-manual"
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
	result, err := c.Run(ctx, "gov-uk/get-manual", sandbase.Params{
		"path": "/hmrc-internal-manuals/inheritance-tax-manual",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-uk/get-manual` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a www.gov.uk manual, section or /updates URL. Pattern: ^https?://.  |
| `path` | string |  | Manual path or slug, e.g. /hmrc-internal-manuals/inheritance-tax-manual, inheritance-tax-manual (an HMRC manual slug) or /guidance/tax-agents-handbook; a section path selects its manual. Pattern: ^/?[A-Za-z0-9].  |
| `limit` | number |  | Change notes per page, 1 to 100 (default 20).  |
| `cursor` | string |  | next_cursor from an earlier call (a result offset). Pattern: ^[0-9]+$.  |

## Details

This API retrieves content and structure for GOV.UK manuals, including HMRC internal manuals and general guidance manuals. It returns manual metadata, organisation details, section hierarchies, and paginated change notes. Requests require either a manual path slug or a full GOV.UK URL.

### Use cases

- Navigate the structural hierarchy and child sections of an HMRC internal tax manual.
- Retrieve section paths to fetch detailed guidance content via the get_page endpoint.
- Monitor recent regulatory updates and editorial revisions published across a specific manual.
- Resolve a section URL back to its top-level manual metadata and organisation information.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-uk/get-manual" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/hmrc-internal-manuals/inheritance-tax-manual"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from an earlier call (a result offset). Pattern: ^[0-9]+$. |
| `limit` | number | No | Change notes per page, 1 to 100 (default 20). |
| `path` | string | No | Manual path or slug, e.g. /hmrc-internal-manuals/inheritance-tax-manual, inheritance-tax-manual (an HMRC manual slug) or /guidance/tax-agents-handbook; a section path selects its manual. Pattern: ^/?[A-Za-z0-9]. |
| `url` | string | No | Alternatively a www.gov.uk manual, section or /updates URL. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://www.gov.uk/api/content/hmrc-internal-manuals/inheritance-tax-manual",
  "body_markdown": null,
  "change_notes": [
    {
      "change_note": "Revising guidance within the IHT manual in advance of APR/BPR changes after 7th April 2026",
      "path": "/hmrc-internal-manuals/inheritance-tax-manual/ihtm04313",
      "published_at": "2026-04-07T00:00:00Z",
      "section_id": "IHTM04313",
      "title": "Para 3 & 4/Schedule A1/IHTA84 relevant loan examples",
      "url": "https://www.gov.uk/hmrc-internal-manuals/inheritance-tax-manual/ihtm04313"
    }
  ],
  "description": "Guidance on the assessment, collection and accounting of Inheritance Tax.",
  "document_type": "hmrc_manual",
  "first_published_at": "2016-03-20T09:11:30+00:00",
  "licence": "Open Government Licence v3.0 (most GOV.UK content; a page names any exception): https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "next_cursor": "20",
  "observed_at_ms": 1798442472187,
  "organisations": [
    {
      "acronym": "HMRC",
      "slug": "hm-revenue-customs",
      "title": "HM Revenue & Customs",
      "url": "https://www.gov.uk/government/organisations/hm-revenue-customs"
    }
  ],
  "path": "/hmrc-internal-manuals/inheritance-tax-manual",
  "public_updated_at": "2026-04-07T01:00:00+01:00",
  "section_groups": [
    {
      "sections": [
        {
          "description": null,
          "path": "/hmrc-internal-manuals/inheritance-tax-manual/ihtm01000",
          "section_id": "IHTM01000",
          "title": "Inheritance Tax in HMRC: contents",
          "url": "https://www.gov.uk/hmrc-internal-manuals/inheritance-tax-manual/ihtm01000"
        }
      ],
      "title": null
    }
  ],
  "title": "Inheritance Tax Manual",
  "total_change_notes": 1460,
  "updates_url": "https://www.gov.uk/hmrc-internal-manuals/inheritance-tax-manual/updates",
  "url": "https://www.gov.uk/hmrc-internal-manuals/inheritance-tax-manual"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official title of the manual. |
| `document_type` | The classification of the publication, such as hmrc_manual. |
| `public_updated_at` | ISO 8601 timestamp indicating when the manual was last updated publicly. |
| `organisations[].title` | Name of the government department or agency responsible for publishing the manual. |
| `section_groups[].sections[].section_id` | The internal reference code assigned to a specific subsection. |
| `section_groups[].sections[].path` | The relative site path for an individual section within the manual. |
| `change_notes[].change_note` | Description of the editorial revision made to a specific section. |
| `change_notes[].published_at` | ISO 8601 timestamp recording when the section change note was published. |
| `total_change_notes` | Total count of recorded updates and change notes available for this manual. |
| `next_cursor` | Pagination token used as the cursor parameter to fetch the next set of change notes. |

### Notes

- Accepts a relative manual path, an individual section path, a raw HMRC manual slug, or a full GOV.UK URL.
- Change notes are returned in reverse chronological order and paginated using the cursor parameter alongside limit (1 to 100, default 20).
- Individual section bodies are not included in the response; use the returned section paths with [gov-uk/get-page](get-page.md) to retrieve full section text.
- Data comes from GOV.UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-uk/get-manual.json`](../../../catalog/models/gov-uk/get-manual.json) · Store page: https://www.sandbase.ai/model/gov-uk/get-manual
