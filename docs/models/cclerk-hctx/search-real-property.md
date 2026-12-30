# Harris County Clerk records search Real Property API: pricing, parameters and code examples

`cclerk-hctx/search-real-property` · data API · Harris County Clerk records search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/harris-county-clerk-records-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cclerk-hctx%2Fsearch-real-property#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need recorded real property instruments in Harris County, Texas (Houston) by date, party name, instrument type or legal description; follow up with `get_real_property_record` for one file number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fsearch-real-property#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fsearch-real-property#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cclerk-hctx/search-real-property", "file_number": "RP-2026-375745"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cclerk-hctx/search-real-property', {'file_number': 'RP-2026-375745'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cclerk-hctx/search-real-property", {
  "file_number": "RP-2026-375745"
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
	result, err := c.Run(ctx, "cclerk-hctx/search-real-property", sandbase.Params{
		"file_number": "RP-2026-375745",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cclerk-hctx/search-real-property` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lot` | string |  | Lot.  |
| `page` | string |  | Deed record page (older recordings). Pattern: ^[0-9]{1,3}$.  |
| `unit` | string |  | Unit.  |
| `block` | string |  | Block.  |
| `tract` | string |  | Tract.  |
| `outlot` | string |  | Outlot.  |
| `volume` | string |  | Deed record volume (older recordings). Pattern: ^[0-9]{1,4}$.  |
| `date_to` | string |  | Last file date, MM/DD/YYYY or YYYY-MM-DD. Pattern: ^([0-9]{4}-[0-9]{2}-[0-9]{2}\|[0-9]{1,2}/[0-9]{1,2}/[0-9]{4})$.  |
| `grantee` | string |  | Grantee name, last name first, no punctuation.  |
| `grantor` | string |  | Grantor name, last name first, no punctuation (e.g. LYONS DONALD).  |
| `reserve` | string |  | Reserve.  |
| `section` | string |  | Section.  |
| `trustee` | string |  | Trustee name, last name first, no punctuation.  |
| `abstract` | string |  | Abstract.  |
| `date_from` | string |  | First file date, MM/DD/YYYY or YYYY-MM-DD. Pattern: ^([0-9]{4}-[0-9]{2}-[0-9]{2}\|[0-9]{1,2}/[0-9]{1,2}/[0-9]{4})$.  |
| `film_code` | string |  | Legacy microfilm code of older recordings, e.g. Y611706. Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `description` | string |  | Subdivision or legal description text (e.g. OAK FOREST).  |
| `file_number` | string |  | Recording file number, e.g. RP-2026-375745 (post-2013 form RP-YYYY-NNNNNN). Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `instrument_type` | string |  | Instrument type code exactly as listed by `list_instrument_types` (e.g. DEED, D/T, AFFT). Matches the code, not the description.  |

## Details

This API searches the Harris County Clerk real property recording index for recorded land and property instruments in Harris County, Texas. It accepts search criteria such as recording file numbers, party names, date ranges, instrument types, and legal description components. Results include up to 200 matching records sorted newest first with associated parties, legal descriptions, page counts, and document image links.

### Use cases

- Look up all deeds, liens, or releases recorded under a specific property owner's name.
- Retrieve recorded instruments tied to a specific subdivision, block, or lot.
- Track new real estate recordings filed within a specific date range using instrument type codes.
- Resolve a known Harris County recording file number to inspect its party lists and document page count.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cclerk-hctx/search-real-property" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"file_number": "RP-2026-375745"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `abstract` | string | No | Abstract. |
| `block` | string | No | Block. |
| `date_from` | string | No | First file date, MM/DD/YYYY or YYYY-MM-DD. Pattern: ^([0-9]{4}-[0-9]{2}-[0-9]{2}/[0-9]{1,2}/[0-9]{1,2}/[0-9]{4})$. |
| `date_to` | string | No | Last file date, MM/DD/YYYY or YYYY-MM-DD. Pattern: ^([0-9]{4}-[0-9]{2}-[0-9]{2}/[0-9]{1,2}/[0-9]{1,2}/[0-9]{4})$. |
| `description` | string | No | Subdivision or legal description text (e.g. OAK FOREST). |
| `file_number` | string | No | Recording file number, e.g. RP-2026-375745 (post-2013 form RP-YYYY-NNNNNN). Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `film_code` | string | No | Legacy microfilm code of older recordings, e.g. Y611706. Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `grantee` | string | No | Grantee name, last name first, no punctuation. |
| `grantor` | string | No | Grantor name, last name first, no punctuation (e.g. LYONS DONALD). |
| `instrument_type` | string | No | Instrument type code exactly as listed by `list_instrument_types` (e.g. DEED, D/T, AFFT). Matches the code, not the description. |
| `lot` | string | No | Lot. |
| `outlot` | string | No | Outlot. |
| `page` | string | No | Deed record page (older recordings). Pattern: ^[0-9]{1,3}$. |
| `reserve` | string | No | Reserve. |
| `section` | string | No | Section. |
| `tract` | string | No | Tract. |
| `trustee` | string | No | Trustee name, last name first, no punctuation. |
| `unit` | string | No | Unit. |
| `volume` | string | No | Deed record volume (older recordings). Pattern: ^[0-9]{1,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "criteria": {
    "abstract": null,
    "block": null,
    "date_from": null,
    "date_to": null,
    "description": null,
    "file_number": "RP-2026-375745",
    "film_code": null,
    "grantee": null,
    "grantor": null,
    "instrument_type": null,
    "lot": null,
    "outlot": null,
    "page": null,
    "reserve": null,
    "section": null,
    "tract": null,
    "trustee": null,
    "unit": null,
    "volume": null
  },
  "observed_at_ms": 1798476792162,
  "records": [
    {
      "document_access": "registered_login_required",
      "document_url": "https://www.cclerk.hctx.net/applications/websearch/EComm/ViewEdocs.aspx?ID=ihpahpMbvcoWkF5RdbzIVf1JK3STjBfyXCCiXbmP04f9wrWFFkv3vmN9bJbn4cAiAizA7BCV5LgisL86I9...",
      "file_date": "09/15/2026",
      "file_date_iso": "2026-09-15",
      "file_number": "RP-2026-375745",
      "film_code": "RP-2026-375745",
      "has_related_documents": true,
      "instrument_type": "DEED",
      "legal_descriptions": [
        {
          "abstract": null,
          "block": "9",
          "comment": null,
          "description": "DEERBROOK ESTATES AMEDING PLAT NO 1",
          "lot": "20",
          "misc": null,
          "outlot": null,
          "reserve": null,
          "section": "1",
          "tract": null,
          "unit": null
        }
      ],
      "page": null,
      "page_count": 7,
      "parties": [
        {
          "name": "LYONS DONALD A SR",
          "role": "Grantor"
        }
      ],
      "volume": null
    }
  ],
  "results_url": "https://www.cclerk.hctx.net/applications/websearch/RP_R.aspx?ID=ELD/2XNlulRHzKZT6qnlkv/ScMAfrY1pAXmQDiOW/H4KpTjLyq1XeOmvqdEZJTWB80480ANQQbs4KTd8s4DAZZPkOFY1D...",
  "source": "https://www.cclerk.hctx.net/applications/websearch/RP.aspx",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of recording records returned in the response array. |
| `truncated` | Boolean indicating whether results were capped at the 200-row limit without pagination. |
| `records[].file_number` | The official county recording file identifier, such as RP-2026-375745. |
| `records[].file_date_iso` | The recording date formatted as YYYY-MM-DD. |
| `records[].instrument_type` | The instrument classification code, such as DEED or D/T. |
| `records[].page_count` | Total number of pages contained in the recorded document. |
| `records[].parties[].name` | Full name of the party listed on the instrument, formatted last name first without punctuation. |
| `records[].parties[].role` | Role of the party on the document, such as Grantor or Grantee. |
| `records[].legal_descriptions[].description` | Subdivision name or descriptive text representing the property location. |
| `records[].document_url` | Direct URL to view the scanned document on the county website, requiring a registered account login. |

### Notes

- Searches cap at 200 records with no pagination; when `truncated` is true, narrow your query by date range or instrument type to see additional records.
- Party names must be entered last name first without punctuation (prefix match), and dates accept either MM/DD/YYYY or YYYY-MM-DD format.
- Valid values for `instrument_type` must be exact codes obtained from [cclerk-hctx/list-instrument-types](list-instrument-types.md).
- Once you have a specific file number, you can look up its full single-document profile using [cclerk-hctx/get-real-property-record](get-real-property-record.md).
- Data comes from Harris County Clerk records search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cclerk-hctx/search-real-property.json`](../../../catalog/models/cclerk-hctx/search-real-property.json) · Store page: https://www.sandbase.ai/model/cclerk-hctx/search-real-property
