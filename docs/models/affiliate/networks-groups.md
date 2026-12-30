# Affiliate.com Networks Groups API: pricing, parameters and code examples

`affiliate/networks-groups` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fnetworks-groups#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

List the affiliate platform brands Affiliate.com aggregates, before narrowing to their regional networks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fnetworks-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fnetworks-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/networks-groups"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/networks-groups', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/networks-groups", {});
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
	result, err := c.Run(ctx, "affiliate/networks-groups", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/networks-groups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fields` | string |  | Comma-separated field names to keep in each record, for example `id,name,logo_url`. Omit for every field.  |

## Details

This API returns the list of parent affiliate platform brands aggregated by Affiliate.com, including brands like Amazon and Rakuten. It requires no mandatory parameters and returns all network groups in the data array. Callers can optionally provide a fields parameter to restrict which attributes are included in the output.

### Use cases

- Populating a top-level affiliate network platform dropdown filter in an analytics dashboard.
- Mapping internal affiliate brand identifiers to Affiliate.com network group IDs.
- Discovering platform brand IDs to filter regional network queries in [affiliate/networks-list](networks-list.md).
- Auditing the full catalog of major affiliate platforms supported by the service.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/networks-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fields` | string | No | Comma-separated field names to keep in each record, for example `id,name,logo_url`. Omit for every field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "id": 91,
      "name": "Amazon"
    }
  ],
  "meta": {
    "current_page": 1,
    "fields": [
      "id"
    ],
    "from": 1,
    "last_page": 1,
    "per_page": 100,
    "to": 39,
    "total": 39
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].id` | Unique integer identifier for the affiliate platform brand. |
| `data[].name` | Display name of the affiliate platform brand. |
| `meta.current_page` | 1-based index of the current results page. |
| `meta.fields[]` | List of string field keys included in each group object. |
| `meta.from` | 1-based index of the first record included in this response. |
| `meta.last_page` | Final page number available for this dataset. |
| `meta.per_page` | Maximum number of records configured per page. |
| `meta.to` | 1-based index of the last record included in this response. |
| `meta.total` | Total count of affiliate network groups available. |

### Notes

- The fields parameter takes a comma-separated string of attribute names, such as id,name,logo_url, to limit the returned fields.
- Pagination parameters like page and per_page are ignored; the endpoint returns all available network groups in a single response.
- Use group IDs retrieved here to query specific regional networks via [affiliate/networks-list](networks-list.md).
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/networks-groups.json`](../../../catalog/models/affiliate/networks-groups.json) · Store page: https://www.sandbase.ai/model/affiliate/networks-groups
