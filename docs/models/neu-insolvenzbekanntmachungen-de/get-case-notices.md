# Insolvenzbekanntmachungen Get Case Notices API: pricing, parameters and code examples

`neu-insolvenzbekanntmachungen-de/get-case-notices` · data API · Insolvenzbekanntmachungen · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/insolvenzbekanntmachungen.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neu-insolvenzbekanntmachungen-de%2Fget-case-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a file number from search_notices (or from a notice) and need the published decision texts of that case: opening orders, dismissals, distribution lists, discharge decisions, court and administrator details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neu-insolvenzbekanntmachungen-de%2Fget-case-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neu-insolvenzbekanntmachungen-de%2Fget-case-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neu-insolvenzbekanntmachungen-de/get-case-notices", "aktenzeichen": "36a IN 6130/23"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neu-insolvenzbekanntmachungen-de/get-case-notices', {'aktenzeichen': '36a IN 6130/23'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neu-insolvenzbekanntmachungen-de/get-case-notices", {
  "aktenzeichen": "36a IN 6130/23"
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
	result, err := c.Run(ctx, "neu-insolvenzbekanntmachungen-de/get-case-notices", sandbase.Params{
		"aktenzeichen": "36a IN 6130/23",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neu-insolvenzbekanntmachungen-de/get-case-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date_to` | string |  | Last publication date (YYYY-MM-DD). Default: today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `gericht` | string |  | Insolvency court code (see list_courts); requires `bundesland`. Pattern: ^[A-Z][0-9]{4}[A-Z]{0,2}$.  |
| `date_from` | string |  | First publication date (YYYY-MM-DD). Default: the portal's full range (1999-01-01) when date_to is also omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `max_texts` | number |  | How many rows (newest first) get their notice text fetched; one request per row.  |
| `bundesland` | string |  | State code (see search_notices).  |
| `aktenzeichen` | string | yes | File number as the portal prints it: '<Abteilung> <Registerzeichen> <laufende Nummer>/<Jahr>', e.g. '36a IN 6130/23'; the Abteilung may be omitted ('IN 6130/23').  |

## Details

This API retrieves all insolvency notices and their full publication texts associated with a specific court file number (Aktenzeichen). It requires an aktenzeichen string and supports optional filters for state, court code, and publication date ranges.

### Use cases

- Retrieve the full judicial orders and procedural decisions for an ongoing insolvency proceeding.
- Extract debtor and administrator contact details mentioned within official case publication texts.
- Verify whether an insolvency petition has been opened, dismissed, or discharged by the court.
- Track successive filings and distribution list notices published under a single case file.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neu-insolvenzbekanntmachungen-de/get-case-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"aktenzeichen": "36a IN 6130/23"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `aktenzeichen` | string | Yes | File number as the portal prints it: '<Abteilung> <Registerzeichen> <laufende Nummer>/<Jahr>', e.g. '36a IN 6130/23'; the Abteilung may be omitted ('IN 6130/23'). |
| `bundesland` | string | No | State code (see search_notices). |
| `date_from` | string | No | First publication date (YYYY-MM-DD). Default: the portal's full range (1999-01-01) when date_to is also omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Last publication date (YYYY-MM-DD). Default: today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `gericht` | string | No | Insolvency court code (see list_courts); requires `bundesland`. Pattern: ^[A-Z][0-9]{4}[A-Z]{0,2}$. |
| `max_texts` | number | No | How many rows (newest first) get their notice text fetched; one request per row. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aktenzeichen": "36a IN 6130/23",
  "count": 5,
  "court_code": "F1103",
  "court_name": "Charlottenburg (Berlin)",
  "debtor_name": "Asteria Gastro GmbH",
  "notices": [
    {
      "aktenzeichen": "36a IN 6130/23",
      "court_name": "Charlottenburg (Berlin)",
      "debtor_name": "Asteria Gastro GmbH",
      "published_on": "2026-10-02",
      "register_entry": "Berlin, HRB 212087",
      "row_index": 0,
      "seat": "Berlin",
      "text": "36a IN 6130/23\n|\nIn dem Insolvenzverfahren über das Vermögen d.\n\nAsteria Gastro GmbH, Alt-Köpenick 6, 12555 Berlin, vertreten durch den Geschäftsführer\nRegis..."
    }
  ],
  "observed_at_ms": 1798441178365,
  "search_time": "28.12.2026 07:59:34 MEZ",
  "source_url": "https://neu.insolvenzbekanntmachungen.de/ap/suche.jsf"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `aktenzeichen` | The court case file number queried, such as '36a IN 6130/23'. |
| `count` | Total number of notices returned for the specified case file. |
| `court_code` | Internal identifier for the insolvency court handling the case. |
| `court_name` | Official name and location of the insolvency court. |
| `debtor_name` | Name of the individual or legal entity undergoing insolvency proceedings. |
| `notices[].published_on` | Publication date of the notice formatted as YYYY-MM-DD. |
| `notices[].register_entry` | Commercial register details of the debtor, such as the court registry and registration number. |
| `notices[].seat` | Registered location or city of the debtor. |
| `notices[].text` | Full plain-text content of the published court decision or announcement. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was generated. |

### Notes

- File numbers are only guaranteed to be unique per court; provide `bundesland` and a `gericht` code from [neu-insolvenzbekanntmachungen-de/list-courts](list-courts.md) to ensure accurate matches.
- The endpoint returns up to `max_texts` publication texts (default 20); any remaining notices beyond this threshold are listed without their `text` field.
- If the search portal reports no matches for the supplied file number, the endpoint returns a `not_found` error status.
- Case file numbers can be initially discovered by searching company names or dates via [neu-insolvenzbekanntmachungen-de/search-notices](search-notices.md).
- Data comes from German insolvency notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neu-insolvenzbekanntmachungen-de/get-case-notices.json`](../../../catalog/models/neu-insolvenzbekanntmachungen-de/get-case-notices.json) · Store page: https://www.sandbase.ai/model/neu-insolvenzbekanntmachungen-de/get-case-notices
