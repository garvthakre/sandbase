# Texas Comptroller Search Franchise Entities API: pricing, parameters and code examples

`comptroller-texas/search-franchise-entities` · data API · Texas Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comptroller-texas%2Fsearch-franchise-entities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find the 11-digit taxpayer_id of a Texas LLC, corporation or partnership; pass it to get_franchise_account for status, registered agent and officers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fsearch-franchise-entities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fsearch-franchise-entities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comptroller-texas/search-franchise-entities", "name": "Tesla Motors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comptroller-texas/search-franchise-entities', {'name': 'Tesla Motors'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comptroller-texas/search-franchise-entities", {
  "name": "Tesla Motors"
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
	result, err := c.Run(ctx, "comptroller-texas/search-franchise-entities", sandbase.Params{
		"name": "Tesla Motors",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comptroller-texas/search-franchise-entities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ein` | string |  | 9-digit federal employer identification number (FEIN), with or without the dash. Pattern: ^[0-9]{9}$\|^[0-9]{2}-[0-9]{7}$.  |
| `name` | string |  | Entity name fragment, 2 to 50 characters (the site refuses `<` and `>`). Matches names that start with or contain the text; a very common word (e.g. `Texas`) is refused by the site as too broad and this function…  |
| `taxpayer_id` | string |  | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes (e.g. `32090340699` or `3-20903406-99`). Pattern: ^[0-9]{11}$\|^[0-9]-[0-9]{8}-[0-9]{2}$.  |
| `sos_file_number` | string |  | Texas Secretary of State file number, 6 to 10 digits (the site left-pads to 10). Pattern: ^[0-9]{6,10}$.  |

## Details

This API searches the Texas franchise tax account status register and returns matching taxable entities, including their legal names, 11-digit Texas taxpayer IDs, and mailing ZIP codes. Queries accept an entity name, 11-digit Texas taxpayer ID, 9-digit federal EIN, or Texas Secretary of State (SOS) file number. Results are returned in a single unpaginated list.

### Use cases

- Look up the 11-digit Texas taxpayer ID of an entity by legal name before fetching detailed franchise tax status.
- Identify Texas franchise tax registrations associated with a known federal Employer Identification Number (FEIN).
- Match a Texas Secretary of State (SOS) filing number to its corresponding state tax entity record.
- Verify registered Texas corporate entities and their primary mailing ZIP codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comptroller-texas/search-franchise-entities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Tesla Motors"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ein` | string | No | 9-digit federal employer identification number (FEIN), with or without the dash. Pattern: ^[0-9]{9}$/^[0-9]{2}-[0-9]{7}$. |
| `name` | string | No | Entity name fragment, 2 to 50 characters (the site refuses `<` and `>`). Matches names that start with or contain the text; a very common word (e.g. `Texas`) is refused by the site as too broad and this function returns invalid_input with the site's match count. Pattern: ^[^<>]{2,50}$. |
| `sos_file_number` | string | No | Texas Secretary of State file number, 6 to 10 digits (the site left-pads to 10). Pattern: ^[0-9]{6,10}$. |
| `taxpayer_id` | string | No | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes (e.g. `32090340699` or `3-20903406-99`). Pattern: ^[0-9]{11}$/^[0-9]-[0-9]{8}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 9,
  "entities": [
    {
      "detail_url": "https://comptroller.texas.gov/taxes/franchise/account-status/search/32042029937",
      "mailing_zip": "94538",
      "name": "TESLA MOTORS LEASING, INC.",
      "taxpayer_id": "32042029937"
    }
  ],
  "observed_at_ms": 1798442613768,
  "query": {
    "field": "name",
    "value": "Tesla Motors"
  },
  "source_url": "https://comptroller.texas.gov/taxes/franchise/account-status/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matching entities returned in the response. |
| `entities[]` | List of taxable entity records matching the search criteria. |
| `entities[].detail_url` | Direct URL to the Texas Comptroller franchise tax account status page for the entity. |
| `entities[].mailing_zip` | Five-digit mailing ZIP code on file for the taxable entity. |
| `entities[].name` | Legal registered name of the taxable entity. |
| `entities[].taxpayer_id` | The 11-digit Texas Comptroller taxpayer identification number. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the query was executed. |
| `query.field` | The field name used for the search, such as name, taxpayer_id, ein, or sos_file_number. |
| `query.value` | The search term supplied in the request. |
| `source_url` | The Texas Comptroller franchise tax account search page URL. |

### Notes

- The register does not support pagination; search terms that return too many results are rejected as invalid input with the site's total match count.
- Entity names must be between 2 and 50 characters and cannot contain '<' or '>' characters.
- Federal EINs can be provided with or without dashes, and SOS file numbers can range from 6 to 10 digits.
- Pass the returned `taxpayer_id` to [comptroller-texas/get-franchise-account](get-franchise-account.md) to view franchise tax standing, registered agent, and officer information.
- Data comes from Texas Comptroller and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comptroller-texas/search-franchise-entities.json`](../../../catalog/models/comptroller-texas/search-franchise-entities.json) · Store page: https://www.sandbase.ai/model/comptroller-texas/search-franchise-entities
