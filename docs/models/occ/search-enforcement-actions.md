# Office of the Comptroller Search Enforcement Actions API: pricing, parameters and code examples

`occ/search-enforcement-actions` · data API · Office of the Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/office-of-the-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=occ%2Fsearch-enforcement-actions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up OCC banking enforcement actions, civil money penalties, cease and desist orders, or prohibition orders.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=occ%2Fsearch-enforcement-actions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=occ%2Fsearch-enforcement-actions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "occ/search-enforcement-actions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('occ/search-enforcement-actions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("occ/search-enforcement-actions", {});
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
	result, err := c.Run(ctx, "occ/search-enforcement-actions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/occ/search-enforcement-actions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return from the page (default 25).  |
| `query` | string |  | Keyword, institution name, individual name, charter number, or docket number (e.g. Wells Fargo, JPMorgan).  |
| `active_only` | boolean |  | Restrict results to active enforcement actions only.  |
| `start_date_max` | string |  | Maximum start date in MM/DD/YYYY format. Pattern: ^\d{2}/\d{2}/\d{4}$.  |
| `start_date_min` | string |  | Minimum start date in MM/DD/YYYY format. Pattern: ^\d{2}/\d{2}/\d{4}$.  |
| `individual_only` | boolean |  | Restrict results to individual actions only.  |
| `terminated_only` | boolean |  | Restrict results to terminated enforcement actions only.  |
| `institution_only` | boolean |  | Restrict results to institution actions only.  |

## Details

This API searches the Office of the Comptroller of the Currency (OCC) Enforcement Actions database and returns matching enforcement records, civil money penalties, and orders. Users can query by keyword, institution name, individual name, charter number, or docket number, with optional date range, party type, and status filters. Results provide matching enforcement action entries alongside the generated source query URL.

### Use cases

- Verify whether a banking institution or individual is subject to an active OCC cease and desist order.
- Perform regulatory due diligence by screening charter numbers for historical civil money penalties.
- Audit compliance records by filtering for terminated enforcement agreements within a specific date range.
- Retrieve formal OCC prohibition orders linked to specific individuals or docket numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/occ/search-enforcement-actions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | Restrict results to active enforcement actions only. |
| `individual_only` | boolean | No | Restrict results to individual actions only. |
| `institution_only` | boolean | No | Restrict results to institution actions only. |
| `limit` | number | No | Maximum rows to return from the page (default 25). |
| `query` | string | No | Keyword, institution name, individual name, charter number, or docket number (e.g. Wells Fargo, JPMorgan). |
| `start_date_max` | string | No | Maximum start date in MM/DD/YYYY format. Pattern: ^\d{2}/\d{2}/\d{4}$. |
| `start_date_min` | string | No | Minimum start date in MM/DD/YYYY format. Pattern: ^\d{2}/\d{2}/\d{4}$. |
| `terminated_only` | boolean | No | Restrict results to terminated enforcement actions only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [],
  "query": null,
  "source_url": "https://apps.occ.gov/EASearch/?"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of enforcement action records matching the submitted query and filter parameters. |
| `query` | The search term, docket number, or institution name passed in the request, or null if none was provided. |
| `source_url` | The direct OCC EASearch URL corresponding to the applied search filters and query parameters. |

### Notes

- Date parameters start_date_min and start_date_max must follow the MM/DD/YYYY format.
- Results default to a maximum of 25 records per request unless overridden by the limit parameter.
- Unmatched searches return an empty array in items and null for query.
- For regulatory guidance and agency announcements, refer to [occ/list-bulletins](list-bulletins.md) and [occ/list-news](list-news.md).
- Data comes from Office of the Comptroller and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/occ/search-enforcement-actions.json`](../../../catalog/models/occ/search-enforcement-actions.json) · Store page: https://www.sandbase.ai/model/occ/search-enforcement-actions
