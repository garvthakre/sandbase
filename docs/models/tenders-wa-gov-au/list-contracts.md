# Tenders WA (tenders.wa.gov.au) List Contracts API: pricing, parameters and code examples

`tenders-wa-gov-au/list-contracts` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Flist-contracts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see recently awarded WA government contracts without a keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Flist-contracts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Flist-contracts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/list-contracts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/list-contracts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/list-contracts", {});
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/list-contracts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/list-contracts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Keep only the first N rows of the page as the site orders them; omit for the whole list. count is the rows returned, total the rows on the page.  |

## Details

Returns the complete table of recently awarded Western Australian government contracts published on Tenders WA. It requires no mandatory parameters and accepts an optional limit to restrict the number of returned records.

### Use cases

- Monitoring recent government contract awards across Western Australia without applying keyword filters.
- Collecting contract identifiers to retrieve detailed contract records and amendment histories.
- Tracking procurement activity and spending totals across state agencies.
- Identifying upcoming contract expiry dates to anticipate future tender renewals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/list-contracts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Keep only the first N rows of the page as the site orders them; omit for the whole list. count is the rows returned, total the rows on the page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contracts": [
    {
      "agency": "Central Regional TAFE",
      "award_date": "2026-12-10",
      "contract_id": "143892",
      "final_expiry_date": "2027-06-30",
      "internal_agency": "Central Regional TAFE",
      "reference": "CRTF260000810",
      "title": "Supply &amp; Delivery of Working at Heights Machinery",
      "url": "https://www.tenders.wa.gov.au/watenders/contract/view.action?id=143892",
      "value_aud": 98885,
      "value_text": "$98,885"
    }
  ],
  "count": 240,
  "observed_at_ms": 1798441915862,
  "total": 240,
  "url": "https://www.tenders.wa.gov.au/watenders/contract/list.action?action=contract-view"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contracts[].contract_id` | Unique numeric identifier for the contract as a string. |
| `contracts[].reference` | Official agency reference code assigned to the contract or tender. |
| `contracts[].title` | Title or short description of the goods or services contracted. |
| `contracts[].agency` | Name of the government department or authority awarding the contract. |
| `contracts[].award_date` | Date the contract was awarded, in YYYY-MM-DD format. |
| `contracts[].final_expiry_date` | Contract completion or expiry date, in YYYY-MM-DD format. |
| `contracts[].value_aud` | Total contract value parsed as an integer in Australian Dollars. |
| `count` | Number of contract items returned in the response. |
| `total` | Total number of recently awarded contract rows available on the source page. |

### Notes

- The source page does not support server-side pagination; all currently posted awards (typically around 250 rows) are fetched in a single request.
- Pass the limit parameter to truncate the results array to the first N contracts as ordered by the source site.
- Use [tenders-wa-gov-au/get-contract](get-contract.md) with a contract_id to fetch full supplier and tender details, or [tenders-wa-gov-au/search-contracts](search-contracts.md) to filter contracts by keywords or dates.
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/list-contracts.json`](../../../catalog/models/tenders-wa-gov-au/list-contracts.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/list-contracts
