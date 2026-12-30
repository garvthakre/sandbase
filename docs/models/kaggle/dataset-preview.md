# Kaggle Dataset Preview API: pricing, parameters and code examples

`kaggle/dataset-preview` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fdataset-preview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking columns, sample rows, labels or annotation format before choosing a dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdataset-preview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdataset-preview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/dataset-preview", "file": "olist_orders_dataset.csv"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/dataset-preview', {'file': 'olist_orders_dataset.csv'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/dataset-preview", {
  "file": "olist_orders_dataset.csv"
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
	result, err := c.Run(ctx, "kaggle/dataset-preview", sandbase.Params{
		"file": "olist_orders_dataset.csv",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/dataset-preview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Address of the dataset, e.g. https://www.kaggle.com/datasets/uciml/iris.  |
| `file` | string | yes | Path of the file inside the dataset, as dataset_files gives it, e.g. olist_orders_dataset.csv.  |
| `page` | number |  | Page of a table's columns, 50 each, from 1. The rows are the same on every page.  |
| `dataset` | string |  | The dataset's owner/name, as in its address, e.g. uciml/iris. Give this or url.  |

## Details

This API returns a preview of a single file from a public Kaggle dataset without downloading the entire file. Depending on the file type, it returns the first 50 rows and schema of a table, the initial lines of a text file, or an image URL. Requests require the relative file path and either the dataset owner/slug identifier or its full Kaggle URL.

### Use cases

- Inspect table schemas and inferred column types before downloading an entire dataset.
- Examine the first few rows of data to verify formatting, delimiter handling, and sample values.
- Read the opening lines of text files, annotations, or YAML configuration files.
- Retrieve an image URL to check visual quality or sample labels in computer vision datasets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/dataset-preview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "olistbr/brazilian-ecommerce", "file": "olist_orders_dataset.csv"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | The dataset's owner/name, as in its address, e.g. uciml/iris. Give this or url. |
| `file` | string | Yes | Path of the file inside the dataset, as dataset_files gives it, e.g. olist_orders_dataset.csv. |
| `page` | number | No | Page of a table's columns, 50 each, from 1. The rows are the same on every page. |
| `url` | string | No | Address of the dataset, e.g. https://www.kaggle.com/datasets/uciml/iris. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    {
      "description": "unique identifier of the order.",
      "name": "order_id",
      "type": "uuid"
    }
  ],
  "dataset": "olistbr/brazilian-ecommerce",
  "file": "olist_orders_dataset.csv",
  "image_url": null,
  "kind": "table",
  "next_page": null,
  "observed_at_ms": 1798478164075,
  "page": 1,
  "rows": [
    [
      "e481f51cbdc54678b7cc49136f2d6af7"
    ]
  ],
  "text": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `kind` | The format type detected for the preview, such as table, text, or image. |
| `columns[].name` | The name of the column in tabular data. |
| `columns[].type` | The inferred data type of the column, such as uuid, or null if unspecified. |
| `columns[].description` | The author-provided explanation of the column's contents, or null if none was provided. |
| `page` | The 1-based page number for the set of columns returned. |
| `next_page` | The integer for the next page of columns, or null if all columns are displayed. |
| `image_url` | Direct URL to the image file if the previewed item is an image, otherwise null. |
| `text` | The text preview contents for non-tabular text files, otherwise null. |
| `observed_at_ms` | Timestamp of when the preview was retrieved, in milliseconds since the Unix epoch. |

### Notes

- File paths can be discovered using [kaggle/dataset-files](dataset-files.md).
- Identify the dataset using either the dataset parameter formatted as owner/slug (for example, olistbr/brazilian-ecommerce) or the full url.
- Table previews paginate columns at 50 columns per page via the page parameter, while the sample rows remain identical across column pages.
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/dataset-preview.json`](../../../catalog/models/kaggle/dataset-preview.json) · Store page: https://www.sandbase.ai/model/kaggle/dataset-preview
