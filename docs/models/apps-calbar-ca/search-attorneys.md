# State Bar of California Attorney Search Attorneys API: pricing, parameters and code examples

`apps-calbar-ca/search-attorneys` · data API · State Bar of California Attorney Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/state-bar-of-california-attorney-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-calbar-ca%2Fsearch-attorneys#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a bar_number for `get_attorney`, to verify that a named person holds a California law license, or to list certified specialists or practitioners by area, county or city.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Fsearch-attorneys#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Fsearch-attorneys#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-calbar-ca/search-attorneys", "query": "Nguyen, Tam"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-calbar-ca/search-attorneys', {'query': 'Nguyen, Tam'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-calbar-ca/search-attorneys", {
  "query": "Nguyen, Tam"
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
	result, err := c.Run(ctx, "apps-calbar-ca/search-attorneys", sandbase.Params{
		"query": "Nguyen, Tam",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-calbar-ca/search-attorneys` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Pattern: ^[0-9]{5}$.  |
| `city` | string |  | City.  |
| `query` | string |  | Quick search text: a last name, 'Last, First', 'Last First' or a bar number. Mutually exclusive with the structured filters.  |
| `state` | string |  | Two-letter US state or territory code of the address of record (see list_search_options.states). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | County code from list_search_options.counties (e.g. SD San Diego, LA Los Angeles, ZZ non-California, ** statewide). Pattern: ^[A-Za-z*]{2}$.  |
| `district` | string |  | State Bar district 1-6, or 0 for addresses outside California.  |
| `firm_name` | string |  | Firm name.  |
| `last_name` | string |  | Last name.  |
| `city_match` | string |  | City match.  |
| `first_name` | string |  | First name.  |
| `middle_name` | string |  | Middle name.  |
| `sounds_like` | boolean |  | Quick search only: match names that sound like `query`.  |
| `practice_area` | string |  | Self-reported practice area code from list_search_options.practice_areas. Returns active licensees only, in randomized order; the State Bar does not verify self-reported areas. Pattern: ^[0-9]{1,3}$.  |
| `firm_name_match` | string |  | How `firm_name` is matched; default begins_with. The site offers no sound-alike match for firms.  |
| `language_spoken` | string |  | Language code from list_search_options.languages. Pattern: ^[0-9]{1,3}$.  |
| `last_name_match` | string |  | How `last_name` is matched; default begins_with.  |
| `legal_specialty` | string |  | Certified legal specialty code from list_search_options.legal_specialties (e.g. 04 Family Law). Returns active certified specialists only, in randomized order. Pattern: ^[0-9]{1,3}$.  |
| `first_name_match` | string |  | First name match.  |
| `middle_name_match` | string |  | Middle name match.  |

## Details

This API searches the State Bar of California licensee registry and returns matching attorney profiles with their license status, bar number, and admission date. It accepts either a single `query` string for quick searches or structured filters including name fields, firm names, geographic locations, and practice codes. Results return in a single payload of up to 500 records.

### Use cases

- Find a licensee's bar number by name to pass into the detailed attorney lookup endpoint.
- Verify the current licensing status and admission date of an attorney practicing in California.
- List active certified specialists within a specific county or legal specialty code.
- Search for licensed attorneys working at a specific law firm or within a particular ZIP code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-calbar-ca/search-attorneys" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Nguyen, Tam"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City. |
| `city_match` | string | No | City match. |
| `county` | string | No | County code from list_search_options.counties (e.g. SD San Diego, LA Los Angeles, ZZ non-California, ** statewide). Pattern: ^[A-Za-z*]{2}$. |
| `district` | string | No | State Bar district 1-6, or 0 for addresses outside California. |
| `firm_name` | string | No | Firm name. |
| `firm_name_match` | string | No | How `firm_name` is matched; default begins_with. The site offers no sound-alike match for firms. |
| `first_name` | string | No | First name. |
| `first_name_match` | string | No | First name match. |
| `language_spoken` | string | No | Language code from list_search_options.languages. Pattern: ^[0-9]{1,3}$. |
| `last_name` | string | No | Last name. |
| `last_name_match` | string | No | How `last_name` is matched; default begins_with. |
| `legal_specialty` | string | No | Certified legal specialty code from list_search_options.legal_specialties (e.g. 04 Family Law). Returns active certified specialists only, in randomized order. Pattern: ^[0-9]{1,3}$. |
| `middle_name` | string | No | Middle name. |
| `middle_name_match` | string | No | Middle name match. |
| `practice_area` | string | No | Self-reported practice area code from list_search_options.practice_areas. Returns active licensees only, in randomized order; the State Bar does not verify self-reported areas. Pattern: ^[0-9]{1,3}$. |
| `query` | string | No | Quick search text: a last name, 'Last, First', 'Last First' or a bar number. Mutually exclusive with the structured filters. |
| `sounds_like` | boolean | No | Quick search only: match names that sound like `query`. |
| `state` | string | No | Two-letter US state or territory code of the address of record (see list_search_options.states). Pattern: ^[A-Za-z]{2}$. |
| `zip` | string | No | Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "mode": "quick",
  "observed_at_ms": 1798476653825,
  "randomized": false,
  "results": [
    {
      "admission_date": "December 1995",
      "bar_number": "180144",
      "city": "Irvine",
      "detail_url": "https://apps.calbar.ca.gov/attorney/Licensee/Detail/180144",
      "name": "Nguyen, Danielle Tam",
      "status": "Active"
    }
  ],
  "returned": 7,
  "source_url": "https://apps.calbar.ca.gov/attorney/LicenseeSearch/QuickSearch?FreeText=Nguyen%2C+Tam",
  "total_results": 7,
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `mode` | Search mode executed, indicating either 'quick' or advanced search. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the registry search was performed. |
| `randomized` | Boolean flag indicating whether the returned list order is randomized, which occurs for practice area and specialty searches. |
| `results[].admission_date` | The licensee's month and year of admission to the State Bar of California. |
| `results[].bar_number` | The unique California State Bar license number as a string. |
| `results[].city` | City of the attorney's official address of record. |
| `results[].name` | Full licensee name formatted as 'Last, First Middle'. |
| `results[].status` | Current license standing, such as 'Active' or 'Disbarred'. |
| `returned` | Total count of records returned in the response array. |
| `truncated` | Boolean flag indicating if the search results exceeded the registry's 500-result cap and were cut off. |

### Notes

- The `query` parameter is mutually exclusive with structured filters; passing a bare bar number directly returns a single matching licensee.
- Specialty, county, and language filter codes must be obtained from [apps-calbar-ca/list-search-options](list-search-options.md).
- Extended and accented characters are not supported; use standard ASCII equivalents (for example, search 'Nunez' instead of 'Nuñez').
- Once a bar number is retrieved, full licensee history and discipline records can be fetched using [apps-calbar-ca/get-attorney](get-attorney.md).
- Data comes from State Bar of California Attorney Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-calbar-ca/search-attorneys.json`](../../../catalog/models/apps-calbar-ca/search-attorneys.json) · Store page: https://www.sandbase.ai/model/apps-calbar-ca/search-attorneys
