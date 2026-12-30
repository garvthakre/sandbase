# filings.xbrl.org Filings API: pricing, parameters and code examples

`filings-xbrl/filings` · data API · filings.xbrl.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/filings-xbrl-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=filings-xbrl%2Ffilings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with an LEI (gleif-org resolves one from a name, a KvK number or a codice fiscale) to find a listed company's ESEF annual reports, or with a country to browse what was filed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=filings-xbrl%2Ffilings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=filings-xbrl%2Ffilings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "filings-xbrl/filings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('filings-xbrl/filings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("filings-xbrl/filings", {});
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
	result, err := c.Run(ctx, "filings-xbrl/filings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/filings-xbrl/filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string |  | Issuer LEI, 20 uppercase characters, such as 724500Y6DUVHQD6OXN27 (ASML Holding N.V.). Pattern: ^[A-Z0-9]{18}[0-9]{2}$.  |
| `page` | number |  | Result page; pass the previous next_page.  |
| `sort` | string |  | Newest first by period end (then date added) or by date added.  |
| `limit` | number |  | Filings per page.  |
| `country` | string |  | Uppercase ISO 3166-1 alpha-2 country of the collection authority, such as NL or IT. Pattern: ^[A-Z]{2}$.  |
| `period_end_to` | string |  | Latest period end to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `period_end_from` | string |  | Earliest period end to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API lists annual financial reports submitted under ESEF, UKSEF, and Ukrainian IFRS frameworks hosted on filings.xbrl.org. Users can filter results by issuer LEI, country code, and reporting period end dates. Each record provides filing metadata, validation error counts, and direct links to reports, packages, and viewer interfaces.

### Use cases

- Retrieve all available ESEF annual reports for a specific company using its 20-character LEI.
- Monitor newly collected financial filings across a European country by sorting on date added.
- Locate the direct package ZIP or xBRL-JSON file URL for automated financial data pipelines.
- Track filing quality metrics by inspecting validation errors, warnings, and inconsistency counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/filings-xbrl/filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Uppercase ISO 3166-1 alpha-2 country of the collection authority, such as NL or IT. Pattern: ^[A-Z]{2}$. |
| `lei` | string | No | Issuer LEI, 20 uppercase characters, such as 724500Y6DUVHQD6OXN27 (ASML Holding N.V.). Pattern: ^[A-Z0-9]{18}[0-9]{2}$. |
| `limit` | number | No | Filings per page. |
| `page` | number | No | Result page; pass the previous next_page. |
| `period_end_from` | string | No | Earliest period end to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `period_end_to` | string | No | Latest period end to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `sort` | string | No | Newest first by period end (then date added) or by date added. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filings": [
    {
      "api_url": "https://filings.xbrl.org/api/filings/26998",
      "country": "GR",
      "date_added": "2026-10-22 18:04:36.109885",
      "entity_identifier": "213800ZU3OTKF9M41394",
      "entity_name": "ΑΒΑΞ ΑΝΩΝΥΜΗ ΕΤΑΙΡΕΙΑ ΕΡΓΟΛΗΠΤΙΚΗ-ΤΟΥΡΙΣΤΙΚΗ-ΕΜΠΟΡΙΚΗ-ΒΙΟΜΗΧΑΝΙΚΗ-ΟΙΚΟΔΟΜΙΚΩΝ ΥΛΙΚΩΝ & ΜΗΧΑΝΗΜΑΤΩΝ",
      "error_count": 0,
      "fxo_id": "213800ZU3OTKF9M41394-4172-12-31-ESEF-GR-1",
      "id": "26998",
      "inconsistency_count": 0,
      "json_url": "https://filings.xbrl.org/213800ZU3OTKF9M41394/4172-12-31/ESEF/GR/1/213800ZU3OTKF9M41394-2022-12-31-el.json",
      "package_url": "https://filings.xbrl.org/213800ZU3OTKF9M41394/4172-12-31/ESEF/GR/1/213800ZU3OTKF9M41394-2022-12-31-el.zip",
      "period_end": "4172-12-31",
      "processed": "2026-10-23 19:33:42.642340",
      "published": "2023-04-26 14:11:10",
      "report_url": "https://filings.xbrl.org/213800ZU3OTKF9M41394/4172-12-31/ESEF/GR/1/213800ZU3OTKF9M41394-2022-12-31-el/reports/213800ZU3OTKF9M41394-2022-12-31-el.xhtml",
      "sha256": "565ef73546068bfd03f62e0bef4a20eea45313d482b603f9e50b8f5f44d91c0e",
      "viewer_url": "https://filings.xbrl.org/213800ZU3OTKF9M41394/4172-12-31/ESEF/GR/1/213800ZU3OTKF9M41394-2022-12-31-el/reports/ixbrlviewer.html",
      "warning_count": 4
    }
  ],
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1798474801485,
  "page": 1,
  "source_url": "https://filings.xbrl.org/api/filings?include=entity&sort=-period_end%2C-date_added%2C-id&page%5Bsize%5D=20&page%5Bnumber%5D=1",
  "total": 27924
}
```

### Response fields

| Field | Meaning |
|---|---|
| `filings[].id` | Internal numeric filing identifier used as a unique key for filings.xbrl.org resources. |
| `filings[].fxo_id` | Composite filing string identifier composed of the LEI, period end, framework, country, and revision index. |
| `filings[].entity_identifier` | 20-character ISO 17442 Legal Entity Identifier (LEI) of the filing company. |
| `filings[].entity_name` | Registered legal entity name of the reporting issuer. |
| `filings[].period_end` | Financial period end date of the filing in YYYY-MM-DD format. |
| `filings[].error_count` | Total count of validation errors detected during processing. |
| `filings[].json_url` | Absolute download URL pointing directly to the report's xBRL-JSON document. |
| `filings[].package_url` | Absolute URL to download the original ZIP archive package submitted by the issuer. |
| `filings[].viewer_url` | Web URL to access the interactive Inline XBRL viewer for the report. |
| `next_page` | The subsequent page index to supply in future requests for paginated navigation. |

### Notes

- Coverage includes ESEF, UKSEF, and Ukrainian IFRS filings; German and Irish ESEF filings are not collected.
- LEI values must follow the 20-character pattern `^[A-Z0-9]{18}[0-9]{2}$`; an unknown LEI returns a not_found error, while an LEI without filings in the date range returns an empty array.
- A single reporting period can yield multiple filing entries to account for language variants and resubmissions.
- Use the returned filing `id` with filings-xbrl/facts to extract structured financial figures and facts.
- Data comes from filings.xbrl.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/filings-xbrl/filings.json`](../../../catalog/models/filings-xbrl/filings.json) · Store page: https://www.sandbase.ai/model/filings-xbrl/filings
