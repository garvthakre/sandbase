# Platforma Zakupowa Proceeding Details API: pricing, parameters and code examples

`platformazakupowa-pl/get-proceeding` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Fget-proceeding#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The authoritative live record of a proceeding found via search_proceedings, list_buyer_proceedings or a search_tenders result with provider `pz`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fget-proceeding#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fget-proceeding#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/get-proceeding", "proceeding_id": 1431253}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/get-proceeding', {'proceeding_id': 1431253})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/get-proceeding", {
  "proceeding_id": 1431253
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
	result, err := c.Run(ctx, "platformazakupowa-pl/get-proceeding", sandbase.Params{
		"proceeding_id": 1431253,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/get-proceeding` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively https://platformazakupowa.pl/transakcja/{id}.  |
| `proceeding_id` | number |  | Numeric proceeding id (the `ID` printed in listings).  |

## Details

This API retrieves complete details for a single proceeding published on platformazakupowa.pl. It returns procurement metadata, deadlines, buyer profile information, evaluation criteria, line items, attachments, announcements, and full requirements HTML. Requests accept either a numeric proceeding identifier or the direct transaction URL.

### Use cases

- Fetch full tender specifications, line items, and submission requirements for an opportunity discovered via search.
- Monitor bid submission deadlines and offer opening schedules for active public procurement proceedings.
- Extract evaluation criteria and pricing weights to qualify bids before preparation.
- Retrieve buyer organization profiles and direct proceeding URLs for automated procurement alerts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/get-proceeding" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"proceeding_id": 1431253}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `proceeding_id` | number | No | Numeric proceeding id (the `ID` printed in listings). |
| `url` | string | No | Alternatively https://platformazakupowa.pl/transakcja/{id}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [],
  "attachments": [],
  "buyer": {
    "logo_url": "https://platformazakupowa.pl/uploads/media/logo_646230a0b430f.jpeg",
    "organization": "Gmina Miasto Świdnica",
    "profile_url": "https://platformazakupowa.pl/pn/um_swidnica",
    "slug": "um_swidnica"
  },
  "country": "PL",
  "criteria": [
    {
      "description": "Wartość oferty",
      "name": "Cena",
      "no": 1,
      "weight": "100%"
    }
  ],
  "id": 1431253,
  "items": [
    {
      "description": "proszę podać wartość abonamentu miesięcznego, czas umowy od 1.01.2027-31.12.2027 r.",
      "name": "dostęp internetowy sieciowy 200/20 Mbps",
      "no": 1,
      "quantity": 1,
      "unit": "szt."
    }
  ],
  "observed_at_ms": 1798442678446,
  "offers_deadline": "2026-12-28 07:20:00",
  "offers_opening_at": null,
  "page_views": 1532,
  "procedure": "Zapytanie ofertowe",
  "published_at": "2026-12-22 07:21:00",
  "requirements_html": "<p><span></span></p><p><span>Szanowni Państwo,</span></p><br><p><span>informujemy o postępowaniu prowadzonym przez Zamawiającego w trybie zgodnym z regulamin...",
  "timezone": "Europe/Warsaw",
  "title": "46/2026 Dostawa internetu do szkoły",
  "type": "Usługa",
  "url": "https://platformazakupowa.pl/transakcja/1431253"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the proceeding on platformazakupowa.pl. |
| `title` | The official title or reference number and subject name of the proceeding. |
| `buyer.organization` | The legal name of the purchasing organization or public entity conducting the proceeding. |
| `published_at` | Timestamp indicating when the proceeding was published, formatted as YYYY-MM-DD HH:MM:SS in the Europe/Warsaw timezone. |
| `offers_deadline` | The deadline for submitting offers, formatted as YYYY-MM-DD HH:MM:SS in the Europe/Warsaw timezone. |
| `criteria[].weight` | The evaluation weight assigned to a specific award criterion, typically formatted as a percentage string or null. |
| `items[].quantity` | The numerical quantity required for a specific line item in the procurement specification. |
| `page_views` | The total number of page views recorded on the proceeding's public web page. |
| `requirements_html` | The raw HTML body containing the buyer's detailed formal requirements and terms. |

### Notes

- You can supply either proceeding_id as an integer or url as a full transaction link, but providing proceeding_id is standard when referencing results from [platformazakupowa-pl/search-proceedings](search-proceedings.md).
- All date-time fields such as published_at and offers_deadline are string timestamps interpreted under the Europe/Warsaw timezone returned in the timezone field.
- Arrays such as announcements and attachments return empty lists when no amendments or file downloads are published by the buyer.
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/get-proceeding.json`](../../../catalog/models/platformazakupowa-pl/get-proceeding.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/get-proceeding
