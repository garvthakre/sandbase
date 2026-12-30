# NYC Open Data Property Records Acris Document API: pricing, parameters and code examples

`data-cityofnewyork-us/property-records-acris-document` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fproperty-records-acris-document#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who sold to whom, for how much, on which lots, for a document id returned by `acris_documents`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-acris-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-acris-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/property-records-acris-document", "document_id": "2013100700087001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/property-records-acris-document', {'document_id': '2013100700087001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/property-records-acris-document", {
  "document_id": "2013100700087001"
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/property-records-acris-document", sandbase.Params{
		"document_id": "2013100700087001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/property-records-acris-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `document_id` | string | yes | ACRIS document id: 16 digits (`2013100700087001`), a legacy `BK_` or `FT_` + 13 digits (`BK_6830065000245`), or the ACRIS DocumentDetail URL carrying `doc_id=`.  |

## Details

This API returns complete details for a single NYC Automated City Register Information System (ACRIS) property document, including involved parties, associated parcel lots, document classification, and financial amounts. It accepts either a 16-character ACRIS document identifier or a direct ACRIS DocumentDetail URL.

### Use cases

- Identify buyers and sellers involved in a specific deed transfer along with their contact addresses.
- Verify the recorded sale amount and percentage of ownership transferred for a given property transaction.
- Retrieve all tax blocks and lots (BBLs) associated with a recorded mortgage or conveyance document.
- Inspect detailed party roles and legal lot descriptions for document IDs found using the [data-cityofnewyork-us/property-records-acris-documents](property-records-acris-documents.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/property-records-acris-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_id": "2013100700087001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_id` | string | Yes | ACRIS document id: 16 digits (`2013100700087001`), a legacy `BK_` or `FT_` + 13 digits (`BK_6830065000245`), or the ACRIS DocumentDetail URL carrying `doc_id=`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acris_url": "https://a836-acris.nyc.gov/DS/DocumentSearch/DocumentDetail?doc_id=2013100700087001",
  "crfn": "2013000417277",
  "doc_class": "DEEDS AND OTHER CONVEYANCES",
  "doc_type": "DEED",
  "doc_type_description": "DEED",
  "document_amount_usd": 111045119,
  "document_date": "2013-10-07",
  "document_id": "2013100700087001",
  "good_through_date": "2015-07-31",
  "modified_date": "2013-10-08",
  "observed_at_ms": 1798441464735,
  "parcel_count": 1,
  "parcels": [
    {
      "air_rights": false,
      "bbl": "1008350041",
      "block": 835,
      "borough": 1,
      "easement": false,
      "good_through_date": "2015-07-31",
      "lot": 41,
      "partial_lot": "E",
      "property_type": "OF",
      "street_name": "5TH AVENUE",
      "street_number": "350",
      "subterranean_rights": false,
      "unit": null
    }
  ],
  "parties": [
    {
      "address_1": "C/O MALKIN HOLDINGS LLC",
      "address_2": "ONE GRAND CENTRAL PLACE, 60 EAST 42ND STREET",
      "city": "NEW YORK",
      "country": "US",
      "good_through_date": "2015-07-31",
      "name": "EMPIRE STATE LAND ASSOCIATES L.L.C.",
      "party_type": 1,
      "role": "GRANTOR/SELLER",
      "state": "NY",
      "zip": "10165"
    }
  ],
  "party_count": 2,
  "percent_transferred": 100,
  "recorded_borough": 1,
  "recorded_datetime": "2013-10-08",
  "reel_number": 0,
  "reel_page": 0,
  "reel_year": 0,
  "source_urls": [
    "https://data.cityofnewyork.us/resource/bnx9-e6tj.json?document_id=2013100700087001&%24limit=5"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_id` | The unique 16-character ACRIS identifier for the recorded document. |
| `crfn` | City Register File Number assigned to the document. |
| `document_amount_usd` | The financial consideration, mortgage amount, or transfer value recorded on the document, in US dollars. |
| `doc_type_description` | Plain English label describing the document type, such as DEED or MORTGAGE. |
| `percent_transferred` | The percentage of property ownership interest transferred by the transaction. |
| `parcels[].bbl` | Ten-digit Borough-Block-Lot identifier for the parcel affected by the document. |
| `parcels[].street_number` | Street number of the property parcel listed in the legal recording. |
| `parties[].name` | Legal name of an individual or corporate entity listed on the document. |
| `parties[].role` | Functional role of the entity in the transaction, such as GRANTOR/SELLER or GRANTEE/BUYER. |
| `acris_url` | Direct URL to view the original document details page on the NYC Department of Finance ACRIS portal. |

### Notes

- Accepts standard 16-digit document IDs, legacy reel formats prefixed with BK_ or FT_ followed by 13 digits, or a full ACRIS DocumentDetail URL containing a doc_id parameter.
- Returns an invalid_input error if the document ID format is malformed, or a not_found error if the ID is valid but not yet ingested into the open data register.
- Use [data-cityofnewyork-us/property-records-acris-documents](property-records-acris-documents.md) to discover document IDs for a specific parcel before retrieving individual document details.
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/property-records-acris-document.json`](../../../catalog/models/data-cityofnewyork-us/property-records-acris-document.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/property-records-acris-document
