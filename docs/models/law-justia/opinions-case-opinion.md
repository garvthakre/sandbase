# Justia Law Opinions Case Opinion API: pricing, parameters and code examples

`law-justia/opinions-case-opinion` · data API · Justia Law · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justia-law.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-justia%2Fopinions-case-opinion#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The user pasted or names a law.justia.com/cases/ opinion URL and wants the decision's metadata or text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fopinions-case-opinion#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fopinions-case-opinion#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-justia/opinions-case-opinion", "url": "https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-justia/opinions-case-opinion', {'url': 'https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-justia/opinions-case-opinion", {
  "url": "https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html"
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
	result, err := c.Run(ctx, "law-justia/opinions-case-opinion", sandbase.Params{
		"url": "https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-justia/opinions-case-opinion` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | A law.justia.com opinion URL, e.g. https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html. Pattern: ^https?://(www\.)?law\.justia\.com/cases/[A-Za-z0-9._:/-]+$.  |

## Details

This API extracts metadata and content from a specified Justia case law opinion page. It accepts a single `law.justia.com/cases/` URL and returns details such as the case name, court, decision date, docket number, and either the full opinion text or a PDF link.

### Use cases

- Retrieve official PDF download links for appellate court decisions published on Justia.
- Extract structured court, docket, and decision date metadata from a saved Justia case URL.
- Ingest HTML opinion text and editorial summaries into legal research databases.
- Verify case titles and formal citations against specific Justia opinion records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-justia/opinions-case-opinion" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | A law.justia.com opinion URL, e.g. https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html. Pattern: ^https?://(www\.)?law\.justia\.com/cases/[A-Za-z0-9._:/-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "name": "Justia",
      "url": "//www.justia.com/"
    }
  ],
  "case_name": "John Knox Village of Tampa Bay, Inc. v. Perry",
  "citation": null,
  "court": "Florida District Courts of Appeal",
  "date_decided": "August 17, 2012",
  "docket_number": "2D11-3871",
  "observed_at_ms": 1798442353827,
  "opinion_format": "pdf",
  "path": "florida/second-district-court-of-appeal/2012/2d11-3871.html",
  "pdf_url": "https://cases.justia.com/florida/second-district-court-of-appeal/2d11-3871.pdf?ts=1462326919",
  "requests": 1,
  "source_url": "https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html",
  "summary": null,
  "text": null,
  "title": "John Knox Village of Tampa Bay, Inc. v. Perry (Fla. Dist. Ct. App. 2012)",
  "url": "https://law.justia.com/cases/florida/second-district-court-of-appeal/2012/2d11-3871.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_name` | The standard party-versus-party name of the legal case. |
| `court` | The name of the court that issued the decision. |
| `date_decided` | The date the decision was handed down, expressed as a string such as 'August 17, 2012'. |
| `docket_number` | The official court docket identifier assigned to the case. |
| `opinion_format` | The publication format of the opinion on Justia, such as 'pdf' or 'html'. |
| `pdf_url` | The direct URL to the opinion document on cases.justia.com when published as a PDF, or null. |
| `text` | The raw HTML text of the opinion if rendered directly on the page, or null if hosted as a PDF. |
| `summary` | Justia's synopsis or summary of the case, or null if unavailable. |
| `breadcrumbs[]` | The hierarchical navigation path showing jurisdiction and case categorization, containing 'name' and 'url' strings. |

### Notes

- The `url` parameter requires a valid Justia case opinion URL matching the pattern `^https?://(www\.)?law\.justia\.com/cases/[A-Za-z0-9._:/-]+$`.
- Depending on how Justia hosts the ruling, `opinion_format` indicates whether content is in `text` or linked via `pdf_url`.
- Fields such as `citation`, `summary`, and `text` return `null` when not provided on the source page.
- For accessing statutory legal codes rather than case opinions, see [law-justia/statutes-statute-section](statutes-statute-section.md).
- Data comes from Justia Law and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-justia/opinions-case-opinion.json`](../../../catalog/models/law-justia/opinions-case-opinion.json) · Store page: https://www.sandbase.ai/model/law-justia/opinions-case-opinion
