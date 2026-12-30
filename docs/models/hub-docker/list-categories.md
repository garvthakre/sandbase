# Docker Hub List Categories API: pricing, parameters and code examples

`hub-docker/list-categories` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up the category slug to filter a search by, or show the available categories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/list-categories", {});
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
	result, err := c.Run(ctx, "hub-docker/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hub-docker/list-categories` with the body above minus `model`.

## Details

Returns the list of Docker Hub catalog categories, including each category's human-readable name and query slug. The endpoint requires no input parameters or request body. Category slugs obtained here can be passed as filters to downstream search endpoints.

### Use cases

- Populate category navigation menus or filter dropdowns in a container discovery interface.
- Retrieve valid category slugs to construct targeted queries for image searches.
- Validate whether a user-provided category tag matches an official Docker Hub category.
- Cache the standard Docker Hub catalog taxonomy for local image classification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Networking",
      "slug": "networking"
    }
  ],
  "count": 16,
  "observed_at_ms": 1798475373384,
  "source_url": "https://hub.docker.com/v2/categories/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of available Docker Hub image categories. |
| `categories[].name` | The display name of the category, such as 'Languages & frameworks'. |
| `categories[].slug` | The URL-safe string identifier for the category used in API queries. |
| `count` | The total number of categories returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the categories list was fetched. |
| `source_url` | The Docker Hub API URL from which the category data was retrieved. |

### Notes

- This endpoint takes no query parameters and returns the full set of categories in a single payload without pagination.
- The values in `categories[].slug` are designed to be supplied to the `categories` parameter in [hub-docker/search-images](search-images.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/list-categories.json`](../../../catalog/models/hub-docker/list-categories.json) · Store page: https://www.sandbase.ai/model/hub-docker/list-categories
