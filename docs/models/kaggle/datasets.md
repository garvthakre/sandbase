# Kaggle Datasets API: pricing, parameters and code examples

`kaggle/datasets` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fdatasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding datasets on a subject.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdatasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdatasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/datasets", {});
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
	result, err := c.Run(ctx, "kaggle/datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page, from 1.  |
| `sort` | string |  | hot (default), votes, updated, downloads or usability, highest or latest first. Kaggle's counts lag, so a few rows can be slightly out of order.  |
| `query` | string |  | Words to look for, e.g. ohlcv. Leave out to list all.  |
| `license` | string |  | Keep this family of licenses. Default any.  |
| `file_type` | string |  | Keep datasets holding this kind of file. Default any.  |

## Details

This API searches and returns public Kaggle datasets matching given search terms, file formats, and licenses. All request parameters are optional, allowing for broad listings or targeted queries. Results are returned 20 per page and include summary metrics such as file types, byte size, votes, and download counts.

### Use cases

- Find datasets containing CSV or JSON files matching specific machine learning topics.
- Monitor recently updated datasets within a particular research domain.
- Identify high-usability open datasets filtered by permissive software licenses.
- Track top-voted or trending datasets across the Kaggle platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file_type` | string | No | Keep datasets holding this kind of file. Default any. |
| `license` | string | No | Keep this family of licenses. Default any. |
| `page` | number | No | Page, from 1. |
| `query` | string | No | Words to look for, e.g. ohlcv. Leave out to list all. |
| `sort` | string | No | hot (default), votes, updated, downloads or usability, highest or latest first. Kaggle's counts lag, so a few rows can be slightly out of order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "datasets": [
    {
      "created_at": "2026-12-06T13:54:01.993Z",
      "dataset": "boruikang/santa-2026-leaderboard-and-baseline-intel",
      "downloads": 177721,
      "file_types": [
        {
          "files": 2,
          "type": "other"
        }
      ],
      "license": "CC BY-SA 4.0",
      "notebooks": 42,
      "owner": "Borui",
      "size_bytes": 1026930,
      "subtitle": "Hourly leaderboard telemetry, public algorithm benchmarks & 48-reg explainer",
      "tags": [
        "computer science"
      ],
      "title": "Santa 2026 | Live Intel & Frontier | LB 123,907",
      "updated_at": "2026-12-28T16:03:06.593Z",
      "url": "https://www.kaggle.com/datasets/boruikang/santa-2026-leaderboard-and-baseline-intel",
      "usability": 1,
      "version": 529,
      "views": 8968,
      "votes": 75
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798475551011,
  "page": 1,
  "total": 824868
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of datasets returned in the current page. |
| `datasets[].dataset` | The unique identifier of the dataset in owner/dataset-slug format. |
| `datasets[].downloads` | Total number of times the dataset has been downloaded. |
| `datasets[].file_types[].type` | The file format extension or category, such as csv, json, or other. |
| `datasets[].file_types[].files` | The count of individual files matching the corresponding file type. |
| `datasets[].license` | The distribution license applied to the dataset. |
| `datasets[].size_bytes` | The total uncompressed size of the dataset measured in bytes. |
| `datasets[].usability` | Kaggle dataset documentation usability rating scaled from 0 to 1. |
| `total` | The total number of datasets matching the query across all pages. |

### Notes

- Results are paginated at 20 datasets per page, using the `page` parameter starting at 1.
- Sorting options include hot, votes, updated, downloads, and usability, though underlying counts may cause minor ranking variations.
- To retrieve detailed metadata or file listings for a specific dataset, use [kaggle/dataset](dataset.md) or [kaggle/dataset-files](dataset-files.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/datasets.json`](../../../catalog/models/kaggle/datasets.json) · Store page: https://www.sandbase.ai/model/kaggle/datasets
