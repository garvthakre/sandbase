# Kaggle Writeup API: pricing, parameters and code examples

`kaggle/writeup` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fwriteup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How a team solved a competition.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fwriteup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fwriteup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/writeup", "url": "https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/writeup', {'url': 'https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/writeup", {
  "url": "https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution"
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
	result, err := c.Run(ctx, "kaggle/writeup", sandbase.Params{
		"url": "https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/writeup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Address of the report-up, e.g. https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution.  |

## Details

This API retrieves the full text and metadata of a Kaggle competition solution writeup. It requires a single writeup URL as its input parameter. The response provides the writeup title, full markdown text, team rank, vote count, author profile details, and timestamps.

### Use cases

- Extract machine learning methodology and feature engineering strategies from winning competition solutions.
- Catalog historical solutions submitted by specific Kaggle Grandmasters and Masters.
- Collect top-performing solution writeups alongside team ranks for automated benchmarking and research.
- Correlate community vote counts with team placement to identify the most valued approaches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/writeup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Address of the report-up, e.g. https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    {
      "name": "tascj",
      "tier": "grandmaster",
      "username": "tascj0"
    }
  ],
  "competition": "rsna-knee-abnormality-detection",
  "links": [],
  "observed_at_ms": 1798478169741,
  "published_at": "2026-10-25T02:00:59.907Z",
  "subtitle": null,
  "team_rank": 1,
  "text": "Thanks to RSNA, the annotators and Kaggle for organizing this competition, and to my teammate @liushuzhi .\n\nThis is my part of Team Kangaroo's solution. @liu...",
  "title": "1st Place Solution",
  "topic_id": 752468,
  "updated_at": "2026-10-26T00:03:22.670569100Z",
  "url": "https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution",
  "votes": 136
}
```

### Response fields

| Field | Meaning |
|---|---|
| `competition` | Identifier slug of the competition the writeup belongs to. |
| `team_rank` | Final integer rank of the team on the competition leaderboard. |
| `title` | Headline title of the solution post. |
| `text` | Complete body text of the solution writeup. |
| `votes` | Total count of upvotes received by the writeup. |
| `authors[]` | List of team members credited as authors on the writeup. |
| `authors[].username` | Kaggle username handle for the author. |
| `authors[].tier` | Kaggle performance tier of the author, such as grandmaster. |
| `published_at` | ISO 8601 timestamp representing when the writeup was first published. |

### Notes

- Input URLs can be collected from the `writeup_url` field returned by [kaggle/leaderboard](leaderboard.md) or from [kaggle/discussions](discussions.md).
- The `url` parameter requires a full Kaggle writeup link formatted as `https://www.kaggle.com/competitions/<competition>/writeups/<writeup-slug>`.
- The `links` array contains external URLs referenced in the solution post and will be empty if none are present.
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/writeup.json`](../../../catalog/models/kaggle/writeup.json) · Store page: https://www.sandbase.ai/model/kaggle/writeup
