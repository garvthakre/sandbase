# Dutch Official Gazette Publication Details API: pricing, parameters and code examples

`officielebekendmakingen-nl/get-publication` · data API · Dutch Official Gazette · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dutch-official-gazette.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=officielebekendmakingen-nl%2Fget-publication#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full official text and metadata of a Staatsblad, Staatscourant, Tractatenblad, Gemeenteblad, or Kamerstuk publication.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=officielebekendmakingen-nl%2Fget-publication#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=officielebekendmakingen-nl%2Fget-publication#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "officielebekendmakingen-nl/get-publication", "url": "https://zoek.officielebekendmakingen.nl/stb-2024-1.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('officielebekendmakingen-nl/get-publication', {'url': 'https://zoek.officielebekendmakingen.nl/stb-2024-1.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("officielebekendmakingen-nl/get-publication", {
  "url": "https://zoek.officielebekendmakingen.nl/stb-2024-1.html"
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
	result, err := c.Run(ctx, "officielebekendmakingen-nl/get-publication", sandbase.Params{
		"url": "https://zoek.officielebekendmakingen.nl/stb-2024-1.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/officielebekendmakingen-nl/get-publication` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full zoek.officielebekendmakingen.nl URL (e.g. 'https://zoek.officielebekendmakingen.nl/stb-2024-1.html') or publication identifier (e.g. 'stb-2024-1').  |

## Details

This API retrieves metadata, extracted body text, and PDF links for Dutch official gazette publications from zoek.officielebekendmakingen.nl. It requires a single parameter containing either a full publication URL or an official publication identifier.

### Use cases

- Extracting the full text and metadata of a specific act or royal decree published in the Staatsblad.
- Resolving direct PDF download links for official government gazette entries.
- Tracking legislative dossier numbers and ministerial categories linked to parliamentary papers (Kamerstukken).
- Ingesting municipal decrees from the Gemeenteblad into a compliance database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/officielebekendmakingen-nl/get-publication" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://zoek.officielebekendmakingen.nl/stb-2024-1.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full zoek.officielebekendmakingen.nl URL (e.g. 'https://zoek.officielebekendmakingen.nl/stb-2024-1.html') or publication identifier (e.g. 'stb-2024-1'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Authentieke versie (PDF) bestandsgrootte: 66 Kb , opent in nieuw venster Informatie Gerelateerd Printen Delen Wet van 20 december 2023 tot vaststelling van d...",
  "category": "Financiën | Begroting",
  "dossier": "36410-XIII",
  "identifier": "stb-2024-1",
  "issued_at": "2024-01-17",
  "organisation_type": "ministerie",
  "pdf_url": "https://zoek.officielebekendmakingen.nl/stb-2024-1.pdf",
  "publication_issue": "1",
  "publication_name": "Staatsblad",
  "title": "Wet van 20 december 2023 tot vaststelling van de begrotingsstaten van het Ministerie van Economische Zaken en Klimaat (XIII) voor het jaar 2024",
  "url": "https://zoek.officielebekendmakingen.nl/stb-2024-1.html",
  "year": "2024"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | The extracted plain text content of the publication. |
| `category` | The thematic topic or classification tags assigned to the document. |
| `dossier` | The parliamentary or legislative dossier tracking number associated with the publication. |
| `identifier` | The canonical publication identifier, such as 'stb-2024-1'. |
| `issued_at` | The date the document was officially published, formatted as YYYY-MM-DD. |
| `organisation_type` | The governmental category of the issuing body, such as 'ministerie' or municipality. |
| `pdf_url` | The direct URL to download the authentic PDF version of the gazette publication. |
| `publication_name` | The name of the official gazette channel, such as Staatsblad, Staatscourant, or Gemeenteblad. |
| `title` | The full official title or description of the publication. |

### Notes

- The `url` parameter accepts either a complete webpage URL from zoek.officielebekendmakingen.nl or a standalone identifier like 'stb-2024-1'.
- Works across major Dutch gazette types, including Staatsblad, Staatscourant, Tractatenblad, Gemeenteblad, and Kamerstukken.
- To find publication identifiers to look up, search across notices using [officielebekendmakingen-nl/search-publications](search-publications.md).
- Data comes from Dutch Official Gazette and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/officielebekendmakingen-nl/get-publication.json`](../../../catalog/models/officielebekendmakingen-nl/get-publication.json) · Store page: https://www.sandbase.ai/model/officielebekendmakingen-nl/get-publication
