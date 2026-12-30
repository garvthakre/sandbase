# Alberta Purchasing Connection List Organizations API: pricing, parameters and code examples

`purchasing-alberta-ca/list-organizations` · data API · Alberta Purchasing Connection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-purchasing-connection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=purchasing-alberta-ca%2Flist-organizations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the exact organization name or id to filter search_postings, or to resolve a posting's contracting_organization_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Flist-organizations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Flist-organizations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "purchasing-alberta-ca/list-organizations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('purchasing-alberta-ca/list-organizations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("purchasing-alberta-ca/list-organizations", {});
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
	result, err := c.Run(ctx, "purchasing-alberta-ca/list-organizations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/purchasing-alberta-ca/list-organizations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type_code` | string |  | MINISTRY (Government of Alberta departments), ABC (agencies, boards, commissions), CROWN (Crown corporations), INDIG (Indigenous organizations), MASH (municipalities, academic institutions, school boards, health).  |
| `name_contains` | string |  | Case-insensitive substring of the organization name, e.g. 'calgary'.  |
| `include_inactive` | boolean |  | Also return organizations the site flags inactive.  |

## Details

This API returns the complete directory of public contracting entities registered on the Alberta Purchasing Connection (APC), including government ministries, Crown corporations, Indigenous organizations, and MASH-sector bodies. It accepts optional filters for organization name substrings, organization type codes, and whether to include inactive entities. Sending an empty request returns all active organizations.

### Use cases

- Look up exact organization names to pass into the organization filter of the search postings API.
- Resolve a contracting_organization_id from a procurement notice to find the organization's full name and classification.
- Filter public sector buyers by organizational category such as MASH or Indigenous entities.
- Audit active and inactive government buying entities operating in Alberta.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/purchasing-alberta-ca/list-organizations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_inactive` | boolean | No | Also return organizations the site flags inactive. |
| `name_contains` | string | No | Case-insensitive substring of the organization name, e.g. 'calgary'. |
| `type_code` | string | No | MINISTRY (Government of Alberta departments), ABC (agencies, boards, commissions), CROWN (Crown corporations), INDIG (Indigenous organizations), MASH (municipalities, academic institutions, school boards, health). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 535,
  "include_inactive": false,
  "name_contains": null,
  "observed_at_ms": 1798441848351,
  "organizations": [
    {
      "description": null,
      "id": "16482144-f940-498d-89ba-7452d2fd4fc6",
      "is_active": true,
      "name": "Association of Professional Engineers and Geoscientists of Alberta",
      "parent_id": null,
      "type_code": "ABC"
    }
  ],
  "source_url": "https://purchasing.alberta.ca/api/organizational-unit",
  "total_count": 536,
  "type_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of organization records returned in the current response after applying filters. |
| `total_count` | The total number of organizations available in the directory before filtering. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the directory data was retrieved. |
| `organizations[].id` | The unique UUID identifier for the organization. |
| `organizations[].name` | The full legal or public name of the contracting organization. |
| `organizations[].type_code` | The category code of the entity, such as MINISTRY, ABC, CROWN, INDIG, or MASH. |
| `organizations[].is_active` | Boolean flag indicating whether the organization is currently active on the purchasing portal. |
| `organizations[].description` | An optional text description or alternate label for the organization, or null if unset. |
| `organizations[].parent_id` | The UUID of the parent organization if part of a hierarchy, or null if it has no parent. |

### Notes

- Organization names retrieved from `organizations[].name` can be used directly in the `organizations` parameter of [purchasing-alberta-ca/search-postings](search-postings.md).
- Valid values for `type_code` are 'MINISTRY', 'ABC' (agencies, boards, commissions), 'CROWN', 'INDIG', and 'MASH' (municipalities, academic institutions, school boards, health).
- The API returns the full list in a single response without page-based pagination.
- Data comes from Alberta Purchasing Connection and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/purchasing-alberta-ca/list-organizations.json`](../../../catalog/models/purchasing-alberta-ca/list-organizations.json) · Store page: https://www.sandbase.ai/model/purchasing-alberta-ca/list-organizations
