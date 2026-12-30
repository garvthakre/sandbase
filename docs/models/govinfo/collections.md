# GovInfo Collections API: pricing, parameters and code examples

`govinfo/collections` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fcollections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover collection codes for `search`'s `collections` filter or `browse_collection`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fcollections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fcollections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/collections", {});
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
	result, err := c.Run(ctx, "govinfo/collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/collections` with the body above minus `model`.

## Details

This API returns the list of all searchable GovInfo publication collections, including their unique short codes and full display names. It requires no input parameters. Use it to discover valid collection codes before querying search and browsing endpoints.

### Use cases

- Populate collection selection menus in legal and civic research applications.
- Look up standard collection codes such as BILLS, CFR, or USCODE for downstream queries.
- Obtain valid collection identifiers to use in the collections filter of [govinfo/search](search.md).
- Identify available collection codes to query with [govinfo/browse-collection](browse-collection.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collections": [
    {
      "code": "BILLS",
      "name": "Congressional Bills"
    }
  ],
  "count": 39,
  "observed_at_ms": 1798441768740
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collections` | List of available GovInfo document collection objects. |
| `collections[].code` | Short alphanumeric identifier for the collection, such as BILLS or CCAL. |
| `collections[].name` | Full display name of the publication collection. |
| `count` | Total number of collections returned in the list. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the collection list was retrieved. |

### Notes

- This endpoint requires no parameters and returns the complete list of collections in a single response without pagination.
- The values in `collections[].code` are required inputs for filtering in [govinfo/search](search.md) and navigating in [govinfo/browse-collection](browse-collection.md).
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/collections.json`](../../../catalog/models/govinfo/collections.json) · Store page: https://www.sandbase.ai/model/govinfo/collections
