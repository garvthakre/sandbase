# Kaggle Notebooks API: pricing, parameters and code examples

`kaggle/notebooks` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fnotebooks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding notebooks for a competition or dataset, the best scoring or most voted.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fnotebooks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fnotebooks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/notebooks", "competition": "arc-prize-2025"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/notebooks', {'competition': 'arc-prize-2025'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/notebooks", {
  "competition": "arc-prize-2025"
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
	result, err := c.Run(ctx, "kaggle/notebooks", sandbase.Params{
		"competition": "arc-prize-2025",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/notebooks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page, from 1.  |
| `sort` | string |  | hot (default), votes, comments, newest, recently_run, views, or by public score: score_high from the highest number, score_low from the lowest, whichever is better for the metric. Scores sort only with competition and…  |
| `query` | string |  | Words to look for. One of query, competition and dataset is needed.  |
| `dataset` | string |  | Only notebooks using this dataset, as owner/name, e.g. uciml/iris.  |
| `competition` | string |  | Only notebooks made for this competition, e.g. titanic.  |

## Details

Returns a paginated list of public Kaggle notebooks matching a text search, competition, or dataset reference. Each item includes metadata such as author details, vote and view counts, execution environment, and attached input sources. At least one of query, competition, or dataset must be supplied in the request.

### Use cases

- Find top-voted starter notebooks for a specific machine learning competition.
- Identify notebooks that consume a particular dataset identifier.
- Monitor recently run solutions submitted to an active competition.
- Discover public code solutions scored high or low on the competition leaderboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/notebooks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"competition": "arc-prize-2025"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `competition` | string | No | Only notebooks made for this competition, e.g. titanic. |
| `dataset` | string | No | Only notebooks using this dataset, as owner/name, e.g. uciml/iris. |
| `page` | number | No | Page, from 1. |
| `query` | string | No | Words to look for. One of query, competition and dataset is needed. |
| `sort` | string | No | hot (default), votes, comments, newest, recently_run, views, or by public score: score_high from the highest number, score_low from the lowest, whichever is better for the metric. Scores sort only with competition and without query. Kaggle's counts lag, so a few rows can be slightly out of order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_page": 2,
  "notebooks": [
    {
      "author": {
        "name": "christopher athans crow",
        "tier": "contributor",
        "username": "cchrisaa"
      },
      "best_public_score": 0,
      "comments": 0,
      "created_at": "2025-07-18T05:22:02.826046600Z",
      "language": "Python",
      "last_run_at": "2025-07-18T05:38:06.083Z",
      "medal": null,
      "notebook": "cchrisaa/notebook629303e287",
      "sources": [
        {
          "kind": "competition",
          "name": "ARC Prize 2025",
          "url": "https://www.kaggle.com/competitions/arc-prize-2025"
        }
      ],
      "title": "notebook629303e287",
      "url": "https://www.kaggle.com/code/cchrisaa/notebook629303e287",
      "uses_gpu": false,
      "version_id": 251129963,
      "views": 311,
      "votes": 3
    }
  ],
  "observed_at_ms": 1798478171643,
  "page": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of notebook records returned in the current page. |
| `next_page` | The index of the subsequent page, or null if there are no additional pages. |
| `notebooks[].author.username` | Kaggle username of the notebook's creator. |
| `notebooks[].best_public_score` | The highest public competition score achieved by this notebook, or null if unsubmitted. |
| `notebooks[].notebook` | The canonical notebook slug formatted as owner/title. |
| `notebooks[].sources[].kind` | The category of the attached resource, such as 'competition' or 'dataset'. |
| `notebooks[].uses_gpu` | Boolean flag indicating whether GPU hardware acceleration was enabled for the run. |
| `notebooks[].views` | Total count of public views received by the notebook. |
| `notebooks[].votes` | Total number of upvotes awarded to the notebook. |

### Notes

- Requests require at least one filter: 'query', 'competition', or 'dataset' formatted as 'owner/name'.
- Results return up to 20 notebooks per page and are paginated via the 'page' parameter starting at 1.
- Sorting by 'score_high' or 'score_low' is only supported when 'competition' is specified and 'query' is omitted.
- To retrieve cell source code, output files, or version history for an entry, query [kaggle/notebook](notebook.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/notebooks.json`](../../../catalog/models/kaggle/notebooks.json) · Store page: https://www.sandbase.ai/model/kaggle/notebooks
