# LottieFiles List Trending Searches API: pricing, parameters and code examples

`lottiefiles/list-trending-searches` · data API · LottieFiles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lottiefiles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lottiefiles%2Flist-trending-searches#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring popular motion design search trends on LottieFiles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Flist-trending-searches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Flist-trending-searches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lottiefiles/list-trending-searches"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lottiefiles/list-trending-searches', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lottiefiles/list-trending-searches", {});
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
	result, err := c.Run(ctx, "lottiefiles/list-trending-searches", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lottiefiles/list-trending-searches` with the body above minus `model`.

## Details

This API returns a ranked list of currently trending search queries on LottieFiles. It requires no request parameters or body payload.

### Use cases

- Populating recommended search tags or autocomplete suggestions in animation browser tools.
- Tracking shifts in demand for motion design concepts over time.
- Automating asset prefetching by sending trending terms to the search API.
- Informing design teams about popular animation subjects currently being sought by users.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lottiefiles/list-trending-searches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "link": null,
      "rank": 1,
      "title": "loading"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of trending search entries. |
| `items[]` | An individual trending search query record. |
| `items[].link` | Destination URL associated with the trending query, or null if none is provided. |
| `items[].rank` | Numeric popularity position of the query, starting at 1 for the most popular term. |
| `items[].title` | The search term text. |

### Notes

- This endpoint takes an empty request body and no URL parameters.
- Entries are returned in ascending order based on their rank value.
- Search terms from items[].title can be queried directly via [lottiefiles/search-animations](search-animations.md) to retrieve matching files.
- Data comes from LottieFiles and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lottiefiles/list-trending-searches.json`](../../../catalog/models/lottiefiles/list-trending-searches.json) · Store page: https://www.sandbase.ai/model/lottiefiles/list-trending-searches
