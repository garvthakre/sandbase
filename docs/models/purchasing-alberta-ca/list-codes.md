# Alberta Purchasing Connection Code Tables API: pricing, parameters and code examples

`purchasing-alberta-ca/list-codes` · data API · Alberta Purchasing Connection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-purchasing-connection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=purchasing-alberta-ca%2Flist-codes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull lookup code tables and filter values used across the Alberta Purchasing Connection platform by specifying a category parameter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Flist-codes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Flist-codes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "purchasing-alberta-ca/list-codes", "category": "opportunity-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('purchasing-alberta-ca/list-codes', {'category': 'opportunity-status'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("purchasing-alberta-ca/list-codes", {
  "category": "opportunity-status"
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
	result, err := c.Run(ctx, "purchasing-alberta-ca/list-codes", sandbase.Params{
		"category": "opportunity-status",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/purchasing-alberta-ca/list-codes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string | yes | Code table name, e.g. opportunity-status, opportunity-solicitation-type, region-of-delivery, trade-agreement, root. Pattern: ^[a-z][a-z0-9-]{1,60}$.  |

## Details

Returns lookup code tables used across the Alberta Purchasing Connection platform for search filters and posting fields. It requires a `category` parameter specifying the table name, such as `opportunity-status`, `region-of-delivery`, or `root` to see all available tables.

### Use cases

- Discover valid filter values to use when querying [purchasing-alberta-ca/search-postings](search-postings.md).
- Translate raw codes like solicitation types or trade agreement codes returned by [purchasing-alberta-ca/get-posting](get-posting.md) into human-readable labels.
- Retrieve the full list of delivery regions across Alberta to build location selection interfaces.
- Fetch the complete catalog of valid code categories by passing 'root' as the category name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/purchasing-alberta-ca/list-codes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "opportunity-status"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Code table name, e.g. opportunity-status, opportunity-solicitation-type, region-of-delivery, trade-agreement, root. Pattern: ^[a-z][a-z0-9-]{1,60}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_categories": [
    "buyer-organization-role"
  ],
  "category": "opportunity-status",
  "codes": [
    {
      "code": "CLOSED",
      "description": "Closed",
      "display_value": "Closed",
      "id": "f687536d-9287-43f9-b7a8-96a36e6f452a",
      "is_active": true
    }
  ],
  "count": 9,
  "observed_at_ms": 1798442965966,
  "source_url": "https://purchasing.alberta.ca/api/lookup"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The name of the lookup category requested in the query. |
| `available_categories[]` | String identifier for an available lookup table category supported by the system. |
| `codes[].code` | Machine-readable code value used in API filters and posting records. |
| `codes[].display_value` | Human-readable label for the code displayed in user interfaces. |
| `codes[].description` | Text description explaining the meaning of the code. |
| `codes[].id` | Unique UUID assigned to the code definition entry. |
| `codes[].is_active` | Boolean flag indicating whether the code is currently active and valid for use. |
| `count` | Total integer count of code definitions returned for the requested category. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the lookup data was fetched. |
| `source_url` | Upstream URL endpoint where the lookup table data was retrieved. |

### Notes

- The `category` parameter must match the pattern `^[a-z][a-z0-9-]{1,60}$`; requesting an invalid or unrecognized category returns a `not_found` error.
- Querying with `category: "root"` retrieves the full list of all accessible lookup category names.
- Use the values found in `codes[].code` when specifying search parameters in [purchasing-alberta-ca/search-postings](search-postings.md).
- Data comes from Alberta Purchasing Connection and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/purchasing-alberta-ca/list-codes.json`](../../../catalog/models/purchasing-alberta-ca/list-codes.json) · Store page: https://www.sandbase.ai/model/purchasing-alberta-ca/list-codes
