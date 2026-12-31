# Unsplash Topic Directory API: pricing, parameters and code examples

`unsplash/list-topics` · data API · Unsplash · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unsplash.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unsplash%2Flist-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovering topic slugs for get_topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Flist-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Flist-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unsplash/list-topics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unsplash/list-topics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unsplash/list-topics", {});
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
	result, err := c.Run(ctx, "unsplash/list-topics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unsplash/list-topics` with the body above minus `model`.

## Details

This API retrieves current featured photo and illustration topics from Unsplash's topic navigation. It requires no input parameters and returns a list of active topic objects with their slugs, titles, and metadata.

### Use cases

- Populate category navigation menus or filters in a media application.
- Discover valid topic slugs to use with the [unsplash/get-topic](get-topic.md) API.
- Identify seasonal or time-limited photo topics based on expiration dates.
- Filter and display available media channels by supported media types such as photos.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unsplash/list-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 18,
  "observed_at_ms": 1798333056171,
  "results": [
    {
      "ends_at": "2026-12-31T23:59:59Z",
      "featured": true,
      "media_types": [
        "photo"
      ],
      "slug": "the-holidays",
      "title": "The Holidays",
      "url": "https://unsplash.com/t/the-holidays"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of topic items returned in the results array. |
| `observed_at_ms` | Unix timestamp in milliseconds when the topic list was fetched. |
| `results` | List of active topic objects featured in the platform's navigation. |
| `results[].ends_at` | ISO 8601 UTC timestamp indicating when the topic closes, or null if it does not expire. |
| `results[].featured` | Boolean flag showing whether the topic is currently promoted as featured. |
| `results[].media_types` | Array of strings indicating the types of media included, such as "photo". |
| `results[].slug` | URL-friendly string identifier for the topic, used in topic-specific API calls. |
| `results[].title` | Human-readable display name of the topic. |
| `results[].url` | Full web URL to the topic's public page on Unsplash. |

### Notes

- Requests require an empty JSON object (`{}`) with no parameters.
- Use the values in `results[].slug` to fetch detailed data for a specific topic using [unsplash/get-topic](get-topic.md).
- Some topics have an expiration date in `ends_at`, while ongoing topics return `null`.
- Data comes from Unsplash and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unsplash/list-topics.json`](../../../catalog/models/unsplash/list-topics.json) · Store page: https://www.sandbase.ai/model/unsplash/list-topics
