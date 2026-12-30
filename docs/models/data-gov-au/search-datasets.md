# data.gov.au open data catalogue Search Datasets API: pricing, parameters and code examples

`data-gov-au/search-datasets` · data API · data.gov.au open data catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-gov-au-open-data-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-gov-au%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find datasets and their resource ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-gov-au%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-gov-au%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-gov-au/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-gov-au/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-gov-au/search-datasets", {});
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
	result, err := c.Run(ctx, "data-gov-au/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-gov-au/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Full-text query (Solr syntax allowed: quotes, AND/OR, field:value). Omit to list everything.  |
| `fq` | string |  | Raw Solr filter query ANDed with the filters above, e.g. `res_datastore_active:true` or `metadata_modified:[2025-01-01T00:00:00Z TO *]`.  |
| `rows` | number |  | Datasets per page.  |
| `sort` | string |  | Solr sort, e.g. `metadata_modified desc`, `title_string asc`. Default `score desc, metadata_modified desc`. Pattern: ^[A-Za-z_]+ (asc\|desc)(, [A-Za-z_]+ (asc\|desc))*$.  |
| `tags` | array |  | Tags that must all be present. Case-sensitive (`Census` and `census` are different tags).  |
| `group` | string |  | Topic group slug, e.g. `business`. Pattern: ^[A-Za-z0-9_.-]+$.  |
| `cursor` | string |  | Result offset to resume from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,9}$.  |
| `ext_bbox` | string |  | Bounding box `minx,miny,maxx,maxy` (WGS84 lon/lat); keeps datasets whose spatial extent intersects it. Pattern: ^-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?$.  |
| `license_id` | string |  | Licence id, e.g. `cc-by`, `CC-BY-4.0`.  |
| `res_format` | string |  | Resource format a dataset must offer, e.g. `CSV`, `XLSX`, `WMS`.  |
| `organization` | string |  | Organisation slug, e.g. `australianbureauofstatistics` (from list_organizations or facets.organization[].name). Pattern: ^[A-Za-z0-9_.-]+$.  |

## Details

Search the data.gov.au catalogue (CKAN package_search): full-text query plus organisation, tag, format, licence, group, raw Solr `fq` and bounding-box filters, sorted and paged. Returns dataset cards with their resources (ids, formats, download URLs, `datastore_active`) and the top facet values for the query. Harvested records from state portals and AURIN are included; `harvest_source` says where a record came from.

### When to use

Start here to find datasets and their resource ids. Use `organization` with a slug from list_organizations (ABS Census tables: `government-of-the-commonwealth-of-australia-australian-bureau-of-statistics-australian-urban-researc`; ABS: `australianbureauofstatistics`). Add `fq: "res_datastore_active:true"` to keep only datasets whose rows query_datastore can read.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-gov-au/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Result offset to resume from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,9}$. |
| `ext_bbox` | string | No | Bounding box `minx,miny,maxx,maxy` (WGS84 lon/lat); keeps datasets whose spatial extent intersects it. Pattern: ^-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?$. |
| `fq` | string | No | Raw Solr filter query ANDed with the filters above, e.g. `res_datastore_active:true` or `metadata_modified:[2025-01-01T00:00:00Z TO *]`. |
| `group` | string | No | Topic group slug, e.g. `business`. Pattern: ^[A-Za-z0-9_.-]+$. |
| `license_id` | string | No | Licence id, e.g. `cc-by`, `CC-BY-4.0`. |
| `organization` | string | No | Organisation slug, e.g. `australianbureauofstatistics` (from list_organizations or facets.organization[].name). Pattern: ^[A-Za-z0-9_.-]+$. |
| `q` | string | No | Full-text query (Solr syntax allowed: quotes, AND/OR, field:value). Omit to list everything. |
| `res_format` | string | No | Resource format a dataset must offer, e.g. `CSV`, `XLSX`, `WMS`. |
| `rows` | number | No | Datasets per page. |
| `sort` | string | No | Solr sort, e.g. `metadata_modified desc`, `title_string asc`. Default `score desc, metadata_modified desc`. Pattern: ^[A-Za-z_]+ (asc/desc)(, [A-Za-z_]+ (asc/desc))*$. |
| `tags` | array<string> | No | Tags that must all be present. Case-sensitive (`Census` and `census` are different tags). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://data.gov.au/data/api/3/action/package_search?q=*%3A*&fq=organization%3A%22australianbureauofstatistics%22+AND+tags%3A%22Census%22&rows=2&start=0&sort...",
  "count": 10,
  "facets": {
    "groups": [],
    "license_id": [
      {
        "count": 10,
        "display_name": "Creative Commons Attribution 3.0 Australia",
        "name": "cc-by"
      }
    ],
    "organization": [
      {
        "count": 10,
        "display_name": "Australian Bureau of Statistics",
        "name": "australianbureauofstatistics"
      }
    ],
    "res_format": [
      {
        "count": 10,
        "display_name": "HTML",
        "name": "HTML"
      }
    ],
    "tags": [
      {
        "count": 6,
        "display_name": "Vic",
        "name": "Vic"
      }
    ]
  },
  "filters": {
    "ext_bbox": null,
    "fq": null,
    "group": null,
    "license_id": null,
    "organization": "australianbureauofstatistics",
    "res_format": null,
    "tags": [
      "Census"
    ]
  },
  "next_cursor": "2",
  "observed_at_ms": 1791919894571,
  "query": null,
  "results": [
    {
      "author": "Australian Bureau of Statistics",
      "formats": [
        "HTML"
      ],
      "groups": [],
      "harvest_source": {
        "href": "https://data.gov.au/data/dataset/population-projections-by-region-2012-2061",
        "site_url": "https://data.gov.au/data/dataset/",
        "title": "data.gov.au"
      },
      "id": "a2619d70-85fe-42d7-8092-2d5dd364fe0e",
      "language": "English",
      "license_id": "cc-by",
      "license_title": "Creative Commons Attribution 3.0 Australia",
      "license_url": "http://creativecommons.org/licenses/by/3.0/au/",
      "metadata_created": "2014-04-03T06:02:30.198129",
      "metadata_modified": "2025-07-28T00:23:02.332552",
      "name": "population-projections-by-region-2012-2061",
      "notes": "Population projections illustrate how Australia's population will change in the future as a result of certain assumptions. This dataset presents 72 scenarios...",
      "num_resources": 1,
      "organization": {
        "id": "693e2449-3c31-468b-a0ab-d27a8af64856",
        "name": "australianbureauofstatistics",
        "title": "Australian Bureau of Statistics"
      },
      "publisher_url": null,
      "resources": [
        {
          "created": "2014-04-03T06:03:19.052911",
          "datastore_active": false,
          "description": "Population projections illustrate how Australia's population will change in the future as a result of certain assumptions. This dataset presents 72 scenarios...",
          "format": "HTML",
          "id": "6a0336e7-5051-408c-83d1-e9cf21ad04f9",
          "last_modified": "2014-04-02T00:00:00",
          "metadata_modified": "2025-07-28T00:23:02.345331",
          "mimetype": null,
          "name": "Population Projections by Region, 2012-2061",
          "package_id": "a2619d70-85fe-42d7-8092-2d5dd364fe0e",
          "page_url": "https://data.gov.au/data/dataset/a2619d70-85fe-42d7-8092-2d5dd364fe0e/resource/6a0336e7-5051-408c-83d1-e9cf21ad04f9",
          "position": 0,
          "size": null,
          "url": "https://dataexplorer.abs.gov.au/vis?tm=Population%20Projections&pg=0&hc[People]=&snb=13&df[ds]=PEOPLE_TOPICS&df[id]=POP_PROJ_REGION_2012_2061&df[ag]=ABS&df[vs]=",
          "url_type": null
        }
      ],
      "spatial_coverage": "Whole of Australia",
      "tags": [
        "Age"
      ],
      "temporal_coverage_from": "2014-04-03 06:02:30",
      "temporal_coverage_to": null,
      "title": "Population Projections by Region, 2012-2061",
      "url": "https://data.gov.au/data/dataset/population-projections-by-region-2012-2061"
    }
  ],
  "returned": 2,
  "rows": 2,
  "sort": "metadata_created asc",
  "start": 0
}
```

### Notes

- Data comes from data.gov.au open data catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-gov-au/search-datasets.json`](../../../catalog/models/data-gov-au/search-datasets.json) · Store page: https://www.sandbase.ai/model/data-gov-au/search-datasets
