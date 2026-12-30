# Fish Audio Search Voices API: pricing, parameters and code examples

`fish-audio/search-voices` · data API · Fish Audio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fish-audio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fish-audio%2Fsearch-voices#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding AI text-to-speech voice models on Fish Audio by keyword, language code, tag, or popularity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fish-audio%2Fsearch-voices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fish-audio%2Fsearch-voices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fish-audio/search-voices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fish-audio/search-voices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fish-audio/search-voices", {});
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
	result, err := c.Run(ctx, "fish-audio/search-voices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fish-audio/search-voices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Optional tag filter (e.g. 'male', 'female', 'deep', 'cinematic').  |
| `page` | number |  | Page number (1-based, default 1).  |
| `limit` | number |  | Results per page (default 10).  |
| `title` | string |  | Optional voice title search query (e.g. 'narrator', 'announcer', 'podcast').  |
| `sort_by` | string |  | Sort order (default 'score').  |
| `language` | string |  | Optional ISO language filter (e.g. 'en', 'zh', 'ja', 'es', 'fr').  |

## Details

The Fish Audio Search Voices API queries Fish Audio's directory of public AI text-to-speech voice models. It returns voice metadata including identifiers, creator details, supported languages, usage metrics, and tags. All search and filter parameters, such as language, tag, title, and sort order, are optional.

### Use cases

- Find available text-to-speech voices for a specific language code like 'en' or 'es'.
- Discover popular voice models ranked by score, likes, or usage volume.
- Filter character or narration voices using specific tags such as 'male' or 'female'.
- Look up model IDs by title keyword to retrieve full voice details via [fish-audio/get-voice](get-voice.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fish-audio/search-voices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Optional ISO language filter (e.g. 'en', 'zh', 'ja', 'es', 'fr'). |
| `limit` | number | No | Results per page (default 10). |
| `page` | number | No | Page number (1-based, default 1). |
| `sort_by` | string | No | Sort order (default 'score'). |
| `tag` | string | No | Optional tag filter (e.g. 'male', 'female', 'deep', 'cinematic'). |
| `title` | string | No | Optional voice title search query (e.g. 'narrator', 'announcer', 'podcast'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "items": [
    {
      "author": "Club RM Studios Latinoamérica",
      "created_at": "2025-07-11T02:00:27.005000Z",
      "id": "90e65eaaf50e4470b8e6d43ee6afd7d5",
      "languages": [
        "en"
      ],
      "like_count": 35171,
      "tags": [
        "male"
      ],
      "task_count": 22404389,
      "title": "Super Smash Bros. 4/Ultimate Announcer",
      "url": "https://fish.audio/m/90e65eaaf50e4470b8e6d43ee6afd7d5/",
      "voice_type": "tts"
    }
  ],
  "returned": 10,
  "total": 1000,
  "url": "https://api.fish.audio/model?page_size=10&page_number=1&sort_by=score"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean indicator that is true if there are additional pages of results. |
| `returned` | The number of voice model records returned in the current response page. |
| `total` | The total count of matching voice models found across all pages. |
| `items[].id` | Unique alphanumeric identifier for the voice model. |
| `items[].title` | The display name of the voice model. |
| `items[].author` | The display name or username of the model creator. |
| `items[].languages[]` | ISO language codes supported by the voice model (for example, 'en', 'es', or 'ru'). |
| `items[].tags[]` | Descriptive style and demographic labels assigned to the voice, such as 'male' or 'narration'. |
| `items[].like_count` | Total count of user likes received by the voice model. |
| `items[].task_count` | Total count of synthesis generation tasks executed using this voice model. |

### Notes

- Pagination is 1-based and controlled using 'page' (default 1) and 'limit' (default 10 results per page).
- Sort order defaults to 'score', but results can also be filtered by specific language codes, tags, or title substrings.
- Use the returned 'items[].id' with [fish-audio/get-voice](get-voice.md) to inspect individual voice model profiles.
- Data comes from Fish Audio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fish-audio/search-voices.json`](../../../catalog/models/fish-audio/search-voices.json) · Store page: https://www.sandbase.ai/model/fish-audio/search-voices
