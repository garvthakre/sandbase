# HiBid Auctioneers API: pricing, parameters and code examples

`hibid/auctioneers` · data API · HiBid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hibid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hibid%2Fauctioneers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find an auctioneer_id for `search_auctions`, or to resolve an auctioneer subdomain (its site id) to the company record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fauctioneers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fauctioneers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hibid/auctioneers", "auctioneer_id": "87212"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hibid/auctioneers', {'auctioneer_id': '87212'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hibid/auctioneers", {
  "auctioneer_id": "87212"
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
	result, err := c.Run(ctx, "hibid/auctioneers", sandbase.Params{
		"auctioneer_id": "87212",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hibid/auctioneers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An auctioneer page URL, https://hibid.com/auctioneer/{id}/{slug}, optionally with HiBid's region prefix.  |
| `name` | string |  | Company name or its beginning (wildcard match).  |
| `page` | number |  | Page.  |
| `state` | string |  | Two-letter US state or Canadian province code. Pattern: ^[A-Za-z]{2}$.  |
| `page_size` | number |  | Page size.  |
| `auctioneer_id` | string |  | Look up one auction company by HiBid company id, e.g. 87212. Pattern: ^[0-9]{1,12}$.  |

## Details

The HiBid Auctioneers API queries the HiBid auction company directory to return business profiles, contact details, and locations. It accepts filters such as an auctioneer ID, company name prefix, state or province code, or a full auctioneer URL. Use it to resolve company identifiers or discover auction houses operating in specific regions.

### Use cases

- Find an auctioneer ID to filter events in [hibid/search-auctions](search-auctions.md).
- Resolve a HiBid auctioneer profile URL to its canonical company details and identifiers.
- Look up verified contact information, phone numbers, and physical addresses for an auction house.
- Search for active auction companies located within a specific US state or Canadian province.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hibid/auctioneers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auctioneer_id": "87212"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auctioneer_id` | string | No | Look up one auction company by HiBid company id, e.g. 87212. Pattern: ^[0-9]{1,12}$. |
| `name` | string | No | Company name or its beginning (wildcard match). |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `state` | string | No | Two-letter US state or Canadian province code. Pattern: ^[A-Za-z]{2}$. |
| `url` | string | No | An auctioneer page URL, https://hibid.com/auctioneer/{id}/{slug}, optionally with HiBid's region prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctioneers": [
    {
      "address": "162 Charlotte St Uptown",
      "city": "Saint John",
      "country": "Canada",
      "id": "87212",
      "logo_url": "https://cdn.hibid.com/img.axd?id=8349360976&wid=&rwl=false&p=&ext=&w=1136&h=640&t=&lp=&c=true&wt=false&sz=MAX&checksum=7BlXDHOQ24YnRdR7olMWcj6jVkUr%2bDUT",
      "name": "Citadel Gallery Auctions",
      "phone": "506-651-0318 / 506-642-9004",
      "postal_code": "E2L 2J7",
      "state": "NB",
      "url": "https://hibid.com/auctioneer/87212",
      "website": "www.citadelgalleryauctions.com"
    }
  ],
  "count": 1,
  "filters": {
    "auctioneer_id": "87212",
    "name": null,
    "state": null
  },
  "has_next": false,
  "next_page": null,
  "observed_at_ms": 1798477224307,
  "page": 1,
  "page_size": 1,
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctioneers[].id` | Unique HiBid numerical identifier for the auction company as a string. |
| `auctioneers[].name` | The legal or operating business name of the auctioneer. |
| `auctioneers[].address` | Street address of the auctioneer's physical location or office. |
| `auctioneers[].city` | City name where the auctioneer is located. |
| `auctioneers[].state` | Two-letter abbreviation of the US state or Canadian province. |
| `auctioneers[].postal_code` | Postal or ZIP code of the business address. |
| `auctioneers[].phone` | Primary business phone numbers, often separated by a slash. |
| `auctioneers[].logo_url` | Direct URL to the company's hosted logo image asset. |
| `auctioneers[].website` | External website URL for the auction company. |
| `total_count` | Total number of auctioneer records matching the submitted query parameters. |

### Notes

- State filters require a standard two-letter US state or Canadian province code (e.g., 'NB', 'CA').
- Auctioneer IDs are numeric strings up to 12 digits that can be passed directly into [hibid/search-auctions](search-auctions.md).
- Pagination is handled using the 'page' and 'page_size' parameters, with pagination state tracked via 'has_next' and 'next_page'.
- Data comes from HiBid and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hibid/auctioneers.json`](../../../catalog/models/hibid/auctioneers.json) · Store page: https://www.sandbase.ai/model/hibid/auctioneers
