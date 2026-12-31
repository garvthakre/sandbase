# GOV.UK Page Content API: pricing, parameters and code examples

`gov-uk/get-page` · data API · GOV.UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-uk%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read an official GOV.UK page verbatim with its dates and documents: a publication or consultation and its PDFs, a collection's document list, an HMRC manual section, foreign travel advice for a country, a recall…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-uk/get-page", "path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-uk/get-page', {'path': '/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-uk/get-page", {
  "path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229"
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
	result, err := c.Run(ctx, "gov-uk/get-page", sandbase.Params{
		"path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-uk/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a www.gov.uk page URL; a guide part URL selects that part. Pattern: ^https?://.  |
| `part` | string |  | Guide part slug, e.g. eligibility. Overrides a part in the path. Unknown parts are not_found.  |
| `path` | string |  | GOV.UK path, e.g. /government/consultations/gas-system-in-transition-security-of-supply or /universal-credit/eligibility (a guide part). search and list_product_safety_alerts return paths. Pattern: ^/?[A-Za-z0-9].  |
| `max_chars` | number |  | Truncate body_markdown to this many characters (default 20000).  |

## Details

The GOV.UK Get Page API retrieves the full content and metadata of a specific page from www.gov.uk. It accepts a site path or full URL, with optional controls for character limits and multi-part guide sections. The response includes Markdown-formatted body text, publication timestamps, change history, attached documents, and schema-specific metadata.

### Use cases

- Extract publication details and downloadable PDF links from consultation pages.
- Monitor official guidance or recall notices for changes by tracking update timestamps and change notes.
- Read individual sections of multi-part guides such as Universal Credit eligibility.
- Retrieve structured product safety alert attributes, including risk levels and corrective actions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-uk/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate body_markdown to this many characters (default 20000). |
| `part` | string | No | Guide part slug, e.g. eligibility. Overrides a part in the path. Unknown parts are not_found. |
| `path` | string | No | GOV.UK path, e.g. /government/consultations/gas-system-in-transition-security-of-supply or /universal-credit/eligibility (a guide part). search and list_product_safety_alerts return paths. Pattern: ^/?[A-Za-z0-9]. |
| `url` | string | No | Alternatively a www.gov.uk page URL; a guide part URL selects that part. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://www.gov.uk/api/content/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229",
  "attachments": [
    {
      "attachment_type": "file",
      "command_paper_number": null,
      "content_type": "application/pdf",
      "file_size": null,
      "filename": null,
      "id": "b2d78ec5-0c6b-4105-a1dd-e5ea88cdd17a",
      "isbn": null,
      "number_of_pages": null,
      "role": null,
      "title": "Link to product image and PDF",
      "url": "https://assets.publishing.service.gov.uk/media/6b2d09dfcca583e1904cd457/2612-0229-product-safety-report-careline365-james-inhome-locator.pdf"
    }
  ],
  "body_chars": 2185,
  "body_markdown": "## Summary\n\nProduct: JAMES In-Home Locators\n\nHazard: The product presents a risk of fire as electrical failures may occur during use.\n\nCorrective action: Con...",
  "body_truncated": false,
  "change_history": [
    {
      "at": "2026-12-24T12:03:22Z",
      "note": "First published."
    }
  ],
  "collection_groups": null,
  "consultation": null,
  "content_id": "117aa959-6f43-45d2-993d-a75a047c235b",
  "description": "Product Safety Report for JAMES In-Home Locators presenting a risk of fire.",
  "document_type": "product_safety_alert_report_recall",
  "first_published_at": "2026-12-24T12:03:22+00:00",
  "latest_change_note": {
    "at": "2026-12-24T12:03:22Z",
    "note": "First published."
  },
  "licence": "Open Government Licence v3.0 (most GOV.UK content; a page names any exception): https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "links": [
    {
      "text": "Skip past table 1",
      "url": "https://www.gov.uk/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229#table-skip-1"
    }
  ],
  "locale": "en",
  "manual": null,
  "metadata": {
    "product_alert_type": "product-safety-report",
    "product_category": "electrical-appliances-equipment",
    "product_measure_type": [
      "warning-consumers-of-risks"
    ],
    "product_recall_alert_date": "2026-12-24",
    "product_risk_level": "not-provided"
  },
  "observed_at_ms": 1798442473562,
  "organisations": [
    {
      "acronym": null,
      "slug": "office-for-product-safety-and-standards",
      "title": "Office for Product Safety and Standards",
      "url": "https://www.gov.uk/government/organisations/office-for-product-safety-and-standards"
    }
  ],
  "part": null,
  "parts": [],
  "path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229",
  "product_information": [
    {
      "label": "Type",
      "value": "Electrical appliances and equipment - Personal Alarm/Safety Device"
    }
  ],
  "public_updated_at": "2026-12-24T12:03:22+00:00",
  "redirected_from": null,
  "requested_path": "/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229",
  "schema_name": "specialist_document",
  "section_groups": [],
  "title": "Product Safety Report: JAMES In-Home Locators (2612-0229)",
  "travel_advice": null,
  "url": "https://www.gov.uk/product-safety-alerts-reports-recalls/product-safety-report-james-in-home-locators-2612-0229",
  "withdrawn": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `path` | The relative URL path of the retrieved GOV.UK page. |
| `title` | The official main title of the page. |
| `document_type` | The GOV.UK document type classification, such as specialist document or recall report. |
| `first_published_at` | The ISO 8601 timestamp representing when the page was first published. |
| `public_updated_at` | The ISO 8601 timestamp representing the most recent public update to the page. |
| `body_markdown` | The complete page body content converted to Markdown format. |
| `body_truncated` | A boolean indicating whether body_markdown was shortened to stay within max_chars. |
| `attachments[].url` | The direct download URL for an attached document or media file. |
| `change_history[].note` | The description of an update made to the page at the associated timestamp. |
| `organisations[].title` | The name of the government organisation responsible for publishing the page. |

### Notes

- Provide either `path` or `url` to identify the target page; paths can be discovered using [gov-uk/search](search.md) or [gov-uk/list-product-safety-alerts](list-product-safety-alerts.md).
- Use `part` or a part-specific path to select an individual section of multi-part guides and foreign travel advice.
- The `body_markdown` field defaults to a 20,000 character limit unless adjusted with the `max_chars` parameter.
- Redirected paths are followed automatically, while invalid paths or unknown guide parts return a not found response.
- Data comes from GOV.UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-uk/get-page.json`](../../../catalog/models/gov-uk/get-page.json) · Store page: https://www.sandbase.ai/model/gov-uk/get-page
