# Korean National Open Data Portal Dataset Metadata API: pricing, parameters and code examples

`data-go-kr/get-dataset` · data API · Korean National Open Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/korean-national-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-go-kr%2Fget-dataset#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching complete metadata for a Korean open dataset including description, provider, contact department/phone, license, encoding format, change cycle, category, and dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-go-kr%2Fget-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-go-kr%2Fget-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-go-kr/get-dataset", "dataset_id": "15043647"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-go-kr/get-dataset', {'dataset_id': '15043647'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-go-kr/get-dataset", {
  "dataset_id": "15043647"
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
	result, err := c.Run(ctx, "data-go-kr/get-dataset", sandbase.Params{
		"dataset_id": "15043647",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-go-kr/get-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full data.go.kr dataset URL (e.g. https://www.data.go.kr/data/15043647/fileData.do).  |
| `kind` | string |  | Dataset kind when using dataset_id (default fileData).  |
| `dataset_id` | string |  | Numeric data.go.kr dataset ID (e.g. 15043647).  |

## Details

This API retrieves comprehensive metadata for individual datasets hosted on the South Korean open data portal (data.go.kr). It returns descriptive details, publisher contacts, update cycles, file formats, and licensing rules. Queries require either a numeric dataset identifier or the full dataset portal URL.

### Use cases

- Checking licensing terms and usage rights before integrating public data into commercial applications.
- Monitoring dataset modification dates to trigger automated data refresh workflows.
- Retrieving the responsible government department and contact phone number for data quality inquiries.
- Verifying file formats and encoding types to prepare parsing pipelines for incoming files.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-go-kr/get-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "15043647"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | No | Numeric data.go.kr dataset ID (e.g. 15043647). |
| `kind` | string | No | Dataset kind when using dataset_id (default fileData). |
| `url` | string | No | Full data.go.kr dataset URL (e.g. https://www.data.go.kr/data/15043647/fileData.do). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternate_name": "기상청_지상(방재,AWS)기상관측자료_20200107",
  "category": "과학기술 - 과학기술연구",
  "contact_department": "국가기후데이터센터",
  "contact_phone": "+82-42-481-7480",
  "dataset_id": "15043647",
  "date_created": "2020-01-07",
  "date_modified": "2025-11-17",
  "date_published": "2020-01-07",
  "description": "방재기상관측은 태풍·홍수·가뭄 등 기상현상에 따른 자연재해를 막기 위해 실시하는 지상관측입니다. 관측 공백 해소 및 국지적인 기상 현상을 파악하기 위하여 전국 500여개 지점에 자동기상관측장비(AWS, Automatic Weather System)를 설치하여 자동으로 관측합니다. ...",
  "encoding_format": "CSV",
  "in_language": "ko",
  "is_accessible_for_free": true,
  "keywords": [
    "날씨"
  ],
  "license_name": "제3자 권리 포함 : 저작권 표시, 공공저작물 : 출처표시 (제 1유형)",
  "license_url": "https://www.kogl.or.kr/info/licenseType1.do",
  "name": "기상청_기상청_지상(방재.AWS)기상관측자료",
  "provider_name": "기상청",
  "source_url": "https://www.data.go.kr/data/15043647/fileData.do",
  "update_cycle": "수시 (1회성 데이터)",
  "url": "https://www.data.go.kr/data/15043647/fileData.do"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The unique numeric identifier assigned to the dataset on data.go.kr. |
| `name` | The official title of the dataset. |
| `description` | Full text summary explaining the dataset content, collection methodology, and context. |
| `provider_name` | The government agency, ministry, or public body responsible for providing the data. |
| `encoding_format` | The file type or data encoding format, such as CSV. |
| `date_modified` | The date the dataset record was last updated, formatted as YYYY-MM-DD. |
| `license_name` | The formal name and type of license governing use and attribution. |
| `keywords[]` | Topic keywords and tags categorizing the dataset. |
| `update_cycle` | The update frequency schedule specified by the managing agency. |
| `contact_phone` | The direct telephone contact number for the department managing the data. |

### Notes

- You can query by providing either `dataset_id` (optionally specifying `kind`, which defaults to `fileData`) or the full portal `url`.
- Date fields such as `date_created`, `date_published`, and `date_modified` follow the ISO YYYY-MM-DD format.
- To look up valid dataset IDs or explore available datasets by keyword, use [data-go-kr/search-datasets](search-datasets.md).
- Data comes from Korean National Open Data Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-go-kr/get-dataset.json`](../../../catalog/models/data-go-kr/get-dataset.json) · Store page: https://www.sandbase.ai/model/data-go-kr/get-dataset
