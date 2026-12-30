# BOE (Boletín Oficial del Estado) Daily Summary API: pricing, parameters and code examples

`boe-es/daily-summary` · data API · BOE (Boletín Oficial del Estado) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boe-bolet-n-oficial-del-estado.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boe-es%2Fdaily-summary#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing official publications, laws, appointments, or mercantile notices published on a specific date in BOE or BORME.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boe-es%2Fdaily-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boe-es%2Fdaily-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boe-es/daily-summary", "date": "20250102"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boe-es/daily-summary', {'date': '20250102'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boe-es/daily-summary", {
  "date": "20250102"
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
	result, err := c.Run(ctx, "boe-es/daily-summary", sandbase.Params{
		"date": "20250102",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boe-es/daily-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | Publication date in YYYYMMDD format (e.g. 20250102). Pattern: ^[0-9]{8}$.  |
| `limit` | number |  | Maximum items per page (default 50, max 200).  |
| `query` | string |  | Optional filter on title, department, heading, section name or id: every word must appear, case- and accent-insensitive.  |
| `offset` | number |  | Zero-based item offset (default 0).  |
| `gazette` | string |  | Gazette to query: boe (default) or borme.  |
| `section` | string |  | Optional section filter. BOE: 1, 2A, 2B, 3, 4 (IV. Administración de Justicia, court and insolvency edicts), 5A, 5B, 5C or T; roman numerals such as IV or V-B work, and 2 or 5 covers all its subsections. BORME: A, B or…  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API retrieves the daily summary (sumario) of Spain's Official State Gazette (BOE) or the Mercantile Registry Gazette (BORME) for a specified date. It returns published official items alongside an overview of all active sections and item counts for that day. A target date formatted as YYYYMMDD is required.

### Use cases

- Tracking newly published laws, royal decrees, and ministerial orders issued on a specific date.
- Monitoring official personnel appointments, retirements, and public job competition notices.
- Scanning BORME publications for corporate legal notices such as mergers, dissolutions, and shareholder meetings.
- Discovering newly published legal identifiers to inspect further via [boe-es/get-legislation](get-legislation.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boe-es/daily-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "20250102"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `date` | string | Yes | Publication date in YYYYMMDD format (e.g. 20250102). Pattern: ^[0-9]{8}$. |
| `gazette` | string | No | Gazette to query: boe (default) or borme. |
| `limit` | number | No | Maximum items per page (default 50, max 200). |
| `offset` | number | No | Zero-based item offset (default 0). |
| `query` | string | No | Optional filter on title, department, heading, section name or id: every word must appear, case- and accent-insensitive. |
| `section` | string | No | Optional section filter. BOE: 1, 2A, 2B, 3, 4 (IV. Administración de Justicia, court and insolvency edicts), 5A, 5B, 5C or T; roman numerals such as IV or V-B work, and 2 or 5 covers all its subsections. BORME: A, B or C (C holds legal notices such as meetings, mergers and dissolutions). Not every section is published every day. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "20250102",
  "gazette": "BOE",
  "issue_number": "2",
  "items": [
    {
      "department_code": "1820",
      "department_name": "CONSEJO GENERAL DEL PODER JUDICIAL",
      "epigrafe": "Situaciones",
      "id": "BOE-A-2025-54",
      "section_code": "2A",
      "section_name": "II. Autoridades y personal. - A. Nombramientos, situaciones e incidencias",
      "title": "Acuerdo de 9 de octubre de 2024, del Pleno del Consejo General del Poder Judicial, por el que se declara la jubilación voluntaria de la Magistrada doña María...",
      "url_html": "https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-54",
      "url_pdf": "https://www.boe.es/boe/dias/2025/01/02/pdfs/BOE-A-2025-54.pdf",
      "url_xml": "https://www.boe.es/diario_boe/xml.php?id=BOE-A-2025-54"
    }
  ],
  "limit": 50,
  "offset": 0,
  "sections": [
    {
      "code": "2A",
      "item_count": 2,
      "name": "II. Autoridades y personal. - A. Nombramientos, situaciones e incidencias"
    }
  ],
  "source_url": "https://www.boe.es/datosabiertos/api/boe/sumario/20250102",
  "summary_id": "BOE-S-2025-2",
  "summary_pdf_url": "https://www.boe.es/boe/dias/2025/01/02/pdfs/BOE-S-2025-2.pdf",
  "total_items": 120
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The publication date in YYYYMMDD format. |
| `gazette` | The identifier of the queried gazette, such as BOE or BORME. |
| `issue_number` | The official daily issue number of the gazette as a string. |
| `total_items` | The total number of items published across the gazette on that day. |
| `sections[].code` | The alphanumeric code identifying the gazette section, such as 2A, 3, or C. |
| `sections[].item_count` | The number of items published in this specific section on the given day. |
| `items[].id` | The unique official document identifier for the publication, such as BOE-A-2025-54. |
| `items[].title` | The full title or summary description of the published official document. |
| `items[].department_name` | The public entity or ministry that authored the publication. |
| `items[].url_pdf` | The direct public URL to download the publication in PDF format. |

### Notes

- The date parameter must match the exact 8-digit format ^[0-9]{8}$ (e.g., 20250102).
- Pagination supports up to 200 items per page using limit, with offset or continuation cursors for subsequent pages.
- The sections array lists every published section and its total item count for the day, even when individual items are filtered out.
- To search legislation across historical dates rather than daily summaries, use [boe-es/list-legislation](list-legislation.md).
- Data comes from BOE (Boletín Oficial del Estado) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boe-es/daily-summary.json`](../../../catalog/models/boe-es/daily-summary.json) · Store page: https://www.sandbase.ai/model/boe-es/daily-summary
