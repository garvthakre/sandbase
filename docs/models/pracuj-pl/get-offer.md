# Pracuj.pl Offer Details API: pricing, parameters and code examples

`pracuj-pl/get-offer` · data API · Pracuj.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pracuj-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pracuj-pl%2Fget-offer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search_offers`, or when given an offer id or a pracuj.pl/praca/...,oferta,{id} URL, to check whether an offer is still live and read the full posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fget-offer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fget-offer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pracuj-pl/get-offer", "offer_id": 1005053793}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pracuj-pl/get-offer', {'offer_id': 1005053793})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pracuj-pl/get-offer", {
  "offer_id": 1005053793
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
	result, err := c.Run(ctx, "pracuj-pl/get-offer", sandbase.Params{
		"offer_id": 1005053793,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pracuj-pl/get-offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pracuj.pl offer URL containing `,oferta,{id}`. Give either `offer_id` or `url`.  |
| `language` | string |  | Language of the dictionary labels; the posting text is in the language the employer wrote it.  |
| `offer_id` | number |  | Numeric offer id (the `,oferta,{id}` part of the offer URL, or offers[].offer_id from search).  |

## Details

This API retrieves complete job posting details from Pracuj.pl using a numeric offer ID or a full offer URL. It returns metadata including publication dates, active or archived statuses, company details, workplace locations, contract terms, salary disclosures, and structured text sections. It also provides categorized skill requirements and automated AI summary text.

### Use cases

- Verify whether a specific job listing is still actively accepting applications or has been archived.
- Retrieve the full text of responsibilities, requirements, and benefits after identifying candidates via [pracuj-pl/search-offers](search-offers.md).
- Extract structured technical skill lists and expected experience levels for talent market analytics.
- Collect physical workplace addresses and geographic coordinates for spatial job mapping.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pracuj-pl/get-offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"offer_id": 1005053793}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language of the dictionary labels; the posting text is in the language the employer wrote it. |
| `offer_id` | number | No | Numeric offer id (the `,oferta,{id}` part of the offer URL, or offers[].offer_id from search). |
| `url` | string | No | A pracuj.pl offer URL containing `,oferta,{id}`. Give either `offer_id` or `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ai_summary_html": "<ul><li>Masz minimum 6 lat doświadczenia w tworzeniu systemów backendowych i prowadzeniu zespołu technicznego.</li><li>Posiadasz umiejętność projektowania ar...",
  "apply_url": "https://www.pracuj.pl/aplikuj/tech-lead-backend-python-warszawa-powazkowska-44c,oferta,1005053793",
  "attributes": [
    "immediate-employment"
  ],
  "categories": [
    {
      "id": 5015003,
      "name": "Administrowanie systemami",
      "parent": {
        "id": 5015,
        "name": "IT - Administracja"
      }
    }
  ],
  "contract_types": [
    {
      "id": 0,
      "name": "umowa o pracę",
      "salary": null
    }
  ],
  "country": "PL",
  "description": "Twój zakres obowiązków, wyznaczanie kierunku technicznego rozwoju backendu;, projektowanie architektury systemu oraz podejmowanie kluczowych decyzji technolo...",
  "employer": {
    "directly_from_employer": true,
    "id": 1074109726,
    "logo_url": "https://logos.gpcdn.pl/loga-firm/1074109726/9b030000-5dac-0015-3074-08da958450da_280x280.png",
    "name": "Fundacja Szkoła w Chmurze",
    "profile_url": "https://pracodawcy.pracuj.pl/company/1074109726"
  },
  "expires_at": "2026-09-26T21:59:59Z",
  "first_published_at": "2026-08-27T07:46:44.837Z",
  "fully_remote": false,
  "group_id": "b4280000-56be-0050-b3ad-08df040b9bf3",
  "language": "pl",
  "last_published_at": "2026-09-23T07:47:00Z",
  "leading_category": {
    "id": 5015003,
    "name": "Administrowanie systemami"
  },
  "observed_at_ms": 1798442303256,
  "offer_id": 1005053793,
  "one_click_apply": false,
  "position_levels": [
    {
      "id": 18,
      "name": "starszy specjalista / starsza specjalistka (senior)"
    }
  ],
  "reference_number": null,
  "sections": [
    {
      "items": [
        "Python"
      ],
      "text": "Wymagane, Python, PostgreSQL, Redis, SQL, Docker, Git, FastAPI",
      "type": "technologies-expected"
    }
  ],
  "status": {
    "is_active": false,
    "is_archived": true,
    "is_withdrawn": true
  },
  "technologies": {
    "expected": [
      "Python"
    ],
    "optional": []
  },
  "title": "Tech Lead Backend (Python)",
  "url": "https://www.pracuj.pl/praca/tech-lead-backend-python-warszawa-powazkowska-44c,oferta,1005053793",
  "version_id": "b4280000-56be-0050-c62d-08df040f575a",
  "work_modes": [
    {
      "code": "full-office",
      "name": "praca stacjonarna"
    }
  ],
  "work_schedules": [
    {
      "id": 0,
      "name": "pełny etat"
    }
  ],
  "workplaces": [
    {
      "abroad_address": null,
      "city": "Warszawa",
      "city_id": 739,
      "coordinates": {
        "latitude": 52.25942611694336,
        "longitude": 20.96149253845215
      },
      "country": "Polska",
      "display_address": "Powązkowska 44c, Żoliborz, Warszawa",
      "district": "Żoliborz",
      "is_abroad": false,
      "postal_code": "01-747",
      "region": "mazowieckie",
      "region_id": 7,
      "street": "Powązkowska"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `offer_id` | The unique numeric identifier for the Pracuj.pl job posting. |
| `status.is_active` | Boolean flag indicating if the offer is currently live and accepting applications. |
| `first_published_at` | ISO 8601 UTC timestamp of when the listing was initially published. |
| `employer.name` | The registered commercial or organization name of the hiring employer. |
| `contract_types[].salary` | The advertised compensation terms for a contract type, or null if unlisted. |
| `sections[].type` | Identifier indicating the content type of the section, such as 'responsibilities' or 'about-project'. |
| `technologies.expected[]` | Individual mandatory technology and skill names parsed from the listing. |
| `workplaces[].coordinates.latitude` | Geographic latitude of the office or workplace location as a floating-point number. |
| `ai_summary_html` | HTML string containing bulleted key points generated by Pracuj.pl's automated listing summarizer. |
| `apply_url` | The direct web address used to submit an application for this position. |

### Notes

- Requests require either `offer_id` as a number or `url` as a string containing `,oferta,{id}`; you do not need to provide both.
- Archived and withdrawn postings still return their complete metadata alongside their respective `status` flags.
- The `language` parameter changes dictionary classification labels, but the employer-written posting text remains in its original submitted language.
- Use [pracuj-pl/search-offers](search-offers.md) to search listings and discover valid `offer_id` values.
- Data comes from Pracuj.pl and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pracuj-pl/get-offer.json`](../../../catalog/models/pracuj-pl/get-offer.json) · Store page: https://www.sandbase.ai/model/pracuj-pl/get-offer
