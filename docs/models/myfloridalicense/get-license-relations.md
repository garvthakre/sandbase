# Florida DBPR licensing registry Get License Relations API: pricing, parameters and code examples

`myfloridalicense/get-license-relations` · data API · Florida DBPR licensing registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-dbpr-licensing-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=myfloridalicense%2Fget-license-relations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

With a detail_id from search_licenses, to see which business a contractor qualifies or who qualifies a business.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=myfloridalicense%2Fget-license-relations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=myfloridalicense%2Fget-license-relations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "myfloridalicense/get-license-relations", "detail_id": "E941FBE6942475F84E3177712B2CF505"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('myfloridalicense/get-license-relations', {'detail_id': 'E941FBE6942475F84E3177712B2CF505'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("myfloridalicense/get-license-relations", {
  "detail_id": "E941FBE6942475F84E3177712B2CF505"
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
	result, err := c.Run(ctx, "myfloridalicense/get-license-relations", sandbase.Params{
		"detail_id": "E941FBE6942475F84E3177712B2CF505",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/myfloridalicense/get-license-relations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `detail_id` | string | yes | The 32-hex licensee id from search_licenses, or a pasted LicenseDetail URL.  |

## Details

This API retrieves related license records for a Florida DBPR licensee, including qualifying agents, businesses qualified, and financially responsible officers. It requires a 32-character hexadecimal detail ID from license search results or detail lookups. The response provides the primary licensee header alongside a list of related entities with their relationship types and effective dates.

### Use cases

- Identify which construction businesses an individual contractor qualifies as an agent.
- Verify if a registered Florida business entity has an active qualifying agent on file.
- Audit financially responsible officers associated with a contractor license during compliance reviews.
- Map professional networks and corporate ties across Florida licensed trades.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/myfloridalicense/get-license-relations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"detail_id": "E941FBE6942475F84E3177712B2CF505"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `detail_id` | string | Yes | The 32-hex licensee id from search_licenses, or a pasted LicenseDetail URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "detail_id": "E941FBE6942475F84E3177712B2CF505",
  "internal_id": "830082",
  "licensee": {
    "expiration_date": "2028-08-31",
    "license_number": "CFC056678",
    "name": "SMITH, LAWRENCE C",
    "original_license_date": "1993-05-25",
    "primary_status": "Current",
    "rank": "Certified Plumbing Contractor",
    "secondary_status": "Active"
  },
  "observed_at_ms": 1798437880804,
  "relations": [
    {
      "effective_date": "2010-01-29",
      "expiration_date": null,
      "license_number": null,
      "rank": "Construction Business Information",
      "related_party": "AARDVARK PLUMBING INC",
      "relationship_type": "Primary Qualifying Agent for Business",
      "status": "Current"
    }
  ],
  "source_url": "https://www.myfloridalicense.com/portalsearches/VerifyLicensee/LicenseRelation",
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `internal_id` | The internal numeric identifier assigned to the licensee by the state licensing registry. |
| `licensee.license_number` | The official license registration number of the subject licensee. |
| `licensee.name` | The full legal name of the subject licensee. |
| `licensee.primary_status` | The main standing of the license, such as Current or Delinquent. |
| `licensee.rank` | The professional rank or license classification of the subject licensee. |
| `relations[].related_party` | The business or individual name of the linked entity. |
| `relations[].relationship_type` | The official role connecting the licensee and the related entity, such as Primary Qualifying Agent for Business. |
| `relations[].effective_date` | The date the relationship became active, formatted as YYYY-MM-DD, or null if unrecorded. |
| `relations[].rank` | The license type or record classification of the related party. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the data was retrieved. |

### Notes

- Retrieve the required 32-hex `detail_id` using [myfloridalicense/search-licenses](search-licenses.md), or supply a complete LicenseDetail URL.
- If a licensee has no associated relations on record, the response sets `licensee` to null and returns an empty `relations` array.
- Only the first 10 relationship rows are returned; records with additional pages on the registry cannot be paginated further.
- Data comes from Florida DBPR licensing registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/myfloridalicense/get-license-relations.json`](../../../catalog/models/myfloridalicense/get-license-relations.json) · Store page: https://www.sandbase.ai/model/myfloridalicense/get-license-relations
