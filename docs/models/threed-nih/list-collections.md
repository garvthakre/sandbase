# NIH 3D List Collections API: pricing, parameters and code examples

`threed-nih/list-collections` · data API · NIH 3D · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-3d.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threed-nih%2Flist-collections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover collection slugs (Heart Library, Human Reference Atlas, 3D Pollen Library, COVID-19 Response, ...) before searching within one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threed-nih%2Flist-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threed-nih%2Flist-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threed-nih/list-collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threed-nih/list-collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threed-nih/list-collections", {});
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
	result, err := c.Run(ctx, "threed-nih/list-collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threed-nih/list-collections` with the body above minus `model`.

## Details

This API returns a directory of curated NIH 3D model collections, including their titles, summary descriptions, slugs, and web URLs. It requires no request parameters. You can use the retrieved collection slugs to scope model queries in search endpoints.

### Use cases

- Populate collection filter dropdowns in a 3D model browsing interface.
- Look up valid collection slugs before querying [threed-nih/search](search.md).
- Display curated biomedical topic summaries with direct links to their portal pages.
- Monitor newly added or updated thematic 3D repositories hosted on NIH 3D.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threed-nih/list-collections" \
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
      "description": "High-resolution 3D models of pollen and spores from diverse plant species by Cardiff University’s Bioimaging Research Hub.",
      "slug": "3d-pollen-library",
      "title": "3D Pollen Library",
      "url": "https://3d.nih.gov/collections/3d-pollen-library"
    }
  ],
  "observed_at_ms": 1798475677979
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collections[]` | List of curated 3D model collection records. |
| `collections[].description` | Text summary describing the topic, contents, and institutional contributors of the collection. |
| `collections[].slug` | Short URL-friendly identifier for the collection, used as an input filter for searches. |
| `collections[].title` | Display name of the collection. |
| `collections[].url` | Web address pointing to the collection's landing page on 3d.nih.gov. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the collections list was captured. |

### Notes

- The request body must be an empty JSON object with no parameters.
- The full list of collections is returned in a single array without pagination.
- Pass values from `collections[].slug` into the collection filter of [threed-nih/search](search.md) to retrieve models belonging to that collection.
- Data comes from NIH 3D and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threed-nih/list-collections.json`](../../../catalog/models/threed-nih/list-collections.json) · Store page: https://www.sandbase.ai/model/threed-nih/list-collections
