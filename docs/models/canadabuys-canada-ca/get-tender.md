# CanadaBuys open data Get Tender API: pricing, parameters and code examples

`canadabuys-canada-ca/get-tender` · data API · CanadaBuys open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadabuys-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=canadabuys-canada-ca%2Fget-tender#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_open_tenders, or when a user pastes a https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=canadabuys-canada-ca%2Fget-tender#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=canadabuys-canada-ca%2Fget-tender#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "canadabuys-canada-ca/get-tender", "reference_number": "PW-23-01027079"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('canadabuys-canada-ca/get-tender', {'reference_number': 'PW-23-01027079'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("canadabuys-canada-ca/get-tender", {
  "reference_number": "PW-23-01027079"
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
	result, err := c.Run(ctx, "canadabuys-canada-ca/get-tender", sandbase.Params{
		"reference_number": "PW-23-01027079",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/canadabuys-canada-ca/get-tender` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/<reference> URL.  |
| `reference_number` | string |  | CanadaBuys reference number, case-insensitive (e.g. `MX-443841357513`, `WS5445758570-Doc5921661571`, `cb-734-73375570`).  |
| `solicitation_number` | string |  | Buyer's solicitation number, case-insensitive (e.g. `W8482-275463/A`). When several open notices share it, the most recently published is returned and the rest are listed in `related_reference_numbers`.  |

## Details

This API retrieves the full public record for a single active Canadian federal tender using its reference number, solicitation number, or official notice URL. It returns comprehensive procurement details including status, dates, descriptions, buyer information, classification codes, and links to relevant bidding documents. Only notices that are currently open for bidding are available through this endpoint.

### Use cases

- Look up full procurement details after obtaining an identifier from the search open tenders endpoint.
- Resolve a pasted CanadaBuys tender notice URL directly into structured procurement data.
- Track closing dates and document links for a specific federal solicitation number.
- Extract classification codes like GSIN and UNSPSC to verify bid qualification requirements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/canadabuys-canada-ca/get-tender" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference_number": "PW-23-01027079"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `reference_number` | string | No | CanadaBuys reference number, case-insensitive (e.g. `MX-443841357513`, `WS5445758570-Doc5921661571`, `cb-734-73375570`). |
| `solicitation_number` | string | No | Buyer's solicitation number, case-insensitive (e.g. `W8482-275463/A`). When several open notices share it, the most recently published is returned and the rest are listed in `related_reference_numbers`. |
| `url` | string | No | A https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/<reference> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "amendment_date": null,
  "amendment_number": "000",
  "attachment_urls": [
    "https://canadabuys.canada.ca/documents/pub/att/2023/02/22/f1d0127504079d26770ed99da21d5f2e/rfsa_5p420-20-0315-b.pdf"
  ],
  "buyer": {
    "address_line": "30 Victoria Street",
    "city": "Gatineau",
    "country": "Canada",
    "name": "Parks Canada",
    "postal_code": "J8X 0B3",
    "province": "Quebec"
  },
  "buyer_name": "Parks Canada",
  "categories": [
    {
      "code": "SRV",
      "label": "Services",
      "name": "services"
    }
  ],
  "closing_date_time": "2100-03-31T16:00:00",
  "description": "Duration of contract: The Supply Arrangement has no defined end-date and will remain valid until such time as Canada no longer considers it to be advantageou...",
  "end_user_entity": "Parks Canada",
  "end_user_entity_address": "30 Victoria Street,Gatineau,Quebec,J8X 0B3,Canada",
  "expected_contract_end_date": null,
  "expected_contract_start_date": null,
  "external_notice_urls": [],
  "gsin": [
    {
      "code": "F010B",
      "description": "Forestry Services, Not Elsewhere Specified"
    }
  ],
  "limited_tendering_reason": null,
  "notice_type": "Request for Supply Arrangement",
  "notice_url": "https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/pw-23-01027079",
  "observed_at_ms": 1798442666307,
  "procurement_method": "Competitive - Open bidding",
  "publication_date": "2023-02-22",
  "reference_number": "PW-23-01027079",
  "regions_of_delivery": [
    "British Columbia"
  ],
  "regions_of_opportunity": [
    "Canada"
  ],
  "related_reference_numbers": [],
  "selection_criteria": null,
  "solicitation_number": "5P420-20-0315/B",
  "source": {
    "attribution": "Contains information licensed under the Open Government Licence – Canada (CanadaBuys open data, Public Services and Procurement Canada).",
    "file_url": "https://canadabuys.canada.ca/opendata/pub/openTenderNotice-ouvertAvisAppelOffres.csv",
    "last_modified": "Sun, 27 Dec 2026 11:20:16 GMT",
    "licence": "Open Government Licence - Canada",
    "licence_url": "https://open.canada.ca/en/open-government-licence-canada"
  },
  "status": "Open",
  "title": "Parks Canada Agency Supply Arrangement - Extraction, Air Separation, Stratification and Propagation of Whitebark and Limber Pine Seeds, Mountain Parks Region",
  "trade_agreements": [
    "Canadian Free Trade Agreement (CFTA)"
  ],
  "unspsc": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `reference_number` | The unique CanadaBuys identifier for the tender notice. |
| `solicitation_number` | The procuring organization's internal solicitation identifier. |
| `closing_date_time` | The bid submission deadline formatted as an ISO 8601 timestamp (YYYY-MM-DDTHH:MM:SS). |
| `buyer.name` | The legal name of the federal entity issuing the tender notice. |
| `buyer.address_line` | The street address for the purchasing office. |
| `attachment_urls[]` | Direct URLs to download procurement attachments, documents, or bid packages. |
| `gsin[].code` | The Goods and Services Identification Number classification code assigned to the procurement. |
| `regions_of_delivery[]` | Provinces, territories, or geographic regions where the goods or services will be delivered. |
| `procurement_method` | The bidding method used for the solicitation, such as competitive open bidding. |

### Notes

- Requests can identify a tender using `reference_number`, `solicitation_number`, or the canonical `url` parameter.
- Only currently open tenders are supported; notices that are closed return a not found response, and historical awards must be retrieved via [canadabuys-canada-ca/search-awards](search-awards.md).
- If a `solicitation_number` links to multiple open notices, the API returns the most recently published record and includes alternate references in `related_reference_numbers`.
- Contact officer personal information (names, emails, and phone numbers) is omitted under the Open Government Licence and must be accessed directly via `notice_url`.
- Data comes from CanadaBuys open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/canadabuys-canada-ca/get-tender.json`](../../../catalog/models/canadabuys-canada-ca/get-tender.json) · Store page: https://www.sandbase.ai/model/canadabuys-canada-ca/get-tender
