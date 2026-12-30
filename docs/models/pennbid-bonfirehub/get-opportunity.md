# PennBid public procurement portal Get Opportunity API: pricing, parameters and code examples

`pennbid-bonfirehub/get-opportunity` · data API · PennBid public procurement portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennbid-public-procurement-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pennbid-bonfirehub%2Fget-opportunity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a PennBid ProjectID or a pasted https://pennbid.bonfirehub.com/opportunities/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pennbid-bonfirehub%2Fget-opportunity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pennbid-bonfirehub%2Fget-opportunity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pennbid-bonfirehub/get-opportunity", "project_id": "264333"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pennbid-bonfirehub/get-opportunity', {'project_id': '264333'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pennbid-bonfirehub/get-opportunity", {
  "project_id": "264333"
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
	result, err := c.Run(ctx, "pennbid-bonfirehub/get-opportunity", sandbase.Params{
		"project_id": "264333",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pennbid-bonfirehub/get-opportunity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Detail URL: https://pennbid.bonfirehub.com/opportunities/{ProjectID} or https://pennbid.bonfirehub.com/opportunities/private/{PrivateProjectID}.  |
| `project_id` | string |  | Bonfire ProjectID, as in the listings. Exactly one of `project_id` and `url`. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves a public procurement listing record from the PennBid portal using either a Bonfire project ID or an opportunity detail URL. It returns metadata such as project title, issuing agency reference, closing date, status codes, and whether the record sits in the open or past listings catalog.

### Use cases

- Determine whether a specific PennBid procurement project is currently open or archived as past.
- Resolve a shared PennBid opportunity URL into structured metadata and identifying IDs.
- Verify the official closing date and public award status for a known solicitation.
- Track status changes for an ongoing tender by polling its project ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pennbid-bonfirehub/get-opportunity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"project_id": "264333"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | No | Bonfire ProjectID, as in the listings. Exactly one of `project_id` and `url`. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | Detail URL: https://pennbid.bonfirehub.com/opportunities/{ProjectID} or https://pennbid.bonfirehub.com/opportunities/private/{PrivateProjectID}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_close": "2026-12-28T16:00:00Z",
  "department_id": "15449",
  "is_public_award": false,
  "listing": "past",
  "name": "Coleman Court Roof Replacement Project",
  "observed_at_ms": 1798476777868,
  "private_project_id": "625c2fa9826000ba4268f7b803b3284a",
  "project_id": "264333",
  "reference": "Better Homes Inc. of Bucks County, PA",
  "status_id": 3,
  "sub_status_id": 1,
  "url": "https://pennbid.bonfirehub.com/opportunities/264333",
  "visibility_id": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date_close` | Closing date and time for the procurement in ISO 8601 format (UTC). |
| `department_id` | Identifier for the issuing department or entity. |
| `is_public_award` | Boolean flag indicating whether award information is publicly visible. |
| `listing` | Catalog category where the record was found, either 'open' or 'past'. |
| `name` | Official title of the procurement project. |
| `observed_at_ms` | Timestamp when the record was retrieved, expressed in Unix milliseconds. |
| `project_id` | Unique numeric identifier for the Bonfire project. |
| `reference` | Agency reference string or organization name associated with the solicitation. |
| `status_id` | Numeric code indicating the primary status of the solicitation. |
| `url` | Direct URL to the opportunity page on the PennBid Bonfire hub. |

### Notes

- Requests require exactly one input: either `project_id` (a numeric string of 1 to 12 digits) or `url`.
- The search evaluates active opportunities first and falls back to past opportunities; if neither matches, the record is not found.
- This endpoint returns high-level listing metadata only and does not parse files, statements of work, or bid result documents.
- To retrieve multiple records at once, query [pennbid-bonfirehub/list-open-opportunities](list-open-opportunities.md) or [pennbid-bonfirehub/list-past-opportunities](list-past-opportunities.md).
- Data comes from PennBid public procurement portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pennbid-bonfirehub/get-opportunity.json`](../../../catalog/models/pennbid-bonfirehub/get-opportunity.json) · Store page: https://www.sandbase.ai/model/pennbid-bonfirehub/get-opportunity
