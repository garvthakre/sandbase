# Korean National Open Data Portal Search Datasets API: pricing, parameters and code examples

`data-go-kr/search-datasets` · data API · Korean National Open Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/korean-national-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-go-kr%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Korean government open datasets, CSV/JSON files, and Open APIs by Korean or English keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-go-kr%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-go-kr%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-go-kr/search-datasets", "query": "weather"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-go-kr/search-datasets', {'query': 'weather'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-go-kr/search-datasets", {
  "query": "weather"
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
	result, err := c.Run(ctx, "data-go-kr/search-datasets", sandbase.Params{
		"query": "weather",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-go-kr/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | One-based page number (default 1).  |
| `limit` | number |  | Maximum datasets to return (default 10, max 30).  |
| `query` | string | yes | Search keyword in Korean or English (e.g. weather, 기상청, 교통).  |
| `data_type` | string |  | Dataset type filter (default TOTAL).  |

## Details

This API searches open datasets hosted on the Korean National Open Data Portal (data.go.kr). It requires a search keyword in English or Korean and accepts optional filters for dataset category, pagination page, and page size. It returns an array of matching datasets containing identifiers, publishers, formats, engagement counts, and web URLs.

### Use cases

- Discovering downloadable CSV or JSON files published by South Korean government agencies.
- Locating Open API endpoints provided by public institutions such as the Korea Meteorological Administration.
- Auditing public dataset popularity using download and view metrics.
- Retrieving dataset IDs to query downstream endpoints for deep metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-go-kr/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "weather"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `data_type` | string | No | Dataset type filter (default TOTAL). |
| `limit` | number | No | Maximum datasets to return (default 10, max 30). |
| `page` | number | No | One-based page number (default 1). |
| `query` | string | Yes | Search keyword in Korean or English (e.g. weather, 기상청, 교통). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data_type": "TOTAL",
  "item_count": 10,
  "items": [
    {
      "badges": [
        "과학기술"
      ],
      "dataset_id": "15043647",
      "downloads": 4228,
      "formats": [
        "CSV"
      ],
      "keywords": [
        "날씨"
      ],
      "kind": "fileData",
      "provider": "기상청",
      "summary": "관측 공백 해소 및 국지적인 기상 현상을 파악하기 위하여 전국 500여개 지점에 자동기상관측장비(AWS, Automatic Weather System)를 설치하여 자동으로 관측합니다",
      "title": "기상청_기상청_지상(방재.AWS)기상관측자료",
      "updated_at": "2025-11-17",
      "url": "https://www.data.go.kr/data/15043647/fileData.do",
      "views": 49005
    }
  ],
  "page": 1,
  "query": "weather",
  "source_url": "https://www.data.go.kr/tcs/dss/selectDataSetList.do?dType=TOTAL&keyword=weather&currentPage=1&perPage=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of dataset items returned in the current response page. |
| `items[].dataset_id` | Unique numeric identifier for the dataset on the portal. |
| `items[].title` | Official title of the dataset. |
| `items[].provider` | Name of the government organization or ministry that publishes the data. |
| `items[].kind` | Resource classification type, such as fileData or api. |
| `items[].formats[]` | File or payload format available for download, such as CSV. |
| `items[].downloads` | Total count of downloads recorded for this dataset. |
| `items[].views` | Total page view count for the dataset listing. |
| `items[].updated_at` | Last modification date of the dataset in YYYY-MM-DD format. |
| `items[].url` | Direct URL to the dataset page on data.go.kr. |

### Notes

- The `limit` parameter defaults to 10 and cannot exceed 30.
- Pagination uses 1-based indexing via the `page` parameter.
- The `data_type` filter accepts TOTAL, FILE, API, or STD.
- Pass `items[].dataset_id` to [data-go-kr/get-dataset](get-dataset.md) to retrieve full metadata and specifications for an individual dataset.
- Data comes from Korean National Open Data Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-go-kr/search-datasets.json`](../../../catalog/models/data-go-kr/search-datasets.json) · Store page: https://www.sandbase.ai/model/data-go-kr/search-datasets
