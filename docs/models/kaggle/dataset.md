# Kaggle Dataset API: pricing, parameters and code examples

`kaggle/dataset` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fdataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

License, description, size or freshness of a named dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/dataset", "dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/dataset', {'dataset': 'boruikang/santa-2026-leaderboard-and-baseline-intel'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/dataset", {
  "dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel"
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
	result, err := c.Run(ctx, "kaggle/dataset", sandbase.Params{
		"dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Address of the dataset, e.g. https://www.kaggle.com/datasets/uciml/iris.  |
| `dataset` | string |  | The dataset's owner/name, as in its address, e.g. uciml/iris. Give this or url.  |

## Details

This API retrieves metadata and data card details for a specific public Kaggle dataset. It requires either the dataset identifier formatted as 'owner/name' or the full Kaggle dataset URL. The response includes details such as description, license, file size, version number, tags, and engagement counts.

### Use cases

- Verify the license terms and allowed usage of a dataset before incorporating it into a machine learning pipeline.
- Check the last update timestamp and current version number to determine if local cached data needs to be refreshed.
- Inspect total dataset size in bytes and file formats before initiating a download.
- Evaluate community interest and adoption by monitoring view, download, vote, and notebook counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | The dataset's owner/name, as in its address, e.g. uciml/iris. Give this or url. |
| `url` | string | No | Address of the dataset, e.g. https://www.kaggle.com/datasets/uciml/iris. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel",
  "description": "# Santa 2026 — Global Leaderboard Evolution & Public Algorithm Benchmark Intelligence\n\nMaintained automatically by the **Autodemia** research telemetry pipel...",
  "discussions": 0,
  "downloads": 177579,
  "file_extensions": [
    ".mp4"
  ],
  "license": {
    "name": "CC BY-SA 4.0",
    "url": "https://creativecommons.org/licenses/by-sa/4.0/"
  },
  "notebooks": 42,
  "observed_at_ms": 1798478161702,
  "owner": {
    "name": "Borui",
    "username": "boruikang"
  },
  "size_bytes": 1026886,
  "subtitle": "Hourly leaderboard telemetry, public algorithm benchmarks & 48-reg explainer",
  "tags": [
    "computer science"
  ],
  "title": "Santa 2026 | Live Intel & Frontier | LB 123,907",
  "updated_at": "2026-12-28T15:03:01.370Z",
  "url": "https://www.kaggle.com/datasets/boruikang/santa-2026-leaderboard-and-baseline-intel",
  "version": 528,
  "views": 8956,
  "votes": 75
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The dataset identifier formatted as owner/name. |
| `description` | The full text description and data card contents formatted in Markdown. |
| `license.name` | The formal name of the license governing dataset usage. |
| `size_bytes` | The total uncompressed size of the dataset measured in bytes. |
| `version` | The current published release version number of the dataset. |
| `updated_at` | The ISO 8601 UTC timestamp indicating when the dataset was last updated. |
| `file_extensions[]` | List of file extensions present in the dataset. |
| `tags[]` | Categories and topic tags assigned to the dataset. |
| `downloads` | The total number of times the dataset has been downloaded. |

### Notes

- You must provide either the 'dataset' parameter (e.g., 'owner/name') or the full 'url' parameter.
- To inspect individual files inside the dataset, use the [kaggle/dataset-files](dataset-files.md) API.
- To sample the actual rows and table structures without downloading, use the [kaggle/dataset-preview](dataset-preview.md) API.
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/dataset.json`](../../../catalog/models/kaggle/dataset.json) · Store page: https://www.sandbase.ai/model/kaggle/dataset
