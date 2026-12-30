# UK IPO trade mark register Search Owners API: pricing, parameters and code examples

`trademarks-ipo-gov-uk/search-owners` · data API · UK IPO trade mark register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-ipo-trade-mark-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trademarks-ipo-gov-uk%2Fsearch-owners#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you know a company or person name but not a trade mark number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Fsearch-owners#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Fsearch-owners#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trademarks-ipo-gov-uk/search-owners", "name": "Unilever"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trademarks-ipo-gov-uk/search-owners', {'name': 'Unilever'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trademarks-ipo-gov-uk/search-owners", {
  "name": "Unilever"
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
	result, err := c.Run(ctx, "trademarks-ipo-gov-uk/search-owners", sandbase.Params{
		"name": "Unilever",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trademarks-ipo-gov-uk/search-owners` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Owner name or part of it, as the register spells it (case-insensitive substring match on the site). At least one of name or postcode is required.  |
| `page` | number |  | 1-based result page; the site serves 20 owners per page.  |
| `postcode` | string |  | UK postcode in standard format, e.g. SN16 0RP.  |

## Details

This API searches the UK Intellectual Property Office (IPO) owner index by owner name, UK postcode, or both. It returns a paginated list of matching trade mark owners alongside their registered address and IPO client ID. You can use the returned client ID to query registered trade marks owned by that entity.

### Use cases

- Look up a business or person by name to find their UK IPO client ID when you do not have a trade mark number.
- Identify all UK trade mark owner entities registered at a specific UK postcode.
- Resolve different legal entity variations and historical registration addresses for a single brand name.
- Retrieve the client ID needed to fetch an owner's portfolio using the list-owner-marks endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trademarks-ipo-gov-uk/search-owners" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Unilever"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Owner name or part of it, as the register spells it (case-insensitive substring match on the site). At least one of name or postcode is required. |
| `page` | number | No | 1-based result page; the site serves 20 owners per page. |
| `postcode` | string | No | UK postcode in standard format, e.g. SN16 0RP. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "name": "Unilever",
  "next_page": 2,
  "observed_at_ms": 1798442559246,
  "owners": [
    {
      "address": "Unilever House 100 Victoria Embankment London EC4Y 0DY, United Kingdom",
      "client_id": "1435600",
      "marks_url": "https://trademarks.ipo.gov.uk/ipo-tmowner/page/search?id=1435600&domain=1",
      "name": "Unilever Plc"
    }
  ],
  "page": 1,
  "postcode": null,
  "source_url": "https://trademarks.ipo.gov.uk/ipo-tmowner/page/Results?Postcode=&Name=Unilever&page=1",
  "total_owners": 41,
  "total_pages": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `owners[].client_id` | The unique UK IPO identifier for the owner, required when querying marks via the list-owner-marks API. |
| `owners[].name` | The registered legal name of the trade mark owner. |
| `owners[].address` | The full postal address registered for the owner with the UK IPO. |
| `owners[].marks_url` | The official UK IPO search URL that lists all trade marks registered under this client ID. |
| `page` | The current 1-based page number returned in this response. |
| `next_page` | The 1-based index of the subsequent page, or null if there are no further pages. |
| `total_owners` | The total count of matching owner records across all pages. |
| `total_pages` | The total number of available result pages based on 20 owners per page. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- At least one of 'name' or 'postcode' is required in the request.
- Results are paginated with 20 owner records per page using the 1-based 'page' parameter.
- Queries that match no records return an empty 'owners' array with 'total_owners' set to 0, rather than an error.
- Pass the returned 'client_id' to [trademarks-ipo-gov-uk/list-owner-marks](list-owner-marks.md) to view an owner's trade marks.
- Data comes from UK IPO trade mark register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trademarks-ipo-gov-uk/search-owners.json`](../../../catalog/models/trademarks-ipo-gov-uk/search-owners.json) · Store page: https://www.sandbase.ai/model/trademarks-ipo-gov-uk/search-owners
