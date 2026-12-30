# Zenodo Record API: pricing, parameters and code examples

`zenodo/record` · data API · Zenodo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zenodo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zenodo%2Frecord#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a Zenodo record a user linked or cited (zenodo.org/records/123, 10.5281/zenodo.123): who made it, how to cite it, its licence, and which files to download.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zenodo%2Frecord#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zenodo%2Frecord#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zenodo/record", "id": "10470033"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zenodo/record', {'id': '10470033'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zenodo/record", {
  "id": "10470033"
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
	result, err := c.Run(ctx, "zenodo/record", sandbase.Params{
		"id": "10470033",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zenodo/record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Zenodo record id (e.g. 10470033; a concept id resolves to the latest version) or a DOI.  |
| `doi` | string |  | A DOI such as 10.5281/zenodo.10470033 or https://doi.org/...; non-Zenodo DOIs are looked up by search.  |
| `url` | string |  | A zenodo.org/records/<id>, zenodo.org/record/<id>, zenodo.org/doi/<doi> or doi.org URL, used when id and doi are absent.  |

## Details

This API retrieves detailed metadata and file download links for a specific Zenodo record. It accepts a Zenodo record identifier, a concept ID, a DOI, or a direct Zenodo URL. Concept identifiers and concept DOIs automatically resolve to the latest version of the record.

### Use cases

- Look up attribution details, authors, and citation DOIs for research software or datasets.
- Retrieve direct file download URLs and MD5 checksums for automated asset ingestion.
- Verify licensing terms, access rights, and embargo statuses before processing published data.
- Inspect download and view metrics for a specific release versus all combined versions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zenodo/record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "10470033"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | No | A DOI such as 10.5281/zenodo.10470033 or https://doi.org/...; non-Zenodo DOIs are looked up by search. |
| `id` | string | No | Zenodo record id (e.g. 10470033; a concept id resolves to the latest version) or a DOI. |
| `url` | string | No | A zenodo.org/records/<id>, zenodo.org/record/<id>, zenodo.org/doi/<doi> or doi.org URL, used when id and doi are absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access_right": "open",
  "api_url": "https://zenodo.org/api/records/10470033",
  "attribution": "Metadata from Zenodo (zenodo.org, operated by CERN), CC0 except email addresses. Files carry each record's own licence; cite the record's DOI.",
  "communities": [
    "inspire"
  ],
  "concept_doi": "10.5281/zenodo.1169739",
  "concept_id": "1169739",
  "contributors": [],
  "created_at": "2024-01-08T12:42:44Z",
  "creators": [
    {
      "affiliation": "Technical University of Munich",
      "name": "Lukas Heinrich",
      "orcid": "0000-0002-4048-7584"
    }
  ],
  "description": "pure-Python HistFactory implementation with tensors and autodiff",
  "doi": "10.5281/zenodo.10470033",
  "doi_url": "https://doi.org/10.5281/zenodo.10470033",
  "embargo_date": null,
  "file_count": 1,
  "files": [
    {
      "checksum": "md5:783e9b2a4d956447c165835612595b5d",
      "download_url": "https://zenodo.org/api/records/10470033/files/scikit-hep/pyhf-v0.7.6.zip/content",
      "key": "scikit-hep/pyhf-v0.7.6.zip",
      "size_bytes": 7855707
    }
  ],
  "id": 10470033,
  "is_latest_version": false,
  "keywords": [
    "physics"
  ],
  "language": null,
  "license": "apache2.0",
  "observed_at_ms": 1798442333647,
  "publication_date": "2024-01-08",
  "record_url": "https://zenodo.org/records/10470033",
  "related_identifiers": [
    {
      "identifier": "https://github.com/scikit-hep/pyhf/tree/v0.7.6",
      "relation": "isSupplementTo",
      "resource_type": null,
      "scheme": "url"
    }
  ],
  "resource_type": {
    "subtype": null,
    "title": "Software",
    "type": "software"
  },
  "source_url": "https://zenodo.org/api/records/10470033",
  "stats": {
    "downloads": 1407,
    "unique_downloads": 1374,
    "unique_views": 18786,
    "version_downloads": 236,
    "version_unique_downloads": 234,
    "version_unique_views": 2660,
    "version_views": 2787,
    "views": 19474
  },
  "title": "scikit-hep/pyhf: v0.7.6",
  "total_size_bytes": 7855707,
  "updated_at": "2024-01-08T12:42:44Z",
  "version": "v0.7.6",
  "version_index": 38
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the specific Zenodo record. |
| `doi` | The digital object identifier assigned directly to this specific version of the record. |
| `concept_doi` | The shared DOI representing all versions under this concept, resolving to the newest release. |
| `creators[]` | List of creators, including their full name, affiliation, and ORCID identifier if provided. |
| `publication_date` | The publication date of the record in YYYY-MM-DD format. |
| `access_right` | Access level of the record, such as open or restricted. |
| `license` | The software or data license identifier applied to the record. |
| `files[].download_url` | The direct URL to download the record file. |
| `files[].size_bytes` | The file size in bytes. |
| `stats` | Total view and download counts broken down by this specific release versus all versions. |

### Notes

- Input lookup supports numeric IDs, full DOIs, or Zenodo URLs passed via the `id`, `doi`, or `url` parameters.
- Supplying a concept ID or concept DOI returns metadata for the latest available version.
- To browse across multiple records or find version histories, use [zenodo/search-records](search-records.md) or [zenodo/record-versions](record-versions.md).
- Data comes from Zenodo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zenodo/record.json`](../../../catalog/models/zenodo/record.json) · Store page: https://www.sandbase.ai/model/zenodo/record
