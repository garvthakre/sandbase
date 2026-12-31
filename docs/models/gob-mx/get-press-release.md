# gob.mx Press Release Details API: pricing, parameters and code examples

`gob-mx/get-press-release` · data API · gob.mx · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-mx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-mx%2Fget-press-release#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass the `agency` and `slug` of a card from list_archive with section prensa.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-press-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-press-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-mx/get-press-release", "agency": "sict", "slug": "atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-mx/get-press-release', {'agency': 'sict', 'slug': 'atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-mx/get-press-release", {
  "agency": "sict",
  "slug": "atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez"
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
	result, err := c.Run(ctx, "gob-mx/get-press-release", sandbase.Params{
		"agency": "sict",
		"slug": "atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-mx/get-press-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Press release slug from the card URL (/<agency>/prensa/<slug>). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$.  |
| `idiom` | string |  | Language variant requested from the CMS; `es` is the only one the site posts for most agencies.  |
| `agency` | string | yes | Pattern: ^[a-z0-9][a-z0-9_-]*$.  |

## Details

This API retrieves the full details of a single press release (comunicado) published by a Mexican government agency on gob.mx. It requires the agency identifier and the article slug, which can be found in press listings. The response includes the full text, summary, category, publishing date, main and embedded images, and outbound links.

### Use cases

- Monitor official government press releases for specific federal agencies.
- Archive historical public statements and emergency announcements from Mexican ministries.
- Extract media assets, captions, and body text for news aggregation and journalistic analysis.
- Track policy changes and official communications by parsing plain-text press releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-mx/get-press-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "sict", "slug": "atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | Yes | Pattern: ^[a-z0-9][a-z0-9_-]*$. |
| `idiom` | string | No | Language variant requested from the CMS; `es` is the only one the site posts for most agencies. |
| `slug` | string | Yes | Press release slug from the card URL (/<agency>/prensa/<slug>). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "sict",
  "body_image_urls": [
    "https://www.gob.mx/cms/uploads/image/file/1126426/FOTO_1..jpeg"
  ],
  "body_text": "La Secretaría de Infraestructura, Comunicaciones y Transportes (SICT) informa que participa en labores de apoyo a través del trabajo coordinado interinstituc...",
  "category": "Comunicado",
  "image_caption": "Personal del Centro SICT Chiapas trabaja arduamente con tres excavadoras, un cargador frontal, una retroexcavadora y camiones de volteo",
  "image_url": "https://www.gob.mx/cms/uploads/press/main_image/326965/post_FOTO.jpeg",
  "links": [],
  "observed_at_ms": 1798476732716,
  "published_date": "2026-12-27",
  "publisher": "Secretaría de Infraestructura, Comunicaciones y Transportes",
  "slug": "atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez",
  "summary": "• Debido a las lluvias asociadas al frente frío No. 14, se registró un deslizamiento de tierra en el tramo Pichucalco-Entronque Escopetazo que dejó incomunic...",
  "title": "Atiende SICT afectaciones en un tramo de la carretera Villahermosa-Tuxtla Gutiérrez",
  "url": "https://www.gob.mx/sict/prensa/atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez?idiom=es"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | The unique identifier code of the government agency that posted the release. |
| `title` | The headline of the press release as a string. |
| `summary` | A brief overview or lead bullet points summarizing the press release. |
| `published_date` | The publication date in YYYY-MM-DD format. |
| `body_text` | The full article content formatted as plain text. |
| `image_url` | URL to the main featured image of the press release. |
| `image_caption` | Descriptive caption text for the main featured image. |
| `body_image_urls[]` | Array of URLs for images embedded within the body of the article. |
| `observed_at_ms` | Timestamp in Unix milliseconds indicating when the release data was recorded. |

### Notes

- You can retrieve valid `agency` and `slug` values using [gob-mx/list-archive](list-archive.md) filtered by the `prensa` section.
- The optional `idiom` parameter defaults to `es`, which is the primary language used by most agency postings on gob.mx.
- The `links` array will return empty if no outbound URLs are present in the press release content.
- Data comes from gob.mx and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-mx/get-press-release.json`](../../../catalog/models/gob-mx/get-press-release.json) · Store page: https://www.sandbase.ai/model/gob-mx/get-press-release
