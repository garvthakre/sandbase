# TenderNed List Planned Procurements API: pricing, parameters and code examples

`tenderned-nl/list-planned-procurements` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Flist-planned-procurements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see upcoming (not yet published) procurements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Flist-planned-procurements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Flist-planned-procurements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/list-planned-procurements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/list-planned-procurements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/list-planned-procurements", {});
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
	result, err := c.Run(ctx, "tenderned-nl/list-planned-procurements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/list-planned-procurements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index.  |
| `query` | string |  | Free-text keyword (`search=`).  |
| `page_size` | number |  | Rows per page (the site's UI uses 10; max 100).  |
| `continuation` | string |  | `next_page` of a previous call, as a string; overrides `page`. Pattern: ^[0-9]{1,6}$.  |

## Details

This API retrieves scheduled public procurements from TenderNed's TenderKalender before they are formally published. It returns planned tender timelines, contracting authorities, procedure types, and CPV and NUTS classification codes. All parameters are optional, allowing callers to paginate results or filter tenders using a free-text search query.

### Use cases

- Forecasting public procurement opportunities across Dutch government bodies by expected quarter and year.
- Filtering upcoming tenders by sector keywords to identify early business development targets.
- Tracking which forthcoming procurements intend to hold market consultations prior to publication.
- Cataloging pipeline tenders by contracting authority or regional NUTS codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/list-planned-procurements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | `next_page` of a previous call, as a string; overrides `page`. Pattern: ^[0-9]{1,6}$. |
| `page` | number | No | Zero-based page index. |
| `page_size` | number | No | Rows per page (the site's UI uses 10; max 100). |
| `query` | string | No | Free-text keyword (`search=`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "NL",
  "has_next": true,
  "language": "nl",
  "next_page": 1,
  "observed_at_ms": 1798473292525,
  "page": 0,
  "page_size": 10,
  "procurements": [
    {
      "award_criteria": {
        "code": "EMVI",
        "label": "Beste prijs-kwaliteit verhouding"
      },
      "category": null,
      "chance": {
        "code": "H",
        "label": "Hoog"
      },
      "contract_nature": {
        "code": "OOP",
        "label": "Overheidsopdracht"
      },
      "contract_type": {
        "code": "W",
        "label": "Werken"
      },
      "contracting_authority": "Gemeente Vlissingen",
      "cpv_codes": [
        {
          "code": "45220000-5",
          "label": "Civieltechnische en bouwwerkzaamheden",
          "main": true
        }
      ],
      "currency": null,
      "description": "De wijk Westerzicht gaat de komende jaren volledig op de schop. De kabels en leidingen worden door de nutsbedrijven vervangen, de gemeente gaat de riolering,...",
      "duration_period": {
        "code": "GEN",
        "label": "Geen"
      },
      "duration_unit": null,
      "duration_value": null,
      "end_date": null,
      "id": 62,
      "last_modified": "2026-05-06T10:04:22.44832",
      "market_consultation_first": true,
      "nuts_codes": [
        {
          "code": "NL342",
          "label": "Overig Zeeland"
        }
      ],
      "organisation_role": null,
      "procedure": {
        "code": "OHP",
        "label": "Onderhandse procedure"
      },
      "quarter": {
        "code": "Q2",
        "label": "Tweede kwartaal"
      },
      "scope": {
        "code": "NL",
        "label": "Nationaal"
      },
      "source_url": "https://www.tenderned.nl/tenderkalender/62",
      "start_date": null,
      "title": "Herinrichting Westerzicht Fase 1",
      "value": null,
      "value_kind": null,
      "value_max": null,
      "value_min": null,
      "year": 2026
    }
  ],
  "query": null,
  "source_url": "https://www.tenderned.nl/tenderkalender",
  "time_zone": "Europe/Amsterdam",
  "total_count": 244,
  "total_pages": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `procurements[].id` | Unique integer identifier for the planned procurement record. |
| `procurements[].title` | Title or descriptive name of the planned tender. |
| `procurements[].contracting_authority` | Name of the government body or organization intending to publish the tender. |
| `procurements[].year` | Four-digit calendar year in which the authority expects to publish the tender. |
| `procurements[].quarter.code` | Code indicating the expected calendar quarter of publication, such as Q2. |
| `procurements[].contract_type.code` | Single-letter code representing the contract type, such as W for works, D for services, or L for supplies. |
| `procurements[].cpv_codes[].code` | Common Procurement Vocabulary code classifying the goods, works, or services. |
| `procurements[].nuts_codes[].code` | Nomenclature of Territorial Units for Statistics (NUTS) code for the geographic location of the contract. |
| `total_count` | Total number of planned procurements matching the current filter. |

### Notes

- Pagination uses zero-based indexing with `page` and `page_size` (maximum 100), or cursor-style navigation by passing `next_page` as the `continuation` string to override `page`.
- Contact person details visible on the public website are not included in the response.
- To view full details for a specific record, pass `procurements[].id` to [tenderned-nl/get-planned-procurement](get-planned-procurement.md).
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/list-planned-procurements.json`](../../../catalog/models/tenderned-nl/list-planned-procurements.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/list-planned-procurements
