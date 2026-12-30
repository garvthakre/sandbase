# Regulations.gov Agencies API: pricing, parameters and code examples

`regulations/agencies` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fagencies#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Turn an agency name into the `agency_id` filter value, or check whether an agency posts to regulations.gov at all.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fagencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fagencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/agencies", {});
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
	result, err := c.Run(ctx, "regulations/agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `agency_id` | string |  | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `name_contains` | string |  | Case-insensitive substring of the agency name.  |
| `participating_only` | boolean |  | Only agencies with `participate: true`.  |

## Details

This API returns a list of government agencies tracked by Regulations.gov along with their identifiers, organizational hierarchy, and participation status. It accepts optional filters for exact agency acronym, case-insensitive name fragments, or active participation flags. Calling the endpoint with an empty request returns all known agencies.

### Use cases

- Look up the official agency_id acronym needed to filter document and docket searches.
- Verify whether a specific federal agency actively publishes dockets on Regulations.gov.
- Map parent-child reporting hierarchies between federal departments and their sub-agencies.
- Build a localized dropdown or lookup index of all federal agencies involved in public rulemaking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_id` | string | No | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `name_contains` | string | No | Case-insensitive substring of the agency name. |
| `participating_only` | boolean | No | Only agencies with `participate: true`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "agency_id": "ABMC",
      "agency_type": "Federal",
      "name": "American Battle Monuments Commission",
      "parent": null,
      "participate": false,
      "partner": false
    }
  ],
  "count": 332,
  "observed_at_ms": 1798473441566,
  "total_count": 332
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[]` | List of agency records matching the query filters. |
| `agencies[].agency_id` | Unique acronym identifier for the agency, used as a filter in other endpoints. |
| `agencies[].agency_type` | Classification category of the agency, such as Federal. |
| `agencies[].name` | Full official name of the agency. |
| `agencies[].parent` | Agency acronym of the parent organization, or null if top-level. |
| `agencies[].participate` | Boolean indicating whether the agency actively posts records on Regulations.gov. |
| `agencies[].partner` | Boolean flag indicating whether the agency is designated as a partner. |
| `count` | Number of agency objects returned in the current response. |
| `total_count` | Total count of agency records matching the search criteria. |
| `observed_at_ms` | Unix timestamp in milliseconds at which the dataset was recorded. |

### Notes

- The agency_id filter accepts alphanumeric strings and hyphens between 1 and 20 characters.
- Set participating_only to true to exclude inactive or non-participating agencies from the results.
- Use the agency_id values returned here to narrow results in [regulations/dockets](dockets.md) and [regulations/documents](documents.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/agencies.json`](../../../catalog/models/regulations/agencies.json) · Store page: https://www.sandbase.ai/model/regulations/agencies
