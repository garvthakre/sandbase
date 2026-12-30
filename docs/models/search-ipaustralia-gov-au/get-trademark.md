# IP Australia trade mark search Get Trademark API: pricing, parameters and code examples

`search-ipaustralia-gov-au/get-trademark` · data API · IP Australia trade mark search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ip-australia-trade-mark-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=search-ipaustralia-gov-au%2Fget-trademark#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After a search returned a trade mark number, or with a pasted /trademarks/search/view/{number} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=search-ipaustralia-gov-au%2Fget-trademark#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=search-ipaustralia-gov-au%2Fget-trademark#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "search-ipaustralia-gov-au/get-trademark", "number": "938278"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('search-ipaustralia-gov-au/get-trademark', {'number': '938278'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("search-ipaustralia-gov-au/get-trademark", {
  "number": "938278"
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
	result, err := c.Run(ctx, "search-ipaustralia-gov-au/get-trademark", sandbase.Params{
		"number": "938278",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/search-ipaustralia-gov-au/get-trademark` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `number` | string | yes | Australian trade mark number (digits, e.g. 938278) or a pasted search.ipaustralia.gov.au/trademarks/search/view/{number} or /trademarks/mobile/view/{number} URL.  |

## Details

This API retrieves the full public registry record for a single Australian trade mark by its registration number or IP Australia view URL. It returns registration status, key dates, associated goods and services classes, owner details, image assets, and event logs.

### Use cases

- Checking the current registration and renewal status of an Australian trade mark.
- Extracting owner names and service addresses for legal or due diligence reviews.
- Reviewing the specific goods and services covered within registered Nice classes.
- Auditing publication events and historical lifecycle changes for a mark.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/search-ipaustralia-gov-au/get-trademark" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"number": "938278"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `number` | string | Yes | Australian trade mark number (digits, e.g. 938278) or a pasted search.ipaustralia.gov.au/trademarks/search/view/{number} or /trademarks/mobile/view/{number} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address_for_service": [
    {
      "address": "Level 4, 7 Macquarie Place, Sydney, NSW, 2000, AUSTRALIA",
      "name": "Davies Collison Cave Pty Ltd"
    }
  ],
  "classes": [
    "29"
  ],
  "dates": [
    {
      "date": "2032-12-18",
      "label": "Renewal due"
    }
  ],
  "defensive_marks": [],
  "entered_on_register_date": "2003-07-25",
  "filing_date": "2002-12-18",
  "goods_services": [
    {
      "class": "29",
      "description": "Meat, fish, poultry and game; meat extracts; preserved, dried and cooked fruits and vegetables; jellies, jams; eggs, milk and other dairy products; edible oi..."
    }
  ],
  "history": [
    {
      "date": "2022-10-27",
      "description": "IP Right Renewed correspondence sent",
      "event_description": null,
      "new_details": null,
      "previous_details": null
    }
  ],
  "image_description": "WORD IN DIAMOND,ROUNDED-CORNERS IN RECT.",
  "image_url": "https://cdn2.search.ipaustralia.gov.au/938278/TRADE_MARK/T21091971/1.0/T21091971.MEDIUM.JPG",
  "indexing_constituents": {
    "image": [
      "DIAMOND"
    ],
    "word": [
      "VEGEMITE"
    ]
  },
  "kind": "Figurative",
  "number": "938278",
  "observed_at_ms": 1798437041362,
  "owners": [
    {
      "address": "23 Ridge St, BEGA, NSW, 2550, AUSTRALIA",
      "name": "Bega Cheese Limited"
    }
  ],
  "priority_basis": "Filing",
  "priority_date": "2002-12-18",
  "registered_from_date": "2002-12-18",
  "renewal_due_date": "2032-12-18",
  "source_url": "https://search.ipaustralia.gov.au/trademarks/search/view/938278/details?h=1",
  "status": "Registered",
  "status_detail": "Registered/protected",
  "view_url": "https://search.ipaustralia.gov.au/trademarks/search/view/938278",
  "words": "VEGEMITE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `number` | The unique identifying trade mark number issued by IP Australia as a string of digits. |
| `words` | The word or phrase elements that comprise the trade mark. |
| `status` | The primary legal standing of the trade mark, such as 'Registered'. |
| `classes[]` | The Nice classification numbers assigned to the trade mark as strings. |
| `owners[].name` | The legal name of the entity or individual holding ownership of the trade mark. |
| `owners[].address` | The registered postal address of the trade mark owner. |
| `goods_services[].description` | The itemized text detailing the products or services protected under a specific class. |
| `image_url` | The direct HTTPS URL linking to the visual asset for figurative or composite marks. |
| `renewal_due_date` | The next required renewal deadline in ISO 8601 (YYYY-MM-DD) format. |
| `history[].description` | A summary description of an administrative event, notification, or action in the mark's timeline. |

### Notes

- The `number` parameter accepts either numeric digits (e.g., '938278') or full IP Australia trade mark search URLs.
- If you need to discover trade mark numbers by keywords or applicant names first, query [search-ipaustralia-gov-au/search-trademarks](search-trademarks.md).
- All calendar dates, including `filing_date` and `renewal_due_date`, are formatted as YYYY-MM-DD strings.
- Data comes from IP Australia trade mark search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/search-ipaustralia-gov-au/get-trademark.json`](../../../catalog/models/search-ipaustralia-gov-au/get-trademark.json) · Store page: https://www.sandbase.ai/model/search-ipaustralia-gov-au/get-trademark
