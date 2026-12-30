# Platforma Zakupowa Search Tenders API: pricing, parameters and code examples

`platformazakupowa-pl/search-tenders` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Fsearch-tenders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find tenders by keyword or filters; follow `id` into get_tender and, for provider `pz`, `proceeding_id` into get_proceeding.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fsearch-tenders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fsearch-tenders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/search-tenders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/search-tenders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/search-tenders", {});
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
	result, err := c.Run(ctx, "platformazakupowa-pl/search-tenders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/search-tenders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page.  |
| `nuts3` | array |  | NUTS codes of the buyer locality (for example `PL911` Warsaw).  |
| `query` | string |  | Free-text query (Polish works best). Omit or leave empty to list by filters only.  |
| `active` | boolean |  | true: tenders still accepting offers; false: ended tenders.  |
| `offset` | number |  | Zero-based offset; pass the previous call's `next_offset` to continue.  |
| `sort_by` | string |  | Sort order; default deadline ascending for active, descending for ended.  |
| `provider` | string |  | Restrict to one index provider.  |
| `cpv_codes` | array |  | CPV codes (8 digits).  |
| `deadline_to` | string |  | Latest offer-submission deadline, ISO-8601. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]+)?)?(Z\|[+-][0-9]{2}:[0-9]{2})?)?$.  |
| `deadline_from` | string |  | Earliest offer-submission deadline, ISO-8601 (`2026-10-01` or `2026-10-01T00:00:00Z`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]+)?)?(Z\|[+-][0-9]{2}:[0-9]{2})?)?$.  |

## Details

This endpoint searches public tenders across Polish procurement sources, including platformazakupowa.pl, e-Zamówienia, and TED. It accepts optional filters for free-text search queries, status, CPV classification codes, NUTS-3 regional codes, submission deadline windows, and specific providers. Requests return a paginated list of tender summaries with issuing buyer details, criteria, and source references.

### Use cases

- Find active Polish public tenders matching specific CPV commodity codes.
- Monitor newly published tenders within a specific NUTS-3 geographic region such as Warsaw.
- Track tender proceedings nearing their offer submission deadline.
- Discover tender identifiers to retrieve complete tender notices or proceedings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/search-tenders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active` | boolean | No | true: tenders still accepting offers; false: ended tenders. |
| `cpv_codes` | array<string> | No | CPV codes (8 digits). |
| `deadline_from` | string | No | Earliest offer-submission deadline, ISO-8601 (`2026-10-01` or `2026-10-01T00:00:00Z`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]+)?)?(Z/[+-][0-9]{2}:[0-9]{2})?)?$. |
| `deadline_to` | string | No | Latest offer-submission deadline, ISO-8601. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]+)?)?(Z/[+-][0-9]{2}:[0-9]{2})?)?$. |
| `limit` | number | No | Results per page. |
| `nuts3` | array<string> | No | NUTS codes of the buyer locality (for example `PL911` Warsaw). |
| `offset` | number | No | Zero-based offset; pass the previous call's `next_offset` to continue. |
| `provider` | string | No | Restrict to one index provider. |
| `query` | string | No | Free-text query (Polish works best). Omit or leave empty to list by filters only. |
| `sort_by` | string | No | Sort order; default deadline ascending for active, descending for ended. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": true,
  "country": "PL",
  "has_more": true,
  "industry_aggregations": [
    {
      "count": 2,
      "name": "leki"
    }
  ],
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798437991233,
  "offset": 0,
  "page": 1,
  "provider": null,
  "query": null,
  "source_url": "https://platformaofertowa.pl/pl/tenders/tenders-list",
  "tenders": [
    {
      "accuracy": null,
      "buyer_slug": "copernicus",
      "contract_nature": "supplies",
      "cpv_codes": [],
      "created_at": "2026-12-28T07:06:25+01:00",
      "criteria": [
        {
          "description": "Wartość oferty",
          "name": "Cena",
          "weight": "100"
        }
      ],
      "deposit_description": null,
      "deposit_required": false,
      "enrichment": {
        "industry": "meble",
        "nuts3": [
          "PL634"
        ],
        "platform_name": "openNexus",
        "tags": [
          "meble domowe"
        ]
      },
      "eu_funded": null,
      "has_result": false,
      "id": "422f9a80-d1e2-566f-885b-aa8244a57334",
      "issuers": [
        {
          "address": {
            "city": "Gdańsk",
            "country": null,
            "nuts3": null,
            "postal_code": "80 – 803",
            "region": null,
            "street": "ul. Nowe Ogrody 1 – 6"
          },
          "id": "d7414472-fec2-4ac8-9640-b86e0c9d6c41",
          "krs": null,
          "nip": "5833162278",
          "regon": null,
          "tax_id": "PL5833162278",
          "title": "COPERNICUS Podmiot Leczniczy Sp. z o.o."
        }
      ],
      "mode_identifier": null,
      "offer_validity_deadline": null,
      "origin_urls": [
        "https://platformazakupowa.pl/transakcja/1431783"
      ],
      "procedure": "internal",
      "proceeding_id": 1431783,
      "proceeding_url": "https://platformazakupowa.pl/transakcja/1431783",
      "provider": "pz",
      "publication_date": "2026-12-23T07:28:00+01:00",
      "realization_deadline": null,
      "reference_number": null,
      "score": null,
      "source_extra": {
        "externalId": 1431783,
        "issuerUrl": "https://platformazakupowa.pl/pn/copernicus"
      },
      "status": 2,
      "submitting_offers_deadline": "2026-12-28T07:00:00+01:00",
      "tender_result": null,
      "title": "Półka na buty ABaj",
      "url": "https://platformaofertowa.pl/pl/tender/422f9a80-d1e2-566f-885b-aa8244a57334",
      "version_date": "2026-12-28T07:00:01+01:00",
      "website_url": "https://platformazakupowa.pl/transakcja/1431783",
      "website_urls": [
        "https://platformazakupowa.pl/transakcja/1431783"
      ]
    }
  ],
  "total_count": 9476,
  "total_pages": 948
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tenders[].id` | Unique UUID assigned to the tender notice across the aggregated index. |
| `tenders[].title` | Official title or description of the procurement proceeding in Polish. |
| `tenders[].submitting_offers_deadline` | Offer submission cutoff timestamp formatted as an ISO-8601 string with time zone offset. |
| `tenders[].provider` | Origin platform source identifier, such as 'pz' for platformazakupowa.pl or 'ted' for Tenders Electronic Daily. |
| `tenders[].proceeding_id` | Numeric proceeding identifier used by platformazakupowa.pl, or null for non-pz sources. |
| `tenders[].issuers[].title` | Official legal name of the contracting authority or purchasing organization. |
| `tenders[].issuers[].nip` | Polish tax identification number (NIP) of the purchasing authority. |
| `tenders[].enrichment.nuts3[]` | Array of NUTS-3 territorial codes representing the buyer's regional location. |
| `next_offset` | Integer offset value to supply in the subsequent request to fetch the next page of results. |
| `total_count` | Total number of tender notices matching the requested filter criteria. |

### Notes

- Pagination uses zero-based `offset` and `limit` parameters; supply `next_offset` from the response to fetch subsequent pages.
- Filter deadlines using ISO-8601 strings formatted as `YYYY-MM-DD` or full timestamps like `YYYY-MM-DDTHH:MM:SSZ`.
- Retrieve comprehensive tender records by passing `tenders[].id` to [platformazakupowa-pl/get-tender](get-tender.md).
- For tenders where `provider` is `pz`, pass `tenders[].proceeding_id` to [platformazakupowa-pl/get-proceeding](get-proceeding.md) for full proceeding documentation.
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/search-tenders.json`](../../../catalog/models/platformazakupowa-pl/search-tenders.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/search-tenders
