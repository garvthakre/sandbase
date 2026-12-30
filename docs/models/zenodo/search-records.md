# Zenodo Search Records API: pricing, parameters and code examples

`zenodo/search-records` · data API · Zenodo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zenodo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zenodo%2Fsearch-records#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find datasets, software releases, preprints or posters on Zenodo: "COVID-19 datasets published in 2024", "software in the inspire community", "most downloaded climate model outputs".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zenodo%2Fsearch-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zenodo%2Fsearch-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zenodo/search-records"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zenodo/search-records', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zenodo/search-records", {});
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
	result, err := c.Run(ctx, "zenodo/search-records", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zenodo/search-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A zenodo.org/search?q=..., zenodo.org/communities/<slug>/records or zenodo.org/api/records?q=... URL; its q, resource type facet, sort, page and size fill anything not given.  |
| `sort` | string |  | Default bestmatch with a query, newest without. newest/oldest order by deposit date; mostrecent is an alias for newest.  |
| `type` | string |  | Resource type.  |
| `limit` | number |  | Results per page; default 10. Anonymous access allows at most 25.  |
| `query` | string |  | Words or Elasticsearch query syntax, e.g. pyhf, or title:"ocean temperature" AND keywords:argo.  |
| `subtype` | string |  | Resource subtype, e.g. preprint, article, conferencepaper, thesis, report (publication) or figure, photo (image). Pattern: ^[A-Za-z0-9_-]+$.  |
| `community` | string |  | Community id (slug), e.g. inspire, zenodo, biosyslit. An unknown community returns no results. Pattern: ^[A-Za-z0-9_-]+$.  |
| `access_right` | string |  | Keep only records with this access right.  |
| `all_versions` | boolean |  | true returns every version as its own result; default false returns the latest version of each record.  |
| `continuation` | string |  | Cursor from a previous call.  |
| `published_to` | string |  | Latest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Earliest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches Zenodo records using keywords, Elasticsearch query syntax, or full Zenodo search URLs. It returns matched records with metadata including DOIs, creators, publication dates, licenses, and download statistics. All input parameters are optional, with sorting defaulting to best match for text queries and newest for unbounded searches.

### Use cases

- Find open-access COVID-19 datasets published within a specific date range.
- Retrieve software packages and repositories deposited in the inspire community.
- Search for preprints and journal articles authored by specific researchers using their names or ORCID identifiers.
- List the most downloaded climate model outputs across Zenodo.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zenodo/search-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `access_right` | string | No | Keep only records with this access right. |
| `all_versions` | boolean | No | true returns every version as its own result; default false returns the latest version of each record. |
| `community` | string | No | Community id (slug), e.g. inspire, zenodo, biosyslit. An unknown community returns no results. Pattern: ^[A-Za-z0-9_-]+$. |
| `continuation` | string | No | Cursor from a previous call. |
| `limit` | number | No | Results per page; default 10. Anonymous access allows at most 25. |
| `published_from` | string | No | Earliest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Words or Elasticsearch query syntax, e.g. pyhf, or title:"ocean temperature" AND keywords:argo. |
| `sort` | string | No | Default bestmatch with a query, newest without. newest/oldest order by deposit date; mostrecent is an alias for newest. |
| `subtype` | string | No | Resource subtype, e.g. preprint, article, conferencepaper, thesis, report (publication) or figure, photo (image). Pattern: ^[A-Za-z0-9_-]+$. |
| `type` | string | No | Resource type. |
| `url` | string | No | A zenodo.org/search?q=..., zenodo.org/communities/<slug>/records or zenodo.org/api/records?q=... URL; its q, resource type facet, sort, page and size fill anything not given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Metadata from Zenodo (zenodo.org, operated by CERN), CC0 except email addresses. Files carry each record's own licence; cite the record's DOI.",
  "count": 10,
  "filters": {
    "access_right": null,
    "all_versions": false,
    "community": null,
    "published_from": null,
    "published_to": null,
    "sort": "newest",
    "subtype": null,
    "type": null
  },
  "observed_at_ms": 1798437328488,
  "page": 1,
  "page_size": 10,
  "query": null,
  "results": [
    {
      "access_right": "open",
      "communities": [],
      "concept_doi": "10.5281/zenodo.25706819",
      "concept_id": "25706819",
      "created_at": "2026-12-28T05:55:18Z",
      "creators": [
        {
          "affiliation": null,
          "name": "Davis, Joshua W",
          "orcid": "0009-0001-5394-0886"
        }
      ],
      "description_excerpt": "A paper of 26 pages with seven drawings, the list of its claims, and an archive with the programs, the sealed guesses and the logs. Preprint, version 1. Not ...",
      "doi": "10.5281/zenodo.25706820",
      "file_count": 3,
      "id": 25706820,
      "keywords": [
        "fireballs"
      ],
      "license": "cc-by-4.0",
      "publication_date": "2026-12-28",
      "record_url": "https://zenodo.org/records/25706820",
      "resource_type": {
        "subtype": "preprint",
        "title": "Preprint",
        "type": "publication"
      },
      "stats": {
        "downloads": 0,
        "unique_downloads": 0,
        "unique_views": 0,
        "version_downloads": 0,
        "version_unique_downloads": 0,
        "version_unique_views": 0,
        "version_views": 0,
        "views": 0
      },
      "title": "Fireballs that fly upward: what one wrong sign shows and what it hides in the public fireball table",
      "total_size_bytes": 2255775,
      "version": null
    }
  ],
  "source_url": "https://zenodo.org/api/records?sort=newest&size=10&page=1",
  "total": 8217266
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of records matching the search query and filters. |
| `results[].id` | Unique integer identifier for the specific record version. |
| `results[].doi` | Digital Object Identifier assigned to this specific record version. |
| `results[].concept_doi` | Shared Digital Object Identifier representing all versions of this record. |
| `results[].creators[].name` | Full name of the creator or author in Lastname, Firstname format. |
| `results[].creators[].orcid` | Creator's 16-character ORCID identifier, or null if unprovided. |
| `results[].resource_type.type` | Broad category of the resource, such as publication, dataset, or software. |
| `results[].publication_date` | Date the record was published, formatted as YYYY-MM-DD. |
| `results[].stats.downloads` | Total count of file downloads recorded for this specific version. |
| `results[].total_size_bytes` | Cumulative file size of all files in the record in bytes. |

### Notes

- Results are paginated up to 25 items per request using the limit and continuation parameters, with deep pagination supported up to 10,000 records.
- Date filter parameters published_from and published_to require inclusive dates formatted as YYYY-MM-DD.
- To retrieve full metadata and file download URLs for a single record, use [zenodo/record](record.md).
- To inspect all historical releases and version lineages for a record, use [zenodo/record-versions](record-versions.md).
- Data comes from Zenodo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zenodo/search-records.json`](../../../catalog/models/zenodo/search-records.json) · Store page: https://www.sandbase.ai/model/zenodo/search-records
