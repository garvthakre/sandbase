# Insolvenzbekanntmachungen Search Notices API: pricing, parameters and code examples

`neu-insolvenzbekanntmachungen-de/search-notices` · data API · Insolvenzbekanntmachungen · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/insolvenzbekanntmachungen.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neu-insolvenzbekanntmachungen-de%2Fsearch-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want the recent notices of an insolvency court or state, or need to find the file number (Aktenzeichen) and court of a debtor, company or register entry before reading the notice texts with get_case_notices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neu-insolvenzbekanntmachungen-de%2Fsearch-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neu-insolvenzbekanntmachungen-de%2Fsearch-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neu-insolvenzbekanntmachungen-de/search-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neu-insolvenzbekanntmachungen-de/search-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neu-insolvenzbekanntmachungen-de/search-notices", {});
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
	result, err := c.Run(ctx, "neu-insolvenzbekanntmachungen-de/search-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neu-insolvenzbekanntmachungen-de/search-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Company name or debtor surname (form field Firma/Nachname). Exact match against the court's spelling unless the wildcard character is used, e.g. 'Asteria Gastro*'.  |
| `seat` | string |  | Company seat or debtor residence (Sitz/Wohnsitz), e.g. 'Berlin'; wildcard allowed.  |
| `date_to` | string |  | Last publication date (YYYY-MM-DD, inclusive). Omitted: today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `gericht` | string |  | Insolvency court code from list_courts (e.g. F1103 Charlottenburg (Berlin), R1101 Düsseldorf, D2102 Augsburg). Requires `bundesland`; the code must belong to that state. Pattern: ^[A-Z][0-9]{4}[A-Z]{0,2}$.  |
| `register` | object |  | Commercial-register entry of the debtor company (form section Registereintrag).  |
| `wildcard` | string |  | Which character acts as the wildcard in name, first_name and seat (the form's Wildcard select).  |
| `date_from` | string |  | First publication date (YYYY-MM-DD, inclusive). Omitted together with date_to: the portal searches from 1999-01-01; omitted alone: the portal's default (14 days before today). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `bundesland` | string |  | German state code as the form uses it: BW Baden-Württemberg, BY Bayern, BE Berlin, BB Brandenburg, HB Bremen, HH Hamburg, HE Hessen, MV Mecklenburg-Vorpommern, NI Niedersachsen, NW Nordrhein-Westfalen, RP…  |
| `first_name` | string |  | Debtor first name (Vorname); wildcard allowed.  |
| `gegenstand` | string |  | Subject of the decision (form field Gegenstand): ABWMASS dismissals for lack of assets, ENT_RSB discharge-of-residual-debt decisions, ENT_VERF decisions in the proceedings, ENT_AUF_VERF decisions after termination,…  |
| `aktenzeichen` | string |  | Court file number as the portal prints it: '<Abteilung> <Registerzeichen> <laufende Nummer>/<Jahr>', e.g. '36a IN 6130/23' or '3617 IN 3088/26'; the Abteilung may be omitted ('IN 6130/23'). Registerzeichen is IN…  |

## Details

This API queries the German public insolvency notice register and returns a list of matching notices containing publication dates, court file numbers, debtor names, locations, and courts. All query parameters are optional, allowing searches across states, courts, date ranges, debtor names, and proceeding types. If no date parameters are provided, the query spans from January 1, 1999 to the current date.

### Use cases

- Monitoring recent insolvency publications within a specific German federal state or court.
- Finding the court code and file number (Aktenzeichen) for a debtor before retrieving full notice texts.
- Checking whether a specific company has active insolvency proceedings using its name or commercial register entry.
- Filtering insolvency filings by procedural phase, such as protective measures or opening decisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neu-insolvenzbekanntmachungen-de/search-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `aktenzeichen` | string | No | Court file number as the portal prints it: '<Abteilung> <Registerzeichen> <laufende Nummer>/<Jahr>', e.g. '36a IN 6130/23' or '3617 IN 3088/26'; the Abteilung may be omitted ('IN 6130/23'). Registerzeichen is IN (regular), IK (consumer), IE (EU secondary) or AR (general). |
| `bundesland` | string | No | German state code as the form uses it: BW Baden-Württemberg, BY Bayern, BE Berlin, BB Brandenburg, HB Bremen, HH Hamburg, HE Hessen, MV Mecklenburg-Vorpommern, NI Niedersachsen, NW Nordrhein-Westfalen, RP Rheinland-Pfalz, SL Saarland, SN Sachsen, ST Sachsen-Anhalt, SH Schleswig-Holstein, TH Thüringen. |
| `date_from` | string | No | First publication date (YYYY-MM-DD, inclusive). Omitted together with date_to: the portal searches from 1999-01-01; omitted alone: the portal's default (14 days before today). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Last publication date (YYYY-MM-DD, inclusive). Omitted: today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `first_name` | string | No | Debtor first name (Vorname); wildcard allowed. |
| `gegenstand` | string | No | Subject of the decision (form field Gegenstand): ABWMASS dismissals for lack of assets, ENT_RSB discharge-of-residual-debt decisions, ENT_VERF decisions in the proceedings, ENT_AUF_VERF decisions after termination, EROEFF openings, SICHMASS protective measures, SONST other, VERTVERZ distribution lists (paragraph 188 InsO), INSO_PLAN supervised insolvency plans. |
| `gericht` | string | No | Insolvency court code from list_courts (e.g. F1103 Charlottenburg (Berlin), R1101 Düsseldorf, D2102 Augsburg). Requires `bundesland`; the code must belong to that state. Pattern: ^[A-Z][0-9]{4}[A-Z]{0,2}$. |
| `name` | string | No | Company name or debtor surname (form field Firma/Nachname). Exact match against the court's spelling unless the wildcard character is used, e.g. 'Asteria Gastro*'. |
| `register` | object | No | Commercial-register entry of the debtor company (form section Registereintrag). |
| `seat` | string | No | Company seat or debtor residence (Sitz/Wohnsitz), e.g. 'Berlin'; wildcard allowed. |
| `wildcard` | string | No | Which character acts as the wildcard in name, first_name and seat (the form's Wildcard select). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "criteria": [
    {
      "label": "Bundesland",
      "value": "Alle Bundesländer"
    }
  ],
  "notices": [],
  "observed_at_ms": 1798441173991,
  "search_time": "28.12.2026 07:59:33 MEZ",
  "source_url": "https://neu.insolvenzbekanntmachungen.de/ap/suche.jsf",
  "truncated": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of notice records returned in this response. |
| `criteria[].label` | German label for an applied search filter field. |
| `criteria[].value` | Value or range evaluated for the corresponding search filter. |
| `notices` | List of published notice entries matching the search criteria. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the portal search was executed. |
| `search_time` | Timestamp indicating when the search ran, formatted as DD.MM.YYYY HH:MM:SS with time zone. |
| `source_url` | Web URL of the search form queried on the insolvency portal. |
| `truncated` | Flag indicating if the query matched more than 1,000 records, which causes the portal to return zero results. |

### Notes

- Queries matching more than 1,000 notices return zero items with `truncated` set to true; narrow the search window using `date_from`, `date_to`, or court filters.
- Specifying a court (`gericht`) requires providing its state code (`bundesland`); valid court codes can be looked up using [neu-insolvenzbekanntmachungen-de/list-courts](list-courts.md).
- Consumer insolvency notices older than two weeks are withheld unless `bundesland`, `gericht`, and at least one identifier (`name`, `seat`, or `aktenzeichen`) are provided.
- Retrieve full decision texts for identified proceedings by passing court and case details to [neu-insolvenzbekanntmachungen-de/get-case-notices](get-case-notices.md).
- Data comes from German insolvency notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neu-insolvenzbekanntmachungen-de/search-notices.json`](../../../catalog/models/neu-insolvenzbekanntmachungen-de/search-notices.json) · Store page: https://www.sandbase.ai/model/neu-insolvenzbekanntmachungen-de/search-notices
