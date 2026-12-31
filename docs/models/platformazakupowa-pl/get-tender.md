# Platforma Zakupowa Tender Details API: pricing, parameters and code examples

`platformazakupowa-pl/get-tender` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Fget-tender#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full record for an `id` returned by search_tenders; for platformazakupowa.pl tenders, `proceeding_id` links to get_proceeding for the live source page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fget-tender#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fget-tender#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/get-tender", "tender_id": "dba159b5-8641-53ed-8403-6efdc2e2b219"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/get-tender', {'tender_id': 'dba159b5-8641-53ed-8403-6efdc2e2b219'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/get-tender", {
  "tender_id": "dba159b5-8641-53ed-8403-6efdc2e2b219"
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
	result, err := c.Run(ctx, "platformazakupowa-pl/get-tender", sandbase.Params{
		"tender_id": "dba159b5-8641-53ed-8403-6efdc2e2b219",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/get-tender` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a Platforma Ofertowa tender page URL, https://platformaofertowa.pl/{pl\|en}/tender/{uuid}.  |
| `tender_id` | string |  | Tender uuid from search_tenders. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `include_attachments` | boolean |  | Also fetch the attachment list (one extra request).  |

## Details

Retrieves the full record for a single public tender from the Platforma Ofertowa index using its UUID or canonical page URL. The response contains procurement metadata, buyer and issuer profiles, evaluation criteria, CPV codes, and by default, a list of downloadable tender attachments.

### Use cases

- Fetch complete procurement specifications, evaluation criteria, and HTML descriptions for a tender found via [platformazakupowa-pl/search-tenders](search-tenders.md).
- Obtain direct file download URLs and SHA-256 checksums for tender attachment documents.
- Extract the source proceeding ID to query live proceeding data using [platformazakupowa-pl/get-proceeding](get-proceeding.md).
- Inspect the issuer's legal identity, tax identifiers (NIP/tax_id), and registered street address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/get-tender" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tender_id": "dba159b5-8641-53ed-8403-6efdc2e2b219"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_attachments` | boolean | No | Also fetch the attachment list (one extra request). |
| `tender_id` | string | No | Tender uuid from search_tenders. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `url` | string | No | Alternatively a Platforma Ofertowa tender page URL, https://platformaofertowa.pl/{pl/en}/tender/{uuid}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [
    {
      "checksum": "2c093ab6107f7d4043467645a356bba57933df0a156e3e80f75f2e309b4401a7",
      "download_url": "https://api.platformaofertowa.pl/tenders/attachment/download/33ca1da8-e83f-431c-91f3-372490346574",
      "file_exists": true,
      "file_name": "Załącznik nr 1 - Istotne Parametry Szacowanego Zamówienia.pdf",
      "file_size": 175232,
      "id": "33ca1da8-e83f-431c-91f3-372490346574",
      "mime_type": "application/pdf",
      "published_at": "2026-09-28T09:45:42+02:00",
      "source": "tender"
    }
  ],
  "buyer_slug": "uw-opolski",
  "contract_nature": "supplies",
  "country": "PL",
  "cpv_codes": [
    "32562000"
  ],
  "created_at": "2026-10-23T20:56:14+02:00",
  "criteria": [
    {
      "description": "Wartość oferty",
      "name": "Cena",
      "weight": "0"
    }
  ],
  "deposit_description": null,
  "deposit_required": false,
  "description_html": "<p><span></span></p><p><span>Szanowni Państwo,  </span></p><p><span>informujemy, że poniższe postępowanie ma charakter szacowania wartości zamówienia.</span>...",
  "enrichment": {
    "industry": "telekomunikacja",
    "nuts3": [
      "PL524"
    ],
    "platform_name": "openNexus",
    "tags": [
      "wkładki światłowodowe"
    ]
  },
  "eu_funded": null,
  "has_result": false,
  "id": "dba159b5-8641-53ed-8403-6efdc2e2b219",
  "issuers": [
    {
      "address": {
        "city": "Opole",
        "country": null,
        "nuts3": null,
        "postal_code": "45-082",
        "region": null,
        "street": "Piastowska 14"
      },
      "id": "061e40bd-2315-4af1-a3ac-d6217c665d1f",
      "krs": null,
      "nip": "7541116953",
      "regon": null,
      "tax_id": "PL7541116953",
      "title": "Opolski Urząd Wojewódzki w Opolu"
    }
  ],
  "mode_identifier": null,
  "observed_at_ms": 1798442686101,
  "offer_validity_deadline": null,
  "origin_urls": [
    "https://platformazakupowa.pl/transakcja/1381627"
  ],
  "procedure": "internal",
  "proceeding_id": 1381627,
  "proceeding_url": "https://platformazakupowa.pl/transakcja/1381627",
  "provider": "pz",
  "publication_date": "2026-09-28T09:55:00+02:00",
  "realization_deadline": null,
  "reference_number": null,
  "source_extra": {
    "externalId": 1381627,
    "issuerUrl": "https://platformazakupowa.pl/pn/uw-opolski"
  },
  "status": 2,
  "submitting_offers_deadline": "2026-10-04T23:59:00+02:00",
  "tender_result": null,
  "title": "Szacowanie: Dostawa wkładek światłowodowych FlexOptix na potrzeby Opolskiego Urzędu Wojewódzkiego w Opolu",
  "url": "https://platformaofertowa.pl/pl/tender/dba159b5-8641-53ed-8403-6efdc2e2b219",
  "version_date": "2026-10-05T07:30:01+02:00",
  "website_url": "https://platformazakupowa.pl/transakcja/1381627",
  "website_urls": [
    "https://platformazakupowa.pl/transakcja/1381627"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique UUID identifying the tender in the platform index. |
| `title` | The official title and brief description of the public procurement notice. |
| `description_html` | The full text and scope of the tender formatted as raw HTML. |
| `submitting_offers_deadline` | The deadline for submitting bids, represented as an ISO 8601 timestamp with timezone offset. |
| `proceeding_id` | The internal numeric proceeding ID on platformazakupowa.pl, usable with the get-proceeding endpoint. |
| `criteria[].name` | The name of the evaluation criterion used to score submitted bids, such as price. |
| `issuers[].nip` | The Polish tax identification number (NIP) of the issuing authority. |
| `attachments[].download_url` | Direct HTTPS URL to download the specific tender file. |
| `attachments[].checksum` | SHA-256 hash string for validating the integrity of the downloaded file. |
| `cpv_codes[]` | Common Procurement Vocabulary (CPV) numeric classification codes describing the contract subject matter. |

### Notes

- You must identify the tender using either a standard UUID string in `tender_id` or a complete Platforma Ofertowa web address in `url`.
- Fetching attachments is enabled by default; set `include_attachments` to false to skip the extra lookup and speed up the response.
- For tenders hosted on platformazakupowa.pl, use `proceeding_id` with [platformazakupowa-pl/get-proceeding](get-proceeding.md) to access the live source proceeding details.
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/get-tender.json`](../../../catalog/models/platformazakupowa-pl/get-tender.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/get-tender
