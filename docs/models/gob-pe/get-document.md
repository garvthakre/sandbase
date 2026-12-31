# Gob.pe Document Details API: pricing, parameters and code examples

`gob-pe/get-document` · data API · Gob.pe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-pe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-pe%2Fget-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching the full details and official PDF attachments of a specific gob.pe legal norm or announcement URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-pe%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-pe%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-pe/get-document", "url": "https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-pe/get-document', {'url': 'https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-pe/get-document", {
  "url": "https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868"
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
	result, err := c.Run(ctx, "gob-pe/get-document", sandbase.Params{
		"url": "https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-pe/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full gob.pe document URL or relative path (e.g. 'https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868').  |

## Details

This API extracts structured metadata, summaries, and file download links from official Peruvian government pages on gob.pe. It requires a single gob.pe URL or relative path pointing to a legal norm, announcement, or institutional document. Responses include the issuing institution, document title, publication date, and direct CDN links to attachments.

### Use cases

- Downloading official PDF files for Peruvian legal norms and decrees.
- Extracting document metadata and publication dates for legal compliance monitoring.
- Archiving structured summaries and records published by specific state institutions.
- Resolving full document details and attachments from URLs found via search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-pe/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full gob.pe document URL or relative path (e.g. 'https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [
    "https://cdn.www.gob.pe/uploads/document/file/3621494/Decreto_Ley%2025868.pdf.pdf?v=1663014621"
  ],
  "institution": "Instituto Nacional de Defensa de la Competencia y de la Protección de la Propiedad Intelectual",
  "publication_date": "7 de octubre de 2019",
  "summary": "Ley de Organización y Funciones del INDECOPI",
  "title": "Decreto Ley N.° Decreto_Ley 25868",
  "url": "https://www.gob.pe/institucion/indecopi/normas-legales/3462650-decreto_ley-25868"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attachments[]` | Direct CDN URL for a downloadable attachment associated with the document, typically in PDF format. |
| `institution` | Full name of the government body or institution that issued the document. |
| `publication_date` | Document release date as displayed on the portal, formatted as text in Spanish. |
| `summary` | Official summary or subject description detailing the purpose of the document. |
| `title` | Official title and classification number of the document or legal norm. |
| `url` | Canonical webpage URL of the document on gob.pe. |

### Notes

- The `url` input accepts either a full URL starting with `https://www.gob.pe/` or a relative path such as `/institucion/...`.
- The `publication_date` field returns text in Spanish (such as '7 de octubre de 2019') rather than a standardized ISO 8601 string.
- To find document URLs by topic, title, or institution, use [gob-pe/search](search.md).
- Data comes from Gob.pe and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-pe/get-document.json`](../../../catalog/models/gob-pe/get-document.json) · Store page: https://www.sandbase.ai/model/gob-pe/get-document
