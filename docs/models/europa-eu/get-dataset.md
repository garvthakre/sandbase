# European Union Official Portal Dataset Details API: pricing, parameters and code examples

`europa-eu/get-dataset` · data API · European Union Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-union-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=europa-eu%2Fget-dataset#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting distribution formats and access URLs for an EU open dataset discovered via search_datasets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Fget-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Fget-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "europa-eu/get-dataset", "dataset_id": "p24323"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('europa-eu/get-dataset', {'dataset_id': 'p24323'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("europa-eu/get-dataset", {
  "dataset_id": "p24323"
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
	result, err := c.Run(ctx, "europa-eu/get-dataset", sandbase.Params{
		"dataset_id": "p24323",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/europa-eu/get-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset_id` | string | yes | Dataset ID from search_datasets (e.g. p24323).  |

## Details

This API retrieves full metadata, source catalog details, and direct file distribution links for a dataset on the data.europa.eu portal. It requires a single parameter, dataset_id, which uniquely identifies the target dataset.

### Use cases

- Retrieving direct download URLs and file formats such as XML, ZIP, or PDF for an open dataset.
- Displaying complete dataset descriptions, titles, and publisher attributions in an internal data catalog.
- Checking the last modified timestamp to determine if a local copy of the dataset needs to be updated.
- Finding the originating country code and national catalog identifier for an EU public record.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/europa-eu/get-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "p24323"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | Dataset ID from search_datasets (e.g. p24323). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_id": "dati-gov-it",
  "country": "it",
  "description": "Decision published by AGCM",
  "distributions": [
    {
      "access_url": "https://dati.agcm.it/dataset/195d31fd-d767-432b-904a-f699bb8990ad/resource/ee994c7e-3386-467f-a6e6-175d1dc1985b/download/p24323.xml",
      "format": "XML",
      "title": "P24323.xml"
    }
  ],
  "distributions_count": 3,
  "id": "p24323",
  "modified": "2026-11-13T00:00:00",
  "portal_url": "https://data.europa.eu/data/datasets/p24323",
  "publisher": "AGCM",
  "source_url": "https://data.europa.eu/api/hub/search/datasets/p24323",
  "title": "C11906 - ENERGY GROUP-COOP ESTENSE/ENERGY ESTENSE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique identifier of the dataset on the data.europa.eu portal. |
| `title` | Official title or name of the dataset. |
| `description` | Textual overview detailing the scope and contents of the dataset. |
| `country` | Two-letter country code representing the dataset's country of origin. |
| `publisher` | Name of the government agency, institution, or organization that released the data. |
| `modified` | ISO 8601 date-time string indicating when the dataset was last updated. |
| `distributions[]` | List of available file distributions and download endpoints for the dataset. |
| `distributions[].access_url` | Direct URL used to download or access the specific file distribution. |
| `distributions[].format` | File or serialization format of the resource, such as XML, ZIP, or PDF. |
| `distributions_count` | Total count of distribution files available for the dataset. |

### Notes

- Use the dataset identifier returned by [europa-eu/search-datasets](search-datasets.md) as the dataset_id input.
- All available distribution files are returned in the distributions array without pagination.
- Dates such as modified use standard ISO 8601 date-time formatting.
- Data comes from European Union Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/europa-eu/get-dataset.json`](../../../catalog/models/europa-eu/get-dataset.json) · Store page: https://www.sandbase.ai/model/europa-eu/get-dataset
