# GovInfo Uscode Section Versions API: pricing, parameters and code examples

`govinfo/uscode-section-versions` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fuscode-section-versions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trace how a section's codified text location evolved across editions, or pick an edition year before calling `uscode_section` or `document_text`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fuscode-section-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fuscode-section-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/uscode-section-versions", "section": "2256", "title": 18}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/uscode-section-versions', {'section': '2256', 'title': 18})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/uscode-section-versions", {
  "section": "2256",
  "title": 18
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
	result, err := c.Run(ctx, "govinfo/uscode-section-versions", sandbase.Params{
		"section": "2256",
		"title": 18,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/uscode-section-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `title` | number | yes | Title.  |
| `section` | string | yes | Pattern: ^[0-9][0-9A-Za-z.\-]{0,19}$.  |

## Details

This API returns the version history of a United States Code section across all GovInfo editions from 1994 onward, ordered newest first. It requires a numeric U.S. Code title and a section identifier. Each entry includes the edition year, identifiers, headings, document hierarchy lines, and direct URLs for details, HTML, and PDF formats.

### Use cases

- Identify available edition years before retrieving full section text from govinfo/document-text.
- Track how a section's heading and chapter hierarchy evolved across successive annual editions.
- Obtain direct GovInfo PDF and HTML download links for all historical versions of a statute.
- Verify whether a specific edition year is the current edition of a statutory section.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/uscode-section-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section": "2256", "title": 18}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `section` | string | Yes | Pattern: ^[0-9][0-9A-Za-z.\-]{0,19}$. |
| `title` | number | Yes | Title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current_edition_year": 2024,
  "observed_at_ms": 1798442946055,
  "section": "2256",
  "title": 18,
  "total_count": 30,
  "versions": [
    {
      "current": true,
      "details_url": "https://www.govinfo.gov/app/details/USCODE-2024-title18/USCODE-2024-title18-partI-chap110-sec2256",
      "edition_year": 2024,
      "granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
      "heading": "Definitions for chapter",
      "html_url": "https://www.govinfo.gov/content/pkg/USCODE-2024-title18/html/USCODE-2024-title18-partI-chap110-sec2256.htm",
      "line1": "18 U.S.C. 2256 - Definitions for chapter",
      "line2": "United States Code. Title 18: CRIMES AND CRIMINAL PROCEDURE. CHAPTER 110: SEXUAL EXPLOITATION AND OTHER ABUSE OF CHILDREN. Edition 2024.",
      "package_id": "USCODE-2024-title18",
      "pdf_url": "https://www.govinfo.gov/content/pkg/USCODE-2024-title18/pdf/USCODE-2024-title18-partI-chap110-sec2256.pdf"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `current_edition_year` | The publication year of the most recent edition available for this section. |
| `total_count` | Total number of historical and current versions returned for the section. |
| `versions[].edition_year` | The four-digit publication year of the specific U.S. Code edition. |
| `versions[].current` | True if this edition is the most current published version of the section, otherwise false. |
| `versions[].granule_id` | The GovInfo granule identifier for this section version. |
| `versions[].package_id` | The GovInfo package identifier for the title-level volume containing this edition. |
| `versions[].heading` | The title or subject heading assigned to the section in this edition. |
| `versions[].line2` | A hierarchical description indicating the title name, chapter, and edition year. |
| `versions[].html_url` | Direct URL to view or download the HTML document for this section version. |
| `versions[].pdf_url` | Direct URL to download the official PDF document for this section version. |

### Notes

- The section parameter must match the pattern ^[0-9][0-9A-Za-z.\-]{0,19}$, starting with a digit and up to 20 characters.
- Querying a section number that never existed in the specified title yields a not_found result.
- To retrieve the full statutory text of a specific edition, pass the versions[].granule_id or package_id to [govinfo/document-text](document-text.md).
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/uscode-section-versions.json`](../../../catalog/models/govinfo/uscode-section-versions.json) · Store page: https://www.sandbase.ai/model/govinfo/uscode-section-versions
