# City of Edmonton Open Data Business Licences API: pricing, parameters and code examples

`data-edmonton-ca/business-licences` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Fbusiness-licences#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Is a business licensed in Edmonton, where, since when and until when; new licences in a category or neighbourhood.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fbusiness-licences#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fbusiness-licences#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/business-licences"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/business-licences', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/business-licences", {});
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
	result, err := c.Run(ctx, "data-edmonton-ca/business-licences", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-edmonton-ca/business-licences` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Case-insensitive substring of the business name, for example TIM HORTONS.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | Record offset to start from: the next_cursor of the previous page. Pattern: ^[0-9]{1,12}$.  |
| `category` | string |  | Case-insensitive substring of the licence category, for example Restaurant.  |
| `issued_since` | string |  | Only licences most recently issued on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `licence_type` | string |  | Licence type, case-insensitive exact match: Commercial, Home Based, Non-Resident, Adult Services or Massage Practitioner.  |
| `address_param` | string |  | Case-insensitive substring of the business address.  |
| `neighbourhood` | string |  | Neighbourhood name, case-insensitive exact match.  |
| `licence_number` | string |  | Licence identifier, for example 159773667-001.  |

## Details

This API returns active City of Edmonton business licences ordered by the most recent issue date. You can look up a specific licence by its identifier or search across licences using business names, address substrings, categories, licence types, neighbourhoods, and minimum issue dates. All search and filter parameters are optional.

### Use cases

- Verify if a specific business has an active municipal licence, its location, and its expiry date.
- Monitor newly issued licences within a specific industry category such as restaurants or retail.
- Identify active commercial or home-based businesses operating in a given Edmonton neighbourhood.
- Cross-reference licensed business addresses against construction activity using municipal records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/business-licences" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Case-insensitive substring of the business address. |
| `category` | string | No | Case-insensitive substring of the licence category, for example Restaurant. |
| `cursor` | string | No | Record offset to start from: the next_cursor of the previous page. Pattern: ^[0-9]{1,12}$. |
| `issued_since` | string | No | Only licences most recently issued on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `licence_number` | string | No | Licence identifier, for example 159773667-001. |
| `licence_type` | string | No | Licence type, case-insensitive exact match: Commercial, Home Based, Non-Resident, Adult Services or Massage Practitioner. |
| `limit` | number | No | Records per page. |
| `name` | string | No | Case-insensitive substring of the business name, for example TIM HORTONS. |
| `neighbourhood` | string | No | Neighbourhood name, case-insensitive exact match. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "data_last_modified": "Mon, 28 Dec 2026 10:06:27 GMT",
  "dataset_id": "qhi4-bdpu",
  "dataset_url": "https://data.edmonton.ca/d/qhi4-bdpu",
  "licences": [
    {
      "address": "<REDACTED FOR PRIVACY>",
      "business_improvement_area": null,
      "business_name": "<REDACTED FOR PRIVACY>",
      "category": "Erotic Entertainer",
      "expiry_date": "2028-07-21",
      "latitude": null,
      "licence_duration": "2 Year",
      "licence_number": "<REDACTED FOR PRIVACY>",
      "licence_type": "Adult Services",
      "longitude": null,
      "most_recent_issue_date": null,
      "neighbourhood": null,
      "neighbourhood_id": null,
      "original_issue_date": "2026-07-22",
      "ward": null
    }
  ],
  "limit": 25,
  "next_cursor": "25",
  "observed_at_ms": 1798473804709,
  "offset": 0,
  "source_url": "https://data.edmonton.ca/resource/qhi4-bdpu.json?%24order=most_recent_issue_date+DESC%2C+%3Aid&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `licences[].licence_number` | Unique municipal identifier for the business licence. |
| `licences[].business_name` | Operating name of the licensed business entity. |
| `licences[].category` | Specific trade or operational category for the licence, such as Restaurant or Food Service. |
| `licences[].licence_type` | Broad classification of the licence, such as Commercial, Home Based, Non-Resident, or Adult Services. |
| `licences[].address` | Street address where the business is physically located. |
| `licences[].original_issue_date` | The date the licence was initially granted, in YYYY-MM-DD format. |
| `licences[].most_recent_issue_date` | Date the licence was most recently issued or renewed, in YYYY-MM-DD format, or null if not recorded. |
| `licences[].expiry_date` | Date when the current licence term ends, in YYYY-MM-DD format. |
| `licences[].neighbourhood` | Name of the Edmonton neighbourhood where the business is situated. |
| `next_cursor` | Numeric offset string to pass into the cursor parameter to retrieve the next page of results. |

### Notes

- Paginate through results by passing the value of `next_cursor` into the `cursor` query parameter on subsequent calls.
- The `issued_since` parameter requires dates in strict `YYYY-MM-DD` format.
- Looking up a non-existent `licence_number` returns a not_found error, while search filters yielding no matches return an empty `licences` array.
- To review physical development and renovation activity associated with local business addresses, refer to [data-edmonton-ca/building-permits](building-permits.md).
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/business-licences.json`](../../../catalog/models/data-edmonton-ca/business-licences.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/business-licences
