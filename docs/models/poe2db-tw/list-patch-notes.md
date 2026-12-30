# PoE2DB List Patch Notes API: pricing, parameters and code examples

`poe2db-tw/list-patch-notes` · data API · PoE2DB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poe2db.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=poe2db-tw%2Flist-patch-notes#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to discover PoE2DB patch note version pages and obtain their slugs for get_entity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=poe2db-tw%2Flist-patch-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=poe2db-tw%2Flist-patch-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "poe2db-tw/list-patch-notes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('poe2db-tw/list-patch-notes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("poe2db-tw/list-patch-notes", {});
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
	result, err := c.Run(ctx, "poe2db-tw/list-patch-notes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/poe2db-tw/list-patch-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of patch note entries to return.  |

## Details

This API returns a list of Path of Exile 2 patch note entries indexed by PoE2DB, providing version labels, slugs, and web URLs. It accepts an optional numeric limit parameter to control the number of entries returned.

### Use cases

- Discovering available game patch versions to track historical updates.
- Obtaining version slugs to retrieve detailed patch contents via [poe2db-tw/get-entity](get-entity.md).
- Generating links to official PoE2DB patch note pages within a dashboard or community tool.
- Checking the total count of documented game patches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/poe2db-tw/list-patch-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of patch note entries to return. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "label": "Version 3.9.0",
      "slug": "Version_3.9.0",
      "url": "https://poe2db.tw/us/Version_3.9.0"
    }
  ],
  "total": 41
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of patch note records matching the query. |
| `items[].label` | The display name of the patch note entry, typically showing the version number. |
| `items[].slug` | The unique identifier string for the patch entry, used in entity lookups. |
| `items[].url` | The full HTTPS URL pointing to the patch note page on PoE2DB. |
| `total` | The total count of indexed patch note entries available in the database. |

### Notes

- Set the `limit` integer in the request body to restrict the number of returned items.
- The values from `items[].slug` can be used with [poe2db-tw/get-entity](get-entity.md) to retrieve the full content of a specific patch note page.
- The `total` field indicates the total entries available across the database, which may exceed the number of returned items.
- Data comes from PoE2DB and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/poe2db-tw/list-patch-notes.json`](../../../catalog/models/poe2db-tw/list-patch-notes.json) · Store page: https://www.sandbase.ai/model/poe2db-tw/list-patch-notes
