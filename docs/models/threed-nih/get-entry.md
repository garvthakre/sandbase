# NIH 3D Entry Details API: pricing, parameters and code examples

`threed-nih/get-entry` · data API · NIH 3D · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-3d.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threed-nih%2Fget-entry#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read files, formats, polygon counts, download links and licence of an entry found with search or pasted as a 3d.nih.gov/entries/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threed-nih%2Fget-entry#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threed-nih%2Fget-entry#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threed-nih/get-entry", "id": "3DPX-021281"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threed-nih/get-entry', {'id': '3DPX-021281'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threed-nih/get-entry", {
  "id": "3DPX-021281"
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
	result, err := c.Run(ctx, "threed-nih/get-entry", sandbase.Params{
		"id": "3DPX-021281",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threed-nih/get-entry` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Entry id, e.g. 3DPX-021281 or 21281. Give this or url. Pattern: ^(3[Dd][Pp][Xx]-)?[0-9]{1,6}$.  |
| `url` | string |  | Entry page URL, e.g. https://3d.nih.gov/entries/3DPX-021281. Give this or id.  |

## Details

This API retrieves detailed metadata and file download links for a single NIH 3D model entry. Requests accept either an entry identifier (such as 3DPX-021281) or a full entry page URL. It returns licensing information, taxonomy, provenance identifiers, mesh diagnostics, and public URLs for all input and generated 3D files.

### Use cases

- Retrieve direct download links for 3D file formats like STL, 3MF, and WRL for local rendering or 3D printing.
- Inspect mesh topology metrics, such as vertex counts, polygon counts, and watertight status, prior to model slicing.
- Verify licensing terms and commercial use permissions before redistributing model files.
- Link anatomical or macromolecular models to external biological databases using associated PDB or UniProt identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threed-nih/get-entry" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "3DPX-021281"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Entry id, e.g. 3DPX-021281 or 21281. Give this or url. Pattern: ^(3[Dd][Pp][Xx]-)?[0-9]{1,6}$. |
| `url` | string | No | Entry page URL, e.g. https://3d.nih.gov/entries/3DPX-021281. Give this or id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "athlete arrhythmia",
  "category": "Anatomy",
  "collections": [],
  "created": "2026-10-09T00:08:39.476Z",
  "description": "The ventricles of a male athlete's heart. This heart has undergone extreme remodeling, with an LVIDD at 72mm, maximal wall thickness 16mm, RVIDD 57mm. Despit...",
  "doi": null,
  "doi_url": null,
  "download_count": 136,
  "files": [
    {
      "download_url": "https://3d.nih.gov/api/submissions/44561/files/input/2204246",
      "file_type": "InputMesh",
      "format": "STL",
      "label": "Tissue model of the ventricles of a male athlete's heart. This model is at scale. The heart is unusually large, representing an extreme example of athletic r...",
      "name": "aa_heart2.stl",
      "origin": "input",
      "polygon_count": 29446,
      "size_bytes": 1472734,
      "vertex_count": 14687,
      "watertight": true
    }
  ],
  "formats": [
    "3MF"
  ],
  "id": "3DPX-021281",
  "keywords": [
    "heart"
  ],
  "license": {
    "attribution_required": true,
    "commercial_use": true,
    "name": "CC-BY",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "max_polygon_count": 59858,
  "mesh_repaired": true,
  "observed_at_ms": 1798478193651,
  "print_ready": false,
  "provenance": {
    "accession_code": null,
    "emdb_ids": [],
    "experimental_method": null,
    "external_database": null,
    "pdb_ids": [],
    "pubchem_ids": [],
    "pubmed_id": null,
    "remix_of": [],
    "source": null,
    "uniprot_ids": []
  },
  "published": "2026-10-09T00:41:57.457Z",
  "submission_status": "Published",
  "tags": [
    "Teaching or Training purposes"
  ],
  "taxonomy": "Homo-sapiens",
  "thumbnail_url": "https://3d.nih.gov/api/submissions/44561/runs/8edd373b-ec4f-49aa-b723-cf7a520a3408/output-files/2217329",
  "title": "Athlete's heart",
  "url": "https://3d.nih.gov/entries/3DPX-021281",
  "version": "2",
  "view_count": 1370
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique NIH 3D entry identifier in 3DPX format. |
| `files[].name` | The filename of the mesh asset, including its file extension. |
| `files[].format` | The 3D file format of the asset, such as STL, 3MF, or WRL. |
| `files[].download_url` | Public URL to directly download the model file. |
| `files[].polygon_count` | The total number of polygons in the specific file's mesh geometry. |
| `files[].watertight` | Boolean flag indicating whether the mesh is manifold with no open holes or self-intersections. |
| `license.commercial_use` | Boolean flag indicating whether the entry's license permits commercial applications. |
| `max_polygon_count` | The highest polygon count among all files associated with this entry. |
| `print_ready` | Boolean flag indicating whether the entry has been verified as ready for physical 3D printing. |
| `provenance.pdb_ids` | Array of Protein Data Bank identifiers associated with the source structure. |

### Notes

- You must provide either 'id' (accepting formats like 3DPX-021281 or 21281) or 'url'; supplying both is not required.
- Requests for missing or invalid entry IDs will fail with a not_found error.
- To discover entry identifiers across the repository, query [threed-nih/search](search.md).
- Data comes from NIH 3D and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threed-nih/get-entry.json`](../../../catalog/models/threed-nih/get-entry.json) · Store page: https://www.sandbase.ai/model/threed-nih/get-entry
