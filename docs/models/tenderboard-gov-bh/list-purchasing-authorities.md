# Bahrain Tender Board List Purchasing Authorities API: pricing, parameters and code examples

`tenderboard-gov-bh/list-purchasing-authorities` · data API · Bahrain Tender Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bahrain-tender-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderboard-gov-bh%2Flist-purchasing-authorities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To get the exact 'ministry' string for search_tenders and search_opened_bids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Flist-purchasing-authorities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Flist-purchasing-authorities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderboard-gov-bh/list-purchasing-authorities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderboard-gov-bh/list-purchasing-authorities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderboard-gov-bh/list-purchasing-authorities", {});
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
	result, err := c.Run(ctx, "tenderboard-gov-bh/list-purchasing-authorities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderboard-gov-bh/list-purchasing-authorities` with the body above minus `model`.

## Details

This API returns the complete list of purchasing authorities registered with the Bahrain Tender Board, including government ministries, agencies, and state-owned enterprises. It takes no input parameters and returns all available authority names in a single response.

### Use cases

- Retrieve valid entity names to populate filter dropdowns in procurement tracking tools.
- Obtain exact authority name strings required by search endpoints like search_tenders.
- Audit the public organizations and state-owned entities that procure through the Bahrain Tender Board.
- Validate user-submitted ministry and authority names against official Tender Board records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderboard-gov-bh/list-purchasing-authorities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authorities": [
    {
      "name": "Aldana Amphitheatre B.S.C. (c)"
    }
  ],
  "count": 136,
  "observed_at_ms": 1798441874840,
  "source_url": "https://www.tenderboard.gov.bh/Templates/TenderBoardWebService.aspx/GetAllMinistries"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `authorities` | List of all registered purchasing entities, ministries, and companies. |
| `authorities[].name` | Official name of the purchasing authority as recognized by the Bahrain Tender Board. |
| `count` | Total number of purchasing authorities returned in the response. |
| `observed_at_ms` | Timestamp indicating when the data was retrieved, represented in Unix milliseconds. |
| `source_url` | Source endpoint URL on the Bahrain Tender Board portal from which the list was gathered. |

### Notes

- This endpoint requires an empty JSON object `{}` as the request body.
- No pagination is applied; all entities are returned in the single `authorities` array.
- The exact string values from `authorities[].name` should be used as the ministry filter when querying [tenderboard-gov-bh/search-tenders](search-tenders.md) and [tenderboard-gov-bh/search-opened-bids](search-opened-bids.md).
- Data comes from Bahrain Tender Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderboard-gov-bh/list-purchasing-authorities.json`](../../../catalog/models/tenderboard-gov-bh/list-purchasing-authorities.json) · Store page: https://www.sandbase.ai/model/tenderboard-gov-bh/list-purchasing-authorities
