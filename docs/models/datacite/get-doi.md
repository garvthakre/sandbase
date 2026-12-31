# DataCite DOI Metadata API: pricing, parameters and code examples

`datacite/get-doi` · data API · DataCite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datacite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datacite%2Fget-doi#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Inspect a known DataCite DOI such as a Zenodo or Figshare dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datacite%2Fget-doi#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datacite%2Fget-doi#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datacite/get-doi", "doi": "10.5281/zenodo.3247631"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datacite/get-doi', {'doi': '10.5281/zenodo.3247631'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datacite/get-doi", {
  "doi": "10.5281/zenodo.3247631"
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
	result, err := c.Run(ctx, "datacite/get-doi", sandbase.Params{
		"doi": "10.5281/zenodo.3247631",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datacite/get-doi` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string | yes | DOI string (e.g. 10.5281/zenodo.3247631) or https://doi.org/... URL.  |

## Details

This API retrieves metadata and usage metrics for a single DataCite Digital Object Identifier (DOI). It requires a valid DOI string or complete DOI URL as input and returns details such as creators, publisher, resource type, and engagement counts.

### Use cases

- Look up bibliographic metadata and authors for a specific research dataset hosted on Zenodo or Figshare.
- Track citation, view, and download counts for a published academic artifact.
- Extract subject keywords associated with a DOI to categorize research outputs.
- Verify the registration state and destination landing URL of a DataCite DOI.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datacite/get-doi" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.5281/zenodo.3247631"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | Yes | DOI string (e.g. 10.5281/zenodo.3247631) or https://doi.org/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation_count": 3,
  "creators": [
    "Both, Sabine"
  ],
  "doi": "10.5281/zenodo.3247631",
  "download_count": 0,
  "publication_year": 2019,
  "publisher": "Zenodo",
  "resource_type": null,
  "resource_type_general": "Dataset",
  "state": "findable",
  "subjects": [
    "trees"
  ],
  "title": "Functional traits of tree species in old-growth and selectively logged forest",
  "url": "https://zenodo.org/record/3247631",
  "view_count": 24
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doi` | The normalized Digital Object Identifier string. |
| `title` | The primary title of the published resource. |
| `creators[]` | Name of an author or contributor responsible for creating the resource. |
| `publisher` | The organization or repository that published the resource. |
| `publication_year` | The four-digit year the resource was made public. |
| `resource_type_general` | The general classification of the object, such as Dataset. |
| `state` | The registration status of the DOI in DataCite, such as findable. |
| `subjects[]` | A topic keyword or subject classification assigned to the resource. |
| `url` | The destination URL pointing to the object's landing page. |
| `citation_count` | The total number of citations recorded for this DOI as an integer. |

### Notes

- Accepts either a standard DOI prefix and suffix (e.g., 10.5281/zenodo.3247631) or a full URL beginning with https://doi.org/.
- Optional fields without recorded data, such as resource_type, return null.
- To discover DOIs across repositories using filters and queries, use [datacite/search-dois](search-dois.md).
- Data comes from DataCite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datacite/get-doi.json`](../../../catalog/models/datacite/get-doi.json) · Store page: https://www.sandbase.ai/model/datacite/get-doi
