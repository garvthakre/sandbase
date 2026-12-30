# data.gov.au open data catalogue Get Dataset API: pricing, parameters and code examples

`data-gov-au/get-dataset` · data API · data.gov.au open data catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-gov-au-open-data-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-gov-au%2Fget-dataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_datasets, to read a dataset fully and pick a resource id for get_resource or query_datastore.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-gov-au%2Fget-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-gov-au%2Fget-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-gov-au/get-dataset", "id": "nsw-population-projection"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-gov-au/get-dataset', {'id': 'nsw-population-projection'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-gov-au/get-dataset", {
  "id": "nsw-population-projection"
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
	result, err := c.Run(ctx, "data-gov-au/get-dataset", sandbase.Params{
		"id": "nsw-population-projection",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-gov-au/get-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Dataset id (UUID) or slug (e.g. `nsw-population-projection`), or a data.gov.au dataset URL (`https://data.gov.au/data/dataset/<slug>`).  |

## Details

One dataset by id, slug or URL (CKAN package_show): title, description, organisation, licence, spatial and temporal coverage, tags, groups, extras, harvest provenance and every resource with its id, format, URL and `datastore_active` flag. Unknown ids are not_found.

### When to use

After search_datasets, to read a dataset fully and pick a resource id for get_resource or query_datastore.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-gov-au/get-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "nsw-population-projection"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Dataset id (UUID) or slug (e.g. `nsw-population-projection`), or a data.gov.au dataset URL (`https://data.gov.au/data/dataset/<slug>`). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.gov.au/data/api/3/action/package_show?id=f9d4eef3-3b27-487c-a6f3-997587140fc2",
  "author": null,
  "extras": [
    {
      "key": "harvest_object_id",
      "value": "dcf73307-09d9-4c67-a3d1-75c7c9debab6"
    }
  ],
  "formats": [
    "HTML"
  ],
  "groups": [],
  "harvest_source": {
    "href": "https://data.aurin.org.au/dataset/au-govt-abs-abs-regional-population-age-sex-lga-2020-lga2020",
    "site_url": "https://data.aurin.org.au/",
    "title": "Australian Urban Research Infrastructure Network"
  },
  "id": "f9d4eef3-3b27-487c-a6f3-997587140fc2",
  "isopen": false,
  "jsonld_url": "https://data.gov.au/data/dataset/f9d4eef3-3b27-487c-a6f3-997587140fc2.jsonld",
  "language": null,
  "license_id": "CC-BY-4.0",
  "license_title": "CC-BY-4.0",
  "license_url": null,
  "metadata_created": "2025-07-31T20:43:52.193117",
  "metadata_modified": "2025-07-31T20:43:56.257205",
  "name": "au-govt-abs-abs-regional-population-age-sex-lga-2020-lga2020",
  "notes": "This dataset presents the preliminary estimates of the resident population by age and sex as at 30 June 2020. The data is aggregated to the 2020 edition of t...",
  "num_resources": 1,
  "observed_at_ms": 1791919874770,
  "organization": {
    "id": "eeef1e98-2e3a-4a15-b886-b45231339fd0",
    "name": "government-of-the-commonwealth-of-australia-australian-bureau-of-statistics-australian-urban-researc",
    "title": "Government of the Commonwealth of Australia - Australian Bureau of Statistics"
  },
  "original_name": "au-govt-abs-abs-regional-population-age-sex-lga-2020-lga2020",
  "private": false,
  "publisher_url": "https://adp.aurin.org.au/geoserver/wfs",
  "resources": [
    {
      "created": "2025-03-06T03:00:35.756564",
      "datastore_active": false,
      "description": "Download this dataset via the AURIN Download Manager",
      "format": "HTML",
      "id": "b10dc8bf-140e-4d0e-a2e0-42b979521078",
      "last_modified": null,
      "metadata_modified": "2025-07-31T20:43:56.284847",
      "mimetype": null,
      "name": "AURIN Download Manager",
      "package_id": "f9d4eef3-3b27-487c-a6f3-997587140fc2",
      "page_url": "https://data.gov.au/data/dataset/f9d4eef3-3b27-487c-a6f3-997587140fc2/resource/b10dc8bf-140e-4d0e-a2e0-42b979521078",
      "position": 0,
      "size": null,
      "url": "https://adp-access.aurin.org.au/public/download/?uri=https://adp-gatekeeper.prod.aurin-prod.cloud.edu.au/geoserver/wfs?request=GetFeature&typename=datasource...",
      "url_type": null
    }
  ],
  "spatial": "{\"type\": \"Polygon\", \"coordinates\": [[[96.82, -43.74], [168.0, -43.74], [168.0, -9.14], [96.82, -9.14], [96.82, -43.74]]]}",
  "spatial_coverage": "{\"type\": \"Polygon\", \"coordinates\": [[[96.82, -43.74], [168.0, -43.74], [168.0, -9.14], [96.82, -9.14], [96.82, -43.74]]]}",
  "state": "active",
  "tags": [
    "HUMAN SOCIETY"
  ],
  "temporal_coverage_from": "2025-03-06 03:00:35.066507",
  "temporal_coverage_to": null,
  "title": "ABS - Regional Population - Population Estimates by Age and Sex (LGA) 2020",
  "type": "dataset",
  "url": "https://data.gov.au/data/dataset/au-govt-abs-abs-regional-population-age-sex-lga-2020-lga2020",
  "version": null
}
```

### Notes

- Data comes from data.gov.au open data catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-gov-au/get-dataset.json`](../../../catalog/models/data-gov-au/get-dataset.json) · Store page: https://www.sandbase.ai/model/data-gov-au/get-dataset
