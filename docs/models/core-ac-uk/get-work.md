# CORE Open Access Research Work Details API: pricing, parameters and code examples

`core-ac-uk/get-work` · data API · CORE Open Access Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/core-open-access-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=core-ac-uk%2Fget-work#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when you have a CORE work ID or core.ac.uk/works/<id> URL and need full bibliographic metadata and download links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fget-work#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fget-work#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "core-ac-uk/get-work", "work_id": "166095663"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('core-ac-uk/get-work', {'work_id': '166095663'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("core-ac-uk/get-work", {
  "work_id": "166095663"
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
	result, err := c.Run(ctx, "core-ac-uk/get-work", sandbase.Params{
		"work_id": "166095663",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/core-ac-uk/get-work` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `work_id` | string | yes | Numeric CORE work ID (e.g. '1' or '171513974') or https://core.ac.uk/works/<id> URL.  |

## Details

This API retrieves full bibliographic metadata and repository information for an open-access research work cataloged in CORE. It requires a single parameter, `work_id`, which accepts either a numeric work ID or a full CORE work URL.

### Use cases

- Resolving a known CORE work identifier into full publication metadata including title, authors, and abstract.
- Retrieving external academic identifiers like DOIs, OAI IDs, and PubMed IDs for a specific paper or dataset.
- Identifying the repository sources and data provider IDs associated with a research item.
- Checking publication dates and subject classifications to enrich bibliographic reference databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/core-ac-uk/get-work" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"work_id": "166095663"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `work_id` | string | Yes | Numeric CORE work ID (e.g. '1' or '171513974') or https://core.ac.uk/works/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract_text": "This dataset is the final product of the Harvard University Archives Spring 2022 Pforzheimer Fellowship project \"Harvard and HBCUs\". It was created by Pforzh...",
  "arxiv_id": null,
  "authors": [
    "Harvard University Archives"
  ],
  "citation_count": 0,
  "data_providers": [
    {
      "id": 1546,
      "name": "Harvard Dataverse"
    }
  ],
  "document_type": null,
  "doi": "10.7910/dvn/xh2is5",
  "download_url": null,
  "field_of_study": "Arts and Humanities",
  "id": 166095663,
  "language": null,
  "oai_ids": [
    "doi:10.7910/dvn/xh2is5"
  ],
  "published_date": "2023-09-15T01:00:00+01:00",
  "publisher": "Harvard Dataverse",
  "pubmed_id": null,
  "source_fulltext_urls": [],
  "title": "Harvard and HBCU Connections: Pre-1946",
  "work_url": "https://core.ac.uk/works/166095663",
  "year_published": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier assigned to the work by CORE. |
| `title` | The title of the publication or dataset. |
| `authors[]` | The name of an author or contributing organization. |
| `abstract_text` | The summary or abstract text of the work. |
| `doi` | The Digital Object Identifier (DOI) for the publication, or null if unassigned. |
| `citation_count` | The total number of citations tracked for this work. |
| `published_date` | The date and time the work was published, represented as an ISO 8601 string with timezone offset. |
| `data_providers[].id` | The numeric ID of a repository or archive hosting the work. |
| `data_providers[].name` | The display name of the repository or archive hosting the work. |

### Notes

- The `work_id` parameter accepts both raw numeric IDs (for example, "166095663") and canonical URLs in the format `https://core.ac.uk/works/<id>`.
- Identifiers such as `arxiv_id`, `pubmed_id`, and `doi`, as well as `download_url`, will be `null` if the source repository did not provide them.
- To find work IDs by keyword, author, or field, use [core-ac-uk/search-works](search-works.md).
- Data comes from CORE Open Access Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/core-ac-uk/get-work.json`](../../../catalog/models/core-ac-uk/get-work.json) · Store page: https://www.sandbase.ai/model/core-ac-uk/get-work
