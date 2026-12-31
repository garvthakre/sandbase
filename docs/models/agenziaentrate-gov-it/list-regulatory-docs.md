# Agenzia delle Entrate Regulatory Documents API: pricing, parameters and code examples

`agenziaentrate-gov-it/list-regulatory-docs` · data API · Agenzia delle Entrate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/agenzia-delle-entrate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=agenziaentrate-gov-it%2Flist-regulatory-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To find Italian tax circulars, provvedimenti, resolutions, interpello answers (risposte) or press releases, current or archived by year and month, with direct document links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Flist-regulatory-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Flist-regulatory-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "agenziaentrate-gov-it/list-regulatory-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('agenziaentrate-gov-it/list-regulatory-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("agenziaentrate-gov-it/list-regulatory-docs", {});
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
	result, err := c.Run(ctx, "agenziaentrate-gov-it/list-regulatory-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/agenziaentrate-gov-it/list-regulatory-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional publication year. Searches that year's archive pages newest month first instead of the latest listing page.  |
| `limit` | number |  | Max items to return (default 20).  |
| `month` | number |  | Optional publication month 1 to 12; requires year. Searches only that month's archive page.  |
| `query` | string |  | Optional case-insensitive substring filter on the listing heading and subject.  |
| `number` | number |  | Optional exact document number from the listing heading, e.g. 76 for 'Risposta n. 76'. Also matches a protocol number in a linked PDF name. Combine with year to reach archived documents.  |
| `section` | string |  | Regulatory section (default 'circolari').  |

## Details

This API retrieves official regulatory documents from the Italian Revenue Agency (Agenzia delle Entrate) portal across categories such as circulars, administrative provisions, resolutions, rulings, and press releases. By default, it returns the most recent publications from the specified section, or searches archived records when provided with a year and optional month. Direct links to original document files or pages are returned alongside publication headings and descriptions.

### Use cases

- Track newly published tax circulars (circolari) and administrative provisions (provvedimenti) as they are issued.
- Look up historical tax resolutions (risoluzioni) or rulings (interpelli) by publication year and specific document number.
- Retrieve official PDF download URLs for compliance documentation and tax filing instructions.
- Filter regulatory updates by topic keyword across specific months to monitor targeted legal changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/agenziaentrate-gov-it/list-regulatory-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Max items to return (default 20). |
| `month` | number | No | Optional publication month 1 to 12; requires year. Searches only that month's archive page. |
| `number` | number | No | Optional exact document number from the listing heading, e.g. 76 for 'Risposta n. 76'. Also matches a protocol number in a linked PDF name. Combine with year to reach archived documents. |
| `query` | string | No | Optional case-insensitive substring filter on the listing heading and subject. |
| `section` | string | No | Regulatory section (default 'circolari'). |
| `year` | number | No | Optional publication year. Searches that year's archive pages newest month first instead of the latest listing page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 11,
  "coverage": "latest circolari listing page only, the most recent documents; pass year, and month, to search the archive",
  "items": [
    {
      "heading": "Circolare n. 10 del 23/12/2026",
      "title": "Circolari Reddito e Bilancio/1. IFRS 3 e articolo 3 del decreto-legge 27 marzo 2026, n. 38, convertito, con modificazioni, nella legge 22 maggio 2026, n. 88 ...",
      "url": "https://www.agenziaentrate.gov.it/portale/documents/20143/10506772/Circolare_n_10_del_23_12_2026.pdf/c7735d76-e818-2f4c-971f-b6db1071e83a?t=1798043658527"
    }
  ],
  "section": "circolari",
  "source_urls": [
    "https://www.agenziaentrate.gov.it/portale/normativa-e-prassi/circolari"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of document items returned in the current response. |
| `coverage` | A human-readable description explaining whether the results reflect the latest published listing or an archive query by year and month. |
| `section` | The regulatory document section that was queried, such as 'circolari', 'provvedimenti', or 'risoluzioni'. |
| `source_urls[]` | The Agenzia delle Entrate portal page URL from which the listings were extracted. |
| `items[].heading` | The document heading containing the document type, sequential number, and publication date formatted as DD/MM/YYYY. |
| `items[].title` | The full subject title and legal description of the regulatory document. |
| `items[].url` | The direct HTTPS URL to download the document PDF or view its portal entry. |

### Notes

- Omitting 'year' returns only the latest listing page (between 10 and 50 documents); specifying 'year' and optional 'month' (1–12) traverses the monthly archive pages.
- For 'provvedimenti', protocol numbers are typically omitted from listing headings, so search instead by 'year', 'month', and relevant terms in 'query'.
- Use 'limit' to control the maximum number of items returned (defaults to 20).
- For feed-based monitoring of all legal publications, consider using [agenziaentrate-gov-it/list-normativa-rss](list-normativa-rss.md).
- Data comes from Agenzia delle Entrate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/agenziaentrate-gov-it/list-regulatory-docs.json`](../../../catalog/models/agenziaentrate-gov-it/list-regulatory-docs.json) · Store page: https://www.sandbase.ai/model/agenziaentrate-gov-it/list-regulatory-docs
