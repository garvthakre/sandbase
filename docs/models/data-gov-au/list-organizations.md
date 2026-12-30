# data.gov.au open data catalogue List Organizations API: pricing, parameters and code examples

`data-gov-au/list-organizations` · data API · data.gov.au open data catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-gov-au-open-data-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-gov-au%2Flist-organizations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Australian government organizations by query term. Retrieve organization slugs and metadata using limit, q, and cursor parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-gov-au%2Flist-organizations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-gov-au%2Flist-organizations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-gov-au/list-organizations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-gov-au/list-organizations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-gov-au/list-organizations", {});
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
	result, err := c.Run(ctx, "data-gov-au/list-organizations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-gov-au/list-organizations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Name prefix/substring to match (organisation autocomplete, e.g. `abs`, `bureau`). Omit to page through every organisation alphabetically.  |
| `limit` | number |  | Limit.  |
| `cursor` | string |  | Offset to resume from (listing only). Pattern: ^[0-9]{1,9}$.  |

## Details

Publishing organisations: paged alphabetical listing with description and dataset count (CKAN organization_list), or a name lookup through organization_autocomplete when `q` is given (ids, slugs and titles only).

### When to use

To find the organisation slug to filter search_datasets by (e.g. `q: "statistics"` for the Australian Bureau of Statistics).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-gov-au/list-organizations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Offset to resume from (listing only). Pattern: ^[0-9]{1,9}$. |
| `limit` | number | No | Limit. |
| `q` | string | No | Name prefix/substring to match (organisation autocomplete, e.g. `abs`, `bureau`). Omit to page through every organisation alphabetically. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.gov.au/data/api/3/action/organization_autocomplete?limit=5&q=statistics",
  "limit": 5,
  "next_cursor": null,
  "observed_at_ms": 1791919901290,
  "offset": 0,
  "organizations": [
    {
      "created": null,
      "description": null,
      "id": "3f0c450f-65a0-413c-aed3-afdc8d695e31",
      "image_url": null,
      "name": "environmental-and-thematic-statistics",
      "package_count": null,
      "title": "Environmental and Thematic Statistics",
      "url": "https://data.gov.au/data/organization/environmental-and-thematic-statistics"
    }
  ],
  "query": "statistics",
  "returned": 5
}
```

### Notes

- Data comes from data.gov.au open data catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-gov-au/list-organizations.json`](../../../catalog/models/data-gov-au/list-organizations.json) · Store page: https://www.sandbase.ai/model/data-gov-au/list-organizations
