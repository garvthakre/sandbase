# Sejm RP & ELI Open Data API Get Act API: pricing, parameters and code examples

`sejm-gov-pl/get-act` · data API · Sejm RP & ELI Open Data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sejm-rp-eli-open-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sejm-gov-pl%2Fget-act#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting dates, legal status, keywords, issuer, and text availability for a known Dziennik Ustaw or Monitor Polski act.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Fget-act#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Fget-act#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sejm-gov-pl/get-act", "eli": "DU/2024/1984"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sejm-gov-pl/get-act', {'eli': 'DU/2024/1984'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sejm-gov-pl/get-act", {
  "eli": "DU/2024/1984"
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
	result, err := c.Run(ctx, "sejm-gov-pl/get-act", sandbase.Params{
		"eli": "DU/2024/1984",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sejm-gov-pl/get-act` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `eli` | string | yes | ELI identifier in PUBLISHER/YEAR/POS format (e.g. DU/2024/1984) or full api.sejm.gov.pl ELI URL.  |

## Details

This API retrieves detailed metadata for a single Polish legal act published in Dziennik Ustaw or Monitor Polski. It accepts an ELI identifier string (in PUBLISHER/YEAR/POS format) or a direct ELI API URL. The returned payload includes the official title, issuing body, publication and in-force dates, legal status, and text format availability.

### Use cases

- Verify whether a specific regulation or statute is currently in force or has been superseded.
- Check the formal promulgation and entry-into-force dates for compliance scheduling.
- Extract subject keywords and issuing entities assigned to a known legal act.
- Determine whether HTML or PDF full-text versions are available for downstream processing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sejm-gov-pl/get-act" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"eli": "DU/2024/1984"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `eli` | string | Yes | ELI identifier in PUBLISHER/YEAR/POS format (e.g. DU/2024/1984) or full api.sejm.gov.pl ELI URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "act_type": "Rozporządzenie",
  "address": "WDU20240001984",
  "announcement_date": "2024-12-30",
  "change_date": "2025-01-02T10:57:07",
  "display_address": "Dz.U. 2024 poz. 1984",
  "eli": "DU/2024/1984",
  "entry_into_force": "2025-01-01",
  "in_force": "IN_FORCE",
  "keywords": [
    "rehabilitacja zawodowa"
  ],
  "pos": 1984,
  "promulgation": "2024-12-31",
  "publisher": "DU",
  "released_by": [
    "RADA MINISTRÓW"
  ],
  "source_url": "https://api.sejm.gov.pl/eli/acts/DU/2024/1984",
  "status": "obowiązujący",
  "text_html": true,
  "text_pdf": true,
  "title": "Rozporządzenie Rady Ministrów z dnia 30 grudnia 2024 r. zmieniające rozporządzenie w sprawie algorytmu przekazywania środków Państwowego Funduszu Rehabilitac...",
  "year": 2024
}
```

### Response fields

| Field | Meaning |
|---|---|
| `eli` | The European Legislation Identifier for the act in PUBLISHER/YEAR/POS format. |
| `title` | The full official title of the legal act in Polish. |
| `act_type` | The legal classification of the document, such as an ordinance or statute. |
| `status` | Current legal validity status of the act in Polish, such as 'obowiązujący'. |
| `in_force` | Standardized status flag indicating whether the act is currently in effect (e.g., 'IN_FORCE'). |
| `entry_into_force` | Date the act takes legal effect, formatted as YYYY-MM-DD. |
| `promulgation` | The official promulgation date of the act, formatted as YYYY-MM-DD. |
| `released_by[]` | Array of strings naming the government institutions or bodies that issued the act. |
| `keywords[]` | Subject-matter tags and classifications assigned to the act. |
| `text_pdf` | Boolean indicating whether the full act is available as a PDF document. |

### Notes

- The 'eli' parameter accepts either an identifier string such as 'DU/2024/1984' or a full URL pointing to the api.sejm.gov.pl ELI endpoint.
- Dates for promulgation, announcement, and entry into force use the ISO 8601 YYYY-MM-DD format, while 'change_date' includes a timestamp.
- If you need to discover ELI identifiers rather than lookup a known one, use [sejm-gov-pl/search-acts](search-acts.md).
- Data comes from Sejm RP & ELI Open Data API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sejm-gov-pl/get-act.json`](../../../catalog/models/sejm-gov-pl/get-act.json) · Store page: https://www.sandbase.ai/model/sejm-gov-pl/get-act
