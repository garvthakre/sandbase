# Openverse Audio Sources API: pricing, parameters and code examples

`openverse/list-sources` · data API · Openverse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openverse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openverse%2Flist-sources#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pick values for search_audio's source filter, or see how much audio each collection contributes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Flist-sources#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Flist-sources#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openverse/list-sources"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openverse/list-sources', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openverse/list-sources", {});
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
	result, err := c.Run(ctx, "openverse/list-sources", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openverse/list-sources` with the body above minus `model`.

## Details

This API returns statistics and metadata for all audio collections indexed by Openverse, sorted in descending order by collection size. It requires no request parameters or body.

### Use cases

- Find valid source identifier strings to filter requests in search audio endpoints.
- Display human-readable source names and links alongside audio search results.
- Analyze the distribution and volume of audio tracks across different external providers.
- Calculate the total indexed audio catalog size across all supported collections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openverse/list-sources" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "credit": "Made using Openverse; not endorsed or certified by Openverse.",
  "observed_at_ms": 1798475502682,
  "source_url": "https://api.openverse.org/v1/audio/stats/",
  "sources": [
    {
      "audio_count": 4025179,
      "display_name": "Wikimedia Commons",
      "name": "wikimedia_audio",
      "url": "https://commons.wikimedia.org/wiki/Main_Page"
    }
  ],
  "total_audio": 5261789
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of individual source collections returned in the response array. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the statistics were captured. |
| `total_audio` | The total count of indexed audio items aggregated across all listed collections. |
| `sources[].name` | The machine-readable identifier for the collection, used as the filter value in search queries. |
| `sources[].display_name` | The human-readable title of the audio collection provider. |
| `sources[].url` | The homepage URL of the upstream audio provider. |
| `sources[].audio_count` | The total number of audio tracks indexed from this specific source collection. |

### Notes

- This endpoint takes no query parameters and returns the entire set of indexed audio sources in a single payload.
- Results in the sources list are pre-sorted in descending order by the number of indexed audio items.
- Use the value from sources[].name to restrict searches by provider in [openverse/search-audio](search-audio.md).
- Data comes from Openverse and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openverse/list-sources.json`](../../../catalog/models/openverse/list-sources.json) · Store page: https://www.sandbase.ai/model/openverse/list-sources
