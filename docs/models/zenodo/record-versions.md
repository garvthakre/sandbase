# Zenodo Record Versions API: pricing, parameters and code examples

`zenodo/record-versions` · data API · Zenodo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zenodo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zenodo%2Frecord-versions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See the release history of a dataset or software deposit, find the latest version of a cited record, or pick the version matching a paper.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zenodo%2Frecord-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zenodo%2Frecord-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zenodo/record-versions", "id": "10470033"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zenodo/record-versions', {'id': '10470033'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zenodo/record-versions", {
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
	result, err := c.Run(ctx, "zenodo/record-versions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/zenodo/record-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Zenodo record id (e.g. 10470033; a concept id resolves to the latest version) or a DOI.  |
| `doi` | string |  | A DOI such as 10.5281/zenodo.10470033 or https://doi.org/...; non-Zenodo DOIs are looked up by search.  |
| `url` | string |  | A zenodo.org/records/<id>, zenodo.org/record/<id>, zenodo.org/doi/<doi> or doi.org URL, used when id and doi are absent.  |
| `limit` | number |  | Versions per page; default 25.  |
| `continuation` | string |  | Cursor from a previous call.  |

## Details

This API retrieves the version history for any Zenodo record, ordered from newest to oldest. It accepts a specific record ID, concept ID, DOI, or Zenodo URL to locate the complete deposit lineage. Each entry provides version identifiers, DOIs, release labels, publication dates, and access permissions.

### Use cases

- Find the latest release of a cited software package or dataset using an older version's DOI.
- Inspect the full chronological changelog and publication dates across all versions of a deposit.
- Locate the exact version of data or code corresponding to a specific academic paper citation.
- Verify whether a specific Zenodo record version is currently marked as the most recent release.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zenodo/record-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "10470033"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous call. |
| `doi` | string | No | A DOI such as 10.5281/zenodo.10470033 or https://doi.org/...; non-Zenodo DOIs are looked up by search. |
| `id` | string | No | Zenodo record id (e.g. 10470033; a concept id resolves to the latest version) or a DOI. |
| `limit` | number | No | Versions per page; default 25. |
| `url` | string | No | A zenodo.org/records/<id>, zenodo.org/record/<id>, zenodo.org/doi/<doi> or doi.org URL, used when id and doi are absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Metadata from Zenodo (zenodo.org, operated by CERN), CC0 except email addresses. Files carry each record's own licence; cite the record's DOI.",
  "concept_doi": "10.5281/zenodo.1169739",
  "concept_id": "1169739",
  "count": 25,
  "observed_at_ms": 1798442331420,
  "page": 1,
  "page_size": 25,
  "record_id": 10470033,
  "source_url": "https://zenodo.org/api/records/10470033/versions?sort=version&size=25&page=1",
  "total": 40,
  "versions": [
    {
      "access_right": "open",
      "created_at": "2026-11-15T08:06:38Z",
      "doi": "10.5281/zenodo.24242035",
      "file_count": 1,
      "id": 24242035,
      "is_latest_version": true,
      "publication_date": "2026-11-15",
      "record_url": "https://zenodo.org/records/24242035",
      "title": "scikit-hep/pyhf: v0.8.0",
      "version": "v0.8.0",
      "version_index": 39
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `concept_id` | The overarching Zenodo concept identifier that links all versions of this record together. |
| `concept_doi` | The concept DOI that resolves to the latest version of the deposit. |
| `total` | The total number of versions published across the entire record history. |
| `versions[].id` | The unique integer ID for this specific version of the record. |
| `versions[].doi` | The digital object identifier assigned specifically to this version. |
| `versions[].version` | The version label or tag assigned to the deposit, such as 'v0.8.0'. |
| `versions[].version_index` | The zero-based sequential position of this version within the full deposit history. |
| `versions[].is_latest_version` | A boolean indicating whether this entry is the most recent release in the concept group. |
| `versions[].publication_date` | The calendar date when this version was published, formatted as YYYY-MM-DD. |
| `versions[].access_right` | The access level configured for the record files, such as 'open'. |

### Notes

- You can identify the record using `id`, `doi`, or `url`; if providing a concept ID, it automatically resolves to the latest version and returns the history.
- Results are paginated up to 25 items per page by default, controllable with the `limit` parameter and navigable using `continuation` cursors.
- To retrieve individual record metadata and file links for a specific version ID found here, call [zenodo/record](record.md).
- Data comes from Zenodo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zenodo/record-versions.json`](../../../catalog/models/zenodo/record-versions.json) · Store page: https://www.sandbase.ai/model/zenodo/record-versions
