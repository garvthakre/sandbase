# CMS Medicare Drug Prices Negotiated Prices Search API: pricing, parameters and code examples

`cms/negotiated-prices-search` · data API · CMS Medicare Drug Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-medicare-drug-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cms%2Fnegotiated-prices-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For "what is Medicare's negotiated price for Eliquis in 2026 and 2027", "which drugs were selected for 2028", "does NDC 00169-4130-13 have a maximum fair price" or "which negotiated drugs were deselected".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cms%2Fnegotiated-prices-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cms%2Fnegotiated-prices-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cms/negotiated-prices-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cms/negotiated-prices-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cms/negotiated-prices-search", {});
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
	result, err := c.Run(ctx, "cms/negotiated-prices-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cms/negotiated-prices-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ndc` | string |  | An NDC-11 as 11 digits (`00169413013`) or hyphenated 5-4-2 (`00169-4130-13`), a hyphenated 10-digit NDC (`0169-4130-13`, 4-4-2, 5-3-2 or 5-4-1), or an NDC-9 product code (`00169-4130`, `001694130`). A bare 10-digit NDC…  |
| `drug` | string |  | Brand name or active ingredient, matched case-insensitively anywhere in the selected drug's name (which lists its brands) or active ingredient: `eliquis`, `Wegovy`, `semaglutide`, `insulin aspart`.  |
| `ipay` | number |  | Initial price applicability year, the first year a drug's negotiated price applies: 2026 (10 drugs), 2027 (15), 2028 (15, selected January 2026).  |
| `limit` | number |  | Most drugs to return; `total_count` counts every match.  |
| `include_ndcs` | boolean |  | List each NDC-11 with its per-unit prices. Defaults to true when `drug` or `ndc` is given, false otherwise, so a list of selected drugs stays compact; `ndc_count` is always given. With `ndc`, only the matching NDCs are…  |

## Details

Medicare's negotiated prices (maximum fair prices, MFPs) for the drugs CMS selected under the Inflation Reduction Act's Medicare Drug Price Negotiation Program, filtered by brand name or active ingredient, NDC or initial price applicability year; no filter lists every selected drug. Each drug has its brand names, active ingredient, initial price applicability year, a status (price in effect, agreed, pending or ended), the MFP per 30-day equivalent supply for each period including inflation adjustments, Part B HCPCS codes, CMS's deselection determination and MFP explanation file, and its NDC-11s with the per-unit MFP of each period, change type and remarks. No match is an empty result.

### When to use

For "what is Medicare's negotiated price for Eliquis in 2026 and 2027", "which drugs were selected for 2028", "does NDC 00169-4130-13 have a maximum fair price" or "which negotiated drugs were deselected". These are Medicare negotiated prices only: for what Medicare Part B pays per HCPCS code each quarter (ASP payment limits), use asp-pricing/payment_limits; for what pharmacies salary, use data-medicaid-gov prices/search (NADAC); for Medicare and Medicaid spending on a drug, use data-cms-gov drug-spending/search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cms/negotiated-prices-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `drug` | string | No | Brand name or active ingredient, matched case-insensitively anywhere in the selected drug's name (which lists its brands) or active ingredient: `eliquis`, `Wegovy`, `semaglutide`, `insulin aspart`. |
| `include_ndcs` | boolean | No | List each NDC-11 with its per-unit prices. Defaults to true when `drug` or `ndc` is given, false otherwise, so a list of selected drugs stays compact; `ndc_count` is always given. With `ndc`, only the matching NDCs are listed. |
| `ipay` | number | No | Initial price applicability year, the first year a drug's negotiated price applies: 2026 (10 drugs), 2027 (15), 2028 (15, selected January 2026). |
| `limit` | number | No | Most drugs to return; `total_count` counts every match. |
| `ndc` | string | No | An NDC-11 as 11 digits (`00169413013`) or hyphenated 5-4-2 (`00169-4130-13`), a hyphenated 10-digit NDC (`0169-4130-13`, 4-4-2, 5-3-2 or 5-4-1), or an NDC-9 product code (`00169-4130`, `001694130`). A bare 10-digit NDC is ambiguous and rejected. Matches the NDC-11, CMS's cross-referenced NDC-11 or the NDC-9. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "file_name": "CMS_Negotiation_Program_Selected_Drug_List_and_Maximum_Fair_Price_Data_File_20260921.csv",
  "file_url": "https://www.cms.gov/files/zip/selected-drug-list-negotiated-prices-also-known-maximum-fair-prices-statutezip.zip",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Drug Price Negotiation Program Selected Drug List and Negotiated Prices (Maximum Fair Prices...",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.cms.gov/about-cms/web-policies-important-links/about-website/link-to-us"
  },
  "results": [
    {
      "active_ingredient": "APIXABAN",
      "brand_names": [
        "ELIQUIS"
      ],
      "deselection": null,
      "hcpcs_codes": [],
      "initial_price_applicability_year": 2026,
      "mfp_explanation_url": "https://www.cms.gov/files/zip/mfp-explanation-eliquis.zip",
      "mfp_per_30_day_supply": [
        {
          "effective_date": "2026-01-01",
          "end_date": "2026-12-31",
          "price": 231
        }
      ],
      "ndc_count": 12,
      "ndcs": [
        {
          "hcpcs_code": null,
          "ndc": "00003089321",
          "ndc_5_4_2": "00003-0893-21",
          "ndc_9": "00003-0893",
          "prices": [
            {
              "as_of_date": "2024-08-15",
              "effective_date": "2026-01-01",
              "end_date": "2026-12-31",
              "hcpcs_dosage_price": null,
              "mfp_per_unit": 4.145072,
              "remarks": "Added for IPAY 2026 announcement. End dated to reflect inflation adjustment",
              "update_type": "End Date"
            }
          ],
          "xref_ndc": null
        }
      ],
      "selected_drug_name": "ELIQUIS; ELIQUIS SPRINKLE",
      "source_url": "https://www.cms.gov/initiatives/medicare-prescription-drug-affordability/overview/medicare-drug-price-negotiation-program/selected-drugs-negotiated-prices",
      "status": "price_in_effect",
      "status_label": "Negotiated price in effect since 2026-01-01"
    }
  ],
  "source_updated_at": "2026-09-21",
  "source_url": "https://www.cms.gov/initiatives/medicare-prescription-drug-affordability/overview/medicare-drug-price-negotiation-program/selected-drugs-negotiated-prices",
  "total_count": 1
}
```

### Notes

- Data comes from CMS Medicare Drug Prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cms/negotiated-prices-search.json`](../../../catalog/models/cms/negotiated-prices-search.json) · Store page: https://www.sandbase.ai/model/cms/negotiated-prices-search
