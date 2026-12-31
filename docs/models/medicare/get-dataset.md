# CMS Medicare Provider Data Dataset Metadata API: pricing, parameters and code examples

`medicare/get-dataset` · data API · CMS Medicare Provider Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-medicare-provider-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=medicare%2Fget-dataset#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get metadata, publication timelines, direct CSV download links, and data dictionary references for a CMS dataset by providing its dataset ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=medicare%2Fget-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=medicare%2Fget-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "medicare/get-dataset", "dataset_id": "xubh-q36u"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('medicare/get-dataset', {'dataset_id': 'xubh-q36u'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("medicare/get-dataset", {
  "dataset_id": "xubh-q36u"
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
	result, err := c.Run(ctx, "medicare/get-dataset", sandbase.Params{
		"dataset_id": "xubh-q36u",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/medicare/get-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset_id` | string | yes | CMS Provider Data dataset identifier (e.g. xubh-q36u). Pattern: ^[a-z0-9-]+$.  |

## Details

This API retrieves metadata, publication timelines, and direct file download URLs for a specific CMS Medicare Provider Data dataset. It requires a `dataset_id` parameter matching the CMS dataset identifier. The returned payload includes dataset descriptions, keywords, direct CSV download links, and data dictionary references.

### Use cases

- Retrieve direct CSV download URLs for automated ingestion pipelines of Medicare provider data.
- Inspect the last modified date to check if a local data store is out of date.
- Fetch data dictionary links to programmatically verify column definitions and schemas.
- Obtain datastore query endpoints to query tabular rows using medicare/query-rows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/medicare/get-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "xubh-q36u"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | CMS Provider Data dataset identifier (e.g. xubh-q36u). Pattern: ^[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.cms.gov/provider-data/api/1/datastore/query/xubh-q36u/0",
  "dataset_id": "xubh-q36u",
  "description": "A list of all hospitals that have been registered with Medicare. The list includes addresses, phone numbers, hospital type, and overall hospital rating.",
  "distributions": [
    {
      "data_dictionary_url": "https://data.cms.gov/provider-data/sites/default/files/data_dictionaries/hospital/HOSPITAL_Data_Dictionary.pdf",
      "download_url": "https://data.cms.gov/provider-data/sites/default/files/resources/d3bf87c5505155f549d603688414f3c6_1793059553/Hospital_General_Information_2.csv",
      "media_type": "text/csv"
    }
  ],
  "issued": "2025-01-08",
  "keywords": [
    "General Information"
  ],
  "landing_page": "https://data.cms.gov/provider-data/dataset/xubh-q36u",
  "modified": "2026-10-26",
  "next_update_date": null,
  "publisher": "Centers for Medicare & Medicaid Services (CMS)",
  "released": "2026-11-12",
  "source_url": "https://data.cms.gov/provider-data/api/1/metastore/schemas/dataset/items/xubh-q36u",
  "themes": [
    "Hospitals"
  ],
  "title": "Hospital General Information"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_id` | The unique identifier of the CMS dataset. |
| `title` | The official title of the dataset. |
| `description` | A summary explaining the contents and scope of the dataset. |
| `api_url` | The endpoint URL used to query rows directly from this dataset. |
| `distributions[].download_url` | The direct URL to download the raw data file, typically a CSV. |
| `distributions[].data_dictionary_url` | The URL to the data dictionary document explaining the fields in the dataset. |
| `distributions[].media_type` | The MIME type of the download file, such as text/csv. |
| `modified` | The date when the dataset was last updated, formatted as YYYY-MM-DD. |
| `next_update_date` | The scheduled date for the next dataset update, or null if unspecified. |

### Notes

- The dataset_id must match the pattern ^[a-z0-9-]+$, such as xubh-q36u.
- If you do not have a dataset ID, locate it using [medicare/search-datasets](search-datasets.md).
- To extract rows from the dataset rather than downloading the full CSV, use [medicare/query-rows](query-rows.md).
- Data comes from CMS Medicare Provider Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/medicare/get-dataset.json`](../../../catalog/models/medicare/get-dataset.json) · Store page: https://www.sandbase.ai/model/medicare/get-dataset
