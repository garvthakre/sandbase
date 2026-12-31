# gob.mx Content Details API: pricing, parameters and code examples

`gob-mx/get-content` · data API · gob.mx · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-mx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-mx%2Fget-content#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass the `agency` and `slug` of a card from list_archive with section articulos (kind articulo), documentos (documento), videos (video) or acciones_y_programas (accion_programa); `estructura` slugs come from the…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-content#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-content#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-mx/get-content", "agency": "sict", "kind": "documento", "slug": "anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-mx/get-content', {'agency': 'sict', 'kind': 'documento', 'slug': 'anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-mx/get-content", {
  "agency": "sict",
  "kind": "documento",
  "slug": "anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025"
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
	result, err := c.Run(ctx, "gob-mx/get-content", sandbase.Params{
		"agency": "sict",
		"kind": "documento",
		"slug": "anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-mx/get-content` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | Page type: /<agency>/es/articulos/, /documentos/, /videos/, /acciones-y-programas/ or /estructuras/.  |
| `slug` | string | yes | Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$.  |
| `agency` | string | yes | Pattern: ^[a-z0-9][a-z0-9_-]*$.  |

## Details

This API retrieves the full details of a specific content page published by a Mexican government agency on gob.mx. It accepts an agency identifier, a content kind (such as an article, document, video, program sheet, or official directory profile), and the page slug. The endpoint returns structured metadata including the title, publication date, full plain text body, media links, and file attachments.

### Use cases

- Download official PDF reports and annexes referenced in agency publications.
- Ingest agency blog posts and policy documentation into internal text analysis pipelines.
- Retrieve embedded YouTube IDs and image assets associated with specific government communications.
- Extract public servant profiles and structural organizational data from agency directory pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-mx/get-content" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "sict", "kind": "documento", "slug": "anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | Yes | Pattern: ^[a-z0-9][a-z0-9_-]*$. |
| `kind` | string | Yes | Page type: /<agency>/es/articulos/, /documentos/, /videos/, /acciones-y-programas/ or /estructuras/. |
| `slug` | string | Yes | Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "sict",
  "attachments": [
    {
      "attachment_id": "1104404",
      "filename": "Anuario_SICT_2025_.pdf",
      "url": "https://www.gob.mx/cms/uploads/attachment/file/1104404/Anuario_SICT_2025_.pdf"
    }
  ],
  "body_image_urls": [],
  "body_text": "En alineación con los principios del Humanismo Mexicano y con el Eje General 3. Economía moral y trabajo del PND, la Secretaría de Infraestructura, Comunicac...",
  "image_caption": null,
  "image_url": null,
  "kind": "documento",
  "links": [],
  "observed_at_ms": 1798476724621,
  "published_date": "2026-09-22",
  "publisher": "Secretaría de Infraestructura, Comunicaciones y Transportes",
  "slug": "anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025",
  "summary": "El Gobierno de México, mediante el Plan Nacional de Desarrollo 2025-2030 (PND), estableció los objetivos, estrategias y acciones que guiarán la transformació...",
  "title": "Anuario Estadístico del Sector de Infraestructura, Comunicaciones y Transportes 2025",
  "url": "https://www.gob.mx/sict/documentos/anuario-estadistico-del-sector-de-infraestructura-comunicaciones-y-transportes-2025",
  "youtube_video_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | The unique short identifier of the government agency that published the page. |
| `kind` | The category of the content page, such as 'documento', 'articulo', or 'video'. |
| `title` | The full headline or document title in plain text. |
| `published_date` | The publication date of the entry formatted as YYYY-MM-DD. |
| `summary` | A brief synopsis or introductory paragraph of the content item. |
| `body_text` | The complete main text content of the page extracted without HTML markup. |
| `attachments[].filename` | The original name of the downloadable file attached to the document. |
| `attachments[].url` | The absolute URL pointing to the hosted attachment file. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the page data was captured. |
| `youtube_video_id` | The identifier of the associated YouTube video, or null if no video is embedded. |

### Notes

- To find valid `agency` and `slug` values, query [gob-mx/list-archive](list-archive.md) for archive sections or check agency directory pages for structures.
- Supported values for `kind` correspond to the source URL path segments: 'articulo', 'documento', 'video', 'accion_programa', or 'estructura'.
- Fields like `image_url`, `image_caption`, and `youtube_video_id` return `null` when the specific content kind does not feature associated multimedia.
- For photo collections or official statements instead of standalone content pieces, refer to [gob-mx/get-gallery](get-gallery.md) or [gob-mx/get-press-release](get-press-release.md).
- Data comes from gob.mx and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-mx/get-content.json`](../../../catalog/models/gob-mx/get-content.json) · Store page: https://www.sandbase.ai/model/gob-mx/get-content
