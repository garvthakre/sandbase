# Kaggle Dataset Files API: pricing, parameters and code examples

`kaggle/dataset-files` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fdataset-files#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What files a dataset holds and how large they are, and finding a file for dataset_preview.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdataset-files#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdataset-files#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/dataset-files", "dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/dataset-files', {'dataset': 'boruikang/santa-2026-leaderboard-and-baseline-intel'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/dataset-files", {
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
	result, err := c.Run(ctx, "kaggle/dataset-files", sandbase.Params{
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

Same call via the path form: `POST /v1/api/kaggle/dataset-files` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Address of the dataset, e.g. https://www.kaggle.com/datasets/uciml/iris.  |
| `page` | number |  | Page, from 1.  |
| `folder` | string |  | Folder to look in, e.g. chest_xray/train. Leave out for the top level.  |
| `dataset` | string |  | The dataset's owner/name, as in its address, e.g. uciml/iris. Give this or url.  |

## Details

This API lists the files, subfolders, and tables located in a public Kaggle dataset, including file sizes and table dimensions. Requests require either the dataset identifier in owner/name format or the complete dataset URL. You can optionally supply a folder path to view subdirectories and a page number to paginate through large folders.

### Use cases

- Inspect file names, formats, and byte sizes before downloading files from a Kaggle dataset.
- Retrieve the relative path of a tabular file to preview its rows using the [kaggle/dataset-preview](dataset-preview.md) API.
- Check the row and column counts of structured datasets such as Parquet or CSV files.
- Traverse nested directory trees in image or audio datasets by querying specific subfolders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/dataset-files" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | The dataset's owner/name, as in its address, e.g. uciml/iris. Give this or url. |
| `folder` | string | No | Folder to look in, e.g. chest_xray/train. Leave out for the top level. |
| `page` | number | No | Page, from 1. |
| `url` | string | No | Address of the dataset, e.g. https://www.kaggle.com/datasets/uciml/iris. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel",
  "files": [
    {
      "columns": null,
      "description": "25-second 1280x720 H.264 visual explainer animating Santa 2026's four algorithmic generations (Greedy Binary Chains -> Overshoot & Exact-Div -> Shared Value-...",
      "name": "elf_algorithm_cinema.mp4",
      "path": "elf_algorithm_cinema.mp4",
      "rows": null,
      "size_bytes": 949332
    }
  ],
  "folder": null,
  "folders": [],
  "next_page": null,
  "observed_at_ms": 1798478159646,
  "page": 1,
  "tables": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of items returned in the current directory listing. |
| `dataset` | The dataset identifier formatted as owner/dataset-name. |
| `files[].name` | The name of the file, including its file extension. |
| `files[].path` | The relative path to the file within the dataset directory tree. |
| `files[].size_bytes` | The size of the file in bytes. |
| `files[].rows` | The number of rows in the file for tabular data formats, or null if not applicable. |
| `files[].columns` | The number of columns in the file for tabular data formats, or null if not applicable. |
| `next_page` | The page number for the next page of results, or null if on the final page. |
| `observed_at_ms` | Unix timestamp in milliseconds when the directory contents were retrieved. |

### Notes

- Provide either the `dataset` slug (such as `uciml/iris`) or the full Kaggle `url` in the request.
- Leave `folder` blank to view the top-level root directory, or specify a path string like `chest_xray/train` to view a subfolder.
- Each page returns up to 200 items; paginate by passing the next page integer via the `page` parameter.
- File paths returned in `files[].path` can be passed to [kaggle/dataset-preview](dataset-preview.md) to sample rows from tabular files.
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/dataset-files.json`](../../../catalog/models/kaggle/dataset-files.json) · Store page: https://www.sandbase.ai/model/kaggle/dataset-files
