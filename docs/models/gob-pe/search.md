# Gob.pe Portal Search API: pricing, parameters and code examples

`gob-pe/search` · data API · Gob.pe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-pe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-pe%2Fsearch#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Peruvian government legal norms (normas), institutional news (noticias), agencies (instituciones), or public services on gob.pe.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-pe%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-pe%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-pe/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-pe/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-pe/search", {});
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
	result, err := c.Run(ctx, "gob-pe/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-pe/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (sheet parameter).  |
| `limit` | number |  | Maximum number of results to return from the page (1-25).  |
| `query` | string |  | Optional search keywords (e.g. 'decreto', 'salud', 'ministerio').  |
| `content_type` | string |  | Optional content type filter. Omit to search across all content types.  |

## Details

The Gob.pe Search API searches the official Peruvian government portal (gob.pe) for legal norms, institutions, news, campaigns, and public services. It accepts an optional search query, content type filter, page number, and result limit. Responses return a paginated list of matching entities with titles, portal URLs, summaries, and associated institutions.

### Use cases

- Find legal decrees and regulations published by Peruvian government ministries using keyword searches.
- Locate official portal links and summaries for regional and national public agencies across Peru.
- Search for official government press releases and public campaign announcements filtered by content type.
- Look up citizen services and procedure listings hosted on gob.pe.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-pe/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `content_type` | string | No | Optional content type filter. Omit to search across all content types. |
| `limit` | number | No | Maximum number of results to return from the page (1-25). |
| `page` | number | No | 1-based page number (sheet parameter). |
| `query` | string | No | Optional search keywords (e.g. 'decreto', 'salud', 'ministerio'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_type": null,
  "page": 1,
  "query": "",
  "results": [
    {
      "document_type": null,
      "id": "471327",
      "institution": "PCM - Presidencia del Consejo de Ministros",
      "publication_date": null,
      "searchable_type": "FakeSearchDocument",
      "summary": "Participa es un espacio para fomentar la colaboración de todos los peruanos en el logro de los objetivos del país. Esta iniciativa del Laboratorio de Gobiern...",
      "title": "Participa",
      "url": "https://www.gob.pe/participa"
    }
  ],
  "total_count": 7421487,
  "total_returned": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | Current 1-based page number of the returned search results. |
| `total_count` | Total number of records matching the query across all pages. |
| `total_returned` | Number of result items returned in the current page response. |
| `results[].id` | Unique identifier string for the document, institution, or resource. |
| `results[].title` | Title or official name of the publication, institution, or service. |
| `results[].url` | Direct URL to the publication or institution page on gob.pe. |
| `results[].summary` | Brief description or introductory text excerpt of the resource, or null if unavailable. |
| `results[].institution` | Name of the government entity or ministry associated with the document, or null if not applicable. |
| `results[].searchable_type` | Internal content classification type of the result item, such as Institution or FakeSearchDocument. |
| `results[].publication_date` | Publication date of the record, or null if not provided or not applicable. |

### Notes

- Results are paginated using 1-based indexing via the `page` parameter, and `limit` accepts values between 1 and 25.
- All request parameters are optional; sending an empty body returns general default records across all categories.
- Use the `id` from the search results with [gob-pe/get-document](get-document.md) to retrieve complete details for a specific record.
- Data comes from Gob.pe and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-pe/search.json`](../../../catalog/models/gob-pe/search.json) · Store page: https://www.sandbase.ai/model/gob-pe/search
