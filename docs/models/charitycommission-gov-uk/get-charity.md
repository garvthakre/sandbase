# Charity Commission for England and Wales Get Charity API: pricing, parameters and code examples

`charitycommission-gov-uk/get-charity` · data API · Charity Commission for England and Wales · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/charity-commission-for-england-and-wales.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=charitycommission-gov-uk%2Fget-charity#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving a UK charity's legal name, activities summary, financial year ending, total income, total expenditure, and reporting status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=charitycommission-gov-uk%2Fget-charity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=charitycommission-gov-uk%2Fget-charity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "charitycommission-gov-uk/get-charity", "charity_number": "220949"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('charitycommission-gov-uk/get-charity', {'charity_number': '220949'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("charitycommission-gov-uk/get-charity", {
  "charity_number": "220949"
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
	result, err := c.Run(ctx, "charitycommission-gov-uk/get-charity", sandbase.Params{
		"charity_number": "220949",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/charitycommission-gov-uk/get-charity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `charity_number` | string | yes | Charity Commission number (e.g. '220949') or full charity-details URL.  |

## Details

This API retrieves registered charity overview details directly from the Charity Commission for England and Wales. It accepts a standard charity registration number or a full charity details profile URL and returns legal identification, financial figures, and compliance status.

### Use cases

- Verify the official legal name and current registration status of a UK non-profit organization.
- Extract recent annual income and expenditure figures for donor due diligence.
- Check whether an organization's statutory reporting is up to date before issuing grants.
- Populate profile summaries and stated activities for directory or compliance listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/charitycommission-gov-uk/get-charity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"charity_number": "220949"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `charity_number` | string | Yes | Charity Commission number (e.g. '220949') or full charity-details URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activities": "The British Red Cross helps people in crisis, whoever and wherever they are. We are part of a global network of volunteers, responding to natural disasters, ...",
  "charity_number": "220949",
  "financial_year_ending": "31 December 2025",
  "name": "THE BRITISH RED CROSS SOCIETY",
  "reporting_status": "Charity reporting is up to date (on time)",
  "total_expenditure": "£304,700,000",
  "total_income": "£293,500,000",
  "url": "https://register-of-charities.charitycommission.gov.uk/en/charity-search/-/charity-details/220949"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `charity_number` | The official registration number assigned to the charity by the Charity Commission. |
| `name` | The legal registered name of the charity. |
| `activities` | A summary description of the charity's mission, work, and operational scope. |
| `financial_year_ending` | The closing date of the most recently filed financial period, formatted as day, month, and year. |
| `total_income` | The charity's total reported revenue for the specified financial year, formatted as a string with a British pound symbol (£) and comma separators. |
| `total_expenditure` | The charity's total reported spending for the specified financial year, formatted as a string with a British pound symbol (£) and comma separators. |
| `reporting_status` | The compliance status indicating whether annual returns and accounts were submitted on time. |
| `url` | The direct web link to the charity's public entry on the official Register of Charities. |

### Notes

- The `charity_number` parameter accepts either a standard numerical identifier (such as `220949`) or a complete Charity Commission detail page URL.
- Monetary fields (`total_income` and `total_expenditure`) are returned as pre-formatted text strings containing currency symbols rather than raw numeric values.
- If you need to discover a charity's registration number from a keyword or name before calling this endpoint, use [charitycommission-gov-uk/search-charities](search-charities.md).
- Data comes from Charity Commission for England and Wales and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/charitycommission-gov-uk/get-charity.json`](../../../catalog/models/charitycommission-gov-uk/get-charity.json) · Store page: https://www.sandbase.ai/model/charitycommission-gov-uk/get-charity
