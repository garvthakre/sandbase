# OpenGameArt.org Suggest Tags API: pricing, parameters and code examples

`opengameart/suggest-tags` · data API · OpenGameArt.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opengameart-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opengameart%2Fsuggest-tags#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a tag-filtered search_art, to find the exact tag spelling the site uses.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fsuggest-tags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fsuggest-tags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opengameart/suggest-tags", "prefix": "furn"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opengameart/suggest-tags', {'prefix': 'furn'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opengameart/suggest-tags", {
  "prefix": "furn"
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
	result, err := c.Run(ctx, "opengameart/suggest-tags", sandbase.Params{
		"prefix": "furn",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opengameart/suggest-tags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Prefix.  |

## Details

This endpoint returns tag names from OpenGameArt's art-tag taxonomy that match a provided text prefix. It takes a single string parameter, `prefix`, representing the search characters. Use this endpoint to look up exact canonical tag spellings before running filtered asset searches.

### Use cases

- Populating an autocomplete dropdown menu in a game asset search interface.
- Resolving the exact spelling of taxonomy tags before calling tag-filtered endpoints.
- Suggesting relevant art classification keywords as users type search queries.
- Checking whether a specific keyword or category exists in OpenGameArt's tag database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opengameart/suggest-tags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "furn"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475621375,
  "prefix": "furn",
  "source_url": "https://opengameart.org/index.php?q=admin/views/ajax/autocomplete/taxonomy/7/furn",
  "tags": [
    "furnace"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds when the taxonomy response was fetched. |
| `prefix` | The tag prefix string supplied in the request. |
| `source_url` | The upstream OpenGameArt taxonomy autocomplete URL queried for the tags. |
| `tags` | List of matching canonical tag names found in the art taxonomy. |
| `tags[]` | An individual canonical tag name string matching the requested prefix. |

### Notes

- Pass returned tag names verbatim into the tag search parameter of [opengameart/search-art](search-art.md).
- If no taxonomy entries match the requested `prefix`, the `tags` array returns empty.
- No pagination is supported on this endpoint; suggestions are returned in a single array.
- Data comes from OpenGameArt.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opengameart/suggest-tags.json`](../../../catalog/models/opengameart/suggest-tags.json) · Store page: https://www.sandbase.ai/model/opengameart/suggest-tags
