# Utah Business Registration Check Name Availability API: pricing, parameters and code examples

`businessregistration-utah/check-name-availability` · data API · Utah Business Registration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/utah-business-registration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=businessregistration-utah%2Fcheck-name-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check whether a proposed Utah business name is already taken or close to an existing registration.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fcheck-name-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fcheck-name-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "businessregistration-utah/check-name-availability", "name": "Adobe"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('businessregistration-utah/check-name-availability', {'name': 'Adobe'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("businessregistration-utah/check-name-availability", {
  "name": "Adobe"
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
	result, err := c.Run(ctx, "businessregistration-utah/check-name-availability", sandbase.Params{
		"name": "Adobe",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/businessregistration-utah/check-name-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Proposed name (3 characters or more).  |

## Details

This API evaluates a proposed Utah business name against existing state registrations to check its availability. It accepts a search query string of at least three characters and returns state validation flags along with any identical or conflicting entity records. When no similar or conflicting names are found, the returned record list is empty.

### Use cases

- Pre-screen proposed entity names before submitting corporate formation filings in Utah.
- Detect whether a target business name contains legally prohibited or restricted words.
- Surface active corporate names in Utah that could cause trademark or trademark-like confusion.
- Automate name availability validation within legal tech and company registration platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/businessregistration-utah/check-name-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Adobe"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Proposed name (3 characters or more). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "has_prohibited_words": false,
  "name": "Adobe",
  "no_exact_match": false,
  "observed_at_ms": 1798473434623,
  "records": [
    {
      "business_id": "6296390",
      "date_name_registered": "8/11/2006 12:00:00 AM",
      "date_name_registered_iso": "2006-08-11",
      "name": "ADOBE INC.",
      "record_number": "6296390-0143",
      "record_type": "Foreign Business Corporation",
      "status": "Active",
      "status_detail": "Current"
    }
  ],
  "source_url": "https://businessregistration.utah.gov/NameAvailabilitySearch"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_prohibited_words` | Boolean flag indicating whether the proposed name contains terms restricted or banned by the state registry. |
| `no_exact_match` | Boolean flag indicating whether the registry found no identical existing name, where false denotes an exact match was found. |
| `count` | Total number of conflicting or similar records returned by the search. |
| `records[].business_id` | Unique numeric identifier assigned to the conflicting entity in the Utah registry. |
| `records[].name` | Full registered legal name of the conflicting business entity. |
| `records[].record_number` | Utah filing or record number assigned to the entity, including its sequence suffix. |
| `records[].record_type` | Entity structure classification, such as Foreign Business Corporation or Domestic LLC. |
| `records[].status` | Current registration standing of the conflicting entity, such as Active or Expired. |
| `records[].date_name_registered_iso` | Date the conflicting name was registered, formatted as YYYY-MM-DD. |

### Notes

- The input name parameter must be a string containing at least 3 characters.
- An empty records array and a count of 0 indicate that the registry found no matching or conflicting names.
- You can retrieve detailed corporate data for any conflicting entity by querying [businessregistration-utah/get-entity](get-entity.md) with the returned business_id.
- Data comes from Utah business registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/businessregistration-utah/check-name-availability.json`](../../../catalog/models/businessregistration-utah/check-name-availability.json) · Store page: https://www.sandbase.ai/model/businessregistration-utah/check-name-availability
