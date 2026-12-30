# Charity Commission for England and Wales Search Charities API: pricing, parameters and code examples

`charitycommission-gov-uk/search-charities` · data API · Charity Commission for England and Wales · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/charity-commission-for-england-and-wales.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=charitycommission-gov-uk%2Fsearch-charities#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching UK registered charities in England and Wales by name or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=charitycommission-gov-uk%2Fsearch-charities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=charitycommission-gov-uk%2Fsearch-charities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "charitycommission-gov-uk/search-charities", "query": "red cross"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('charitycommission-gov-uk/search-charities', {'query': 'red cross'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("charitycommission-gov-uk/search-charities", {
  "query": "red cross"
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
	result, err := c.Run(ctx, "charitycommission-gov-uk/search-charities", sandbase.Params{
		"query": "red cross",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/charitycommission-gov-uk/search-charities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum number of results to return (default 10).  |
| `query` | string | yes | Charity name or keyword to search (e.g. 'red cross', 'oxfam').  |

## Details

This API searches the official Register of Charities for England and Wales by keyword or organization name. It returns matching charities along with their registered charity number, official name, registration status, reported income, and reporting status. Requests require a search keyword or phrase in the query parameter, with optional pagination controls.

### Use cases

- Verifying the official registration status of non-profit organizations in England and Wales.
- Looking up a charity's official registration number using its common or trading name.
- Reviewing the latest reported annual income and filing timeliness for donor due diligence.
- Obtaining direct links to official Charity Commission profile pages for deeper review.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/charitycommission-gov-uk/search-charities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "red cross"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of results to return (default 10). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Charity name or keyword to search (e.g. 'red cross', 'oxfam'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "charity_number": "220949",
      "income": "£293,500,000",
      "name": "THE BRITISH RED CROSS SOCIETY",
      "reporting": "Received: On time",
      "status": "Registered",
      "url": "https://register-of-charities.charitycommission.gov.uk/en/charity-search/-/charity-details/220949"
    }
  ],
  "page": 1,
  "query": "red cross",
  "search_url": "https://register-of-charities.charitycommission.gov.uk/en/charity-search/-/results/page/1/delta/10/keywords/red+cross"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of charity records matching the search query. |
| `items[].charity_number` | Official registration number assigned to the charity by the Charity Commission. |
| `items[].name` | Official registered name of the charity. |
| `items[].status` | Current registration status with the commission, such as 'Registered'. |
| `items[].income` | Most recently reported annual income as a currency string formatted in GBP (for example, '£293,500,000'), or null if not yet reported. |
| `items[].reporting` | Status of the charity's required annual returns and accounts filing, such as 'Received: On time' or 'Recently registered'. |
| `items[].url` | Direct URL to the charity's official profile page on the Register of Charities website. |
| `page` | The 1-based page number of the returned results. |
| `query` | The search keyword string used to generate the results. |
| `search_url` | Web URL corresponding to the search results page on the official Register of Charities. |

### Notes

- Results are paginated using the 1-based 'page' parameter (default 1) and 'limit' parameter (default 10).
- The 'income' field is returned as a formatted string with currency symbols and commas rather than a numeric float, and evaluates to null when no financial statements have been filed.
- To retrieve comprehensive details including trustees, contact information, and filing histories for a found record, use [charitycommission-gov-uk/get-charity](get-charity.md) with the 'charity_number'.
- Data comes from Charity Commission for England and Wales and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/charitycommission-gov-uk/search-charities.json`](../../../catalog/models/charitycommission-gov-uk/search-charities.json) · Store page: https://www.sandbase.ai/model/charitycommission-gov-uk/search-charities
