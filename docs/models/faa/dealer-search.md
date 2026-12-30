# FAA public records Dealer Search API: pricing, parameters and code examples

`faa/dealer-search` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Fdealer-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find whether a company holds (or held) an FAA dealer aircraft registration certificate.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fdealer-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fdealer-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/dealer-search", "dealer_name": "CIRRUS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/dealer-search', {'dealer_name': 'CIRRUS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/dealer-search", {
  "dealer_name": "CIRRUS"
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
	result, err := c.Run(ctx, "faa/dealer-search", sandbase.Params{
		"dealer_name": "CIRRUS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/dealer-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `dealer_name` | string | yes | Dealer name or its beginning, e.g. CIRRUS.  |

## Details

This API returns FAA aircraft dealer registration certificates matched by business name, covering both active and expired records. It provides certificate numbers, legal entity names, mailing addresses, ownership types, and issuance and expiration dates. Queries require a dealer name prefix and an optional page number.

### Use cases

- Verify whether an aircraft broker holds a valid, active FAA dealer certificate prior to closing a transaction.
- Review historical certification dates and past registered addresses for an aviation dealer.
- Confirm the legal entity structure of an aircraft dealer against state business filings.
- Audit aircraft sales companies to identify expired or lapsed dealer registrations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/dealer-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dealer_name": "CIRRUS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dealer_name` | string | Yes | Dealer name or its beginning, e.g. CIRRUS. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "dealer_name": "CIRRUS",
  "dealers": [
    {
      "address": "110 N NEWSTEAD AVE APT 304, SAINT LOUIS, MO 63108-2268",
      "certificate_number": "D004539",
      "expiration_date": "2015-03-14",
      "issue_date": "2014-03-15",
      "name": "CIRRUS 1 LLC",
      "ownership": "LLC"
    }
  ],
  "observed_at_ms": 1798441143687,
  "page": 1,
  "pages": 1,
  "showing_from": 1,
  "showing_to": 6,
  "source_url": "https://registry.faa.gov/AircraftInquiry/Search/DealerResult?Dealertxt=CIRRUS&Page=1",
  "total": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dealers[].name` | Registered legal name of the dealer entity. |
| `dealers[].certificate_number` | FAA dealer registration certificate identifier, typically beginning with a letter prefix such as 'D'. |
| `dealers[].address` | Complete physical or mailing address associated with the dealer certificate. |
| `dealers[].ownership` | Legal ownership or entity type of the dealer, such as 'LLC' or 'Corporation'. |
| `dealers[].issue_date` | Date the dealer certificate was issued, in YYYY-MM-DD format. |
| `dealers[].expiration_date` | Date the certificate expires or expired, in YYYY-MM-DD format. |
| `total` | Total number of dealer records matching the search query across all pages. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the record was retrieved. |

### Notes

- The dealer_name query matches as a prefix against uppercase registry names, and results include expired certificates alongside active ones.
- Results return up to 50 certificates per page; pass the page parameter to navigate additional records.
- To search for specific aircraft registered to or sold by these dealers, use the [faa/aircraft-search](aircraft-search.md) API.
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/dealer-search.json`](../../../catalog/models/faa/dealer-search.json) · Store page: https://www.sandbase.ai/model/faa/dealer-search
