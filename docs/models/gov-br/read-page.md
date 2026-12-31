# gov.br Page Content API: pricing, parameters and code examples

`gov-br/read-page` · data API · gov.br · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-br.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-br%2Fread-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull full content, metadata, and linked file attachments from any gov.br webpage by submitting a target URL and optional character limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-br%2Fread-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-br%2Fread-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-br/read-page", "url": "https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-br/read-page', {'url': 'https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-br/read-page", {
  "url": "https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados"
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
	result, err := c.Run(ctx, "gov-br/read-page", sandbase.Params{
		"url": "https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-br/read-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | A www.gov.br page URL, e.g. https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/... . Pattern: ^https?://(www\.)?gov\.br/.  |
| `max_chars` | number |  | Truncate body_text to this many characters (default 20000).  |

## Details

This API extracts the full content, metadata, and linked files from any official www.gov.br webpage, including news articles, institutional pages, and service guidance. It requires a valid gov.br page URL and accepts an optional character limit to truncate the extracted body text.

### Use cases

- Read the full text and release dates of news articles discovered via the gov-br/list-news endpoint.
- Extract downloadable PDF attachments, spreadsheets, and reports linked within regulatory announcements.
- Track updates to agency service pages and guidelines by checking modification timestamps.
- Ingest official Brazilian government statements into an archival database or text analysis pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-br/read-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate body_text to this many characters (default 20000). |
| `url` | string | Yes | A www.gov.br page URL, e.g. https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/... . Pattern: ^https?://(www\.)?gov\.br/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "anpd",
  "attachments": [
    {
      "format": "pdf",
      "title": "4º",
      "url": "https://www.gov.br/anpd/pt-br/assuntos/projetos-acoes-iniciativas/sandbox/sandbox-edicao1/sandbox-relatorio-parcial-de-monitoramento-ciclo-4-v1-0.pdf/@@displ..."
    }
  ],
  "body_chars": 4123,
  "body_text": "A Agência Nacional de Proteção de Dados (ANPD) publicou os 4º, 5º e 6º Relatórios Parciais de Monitoramento do Sandbox Regulatório em Inteligência Artificial...",
  "body_truncated": false,
  "content_type": "News Item",
  "description": "Documentos de nº 4, 5 e 6 consolidam os resultados das etapas avançadas de testagem das soluções tecnológicas e os destaques do workshop internacional promov...",
  "image_url": "https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados/@@imag...",
  "modified_at": "2026-11-03T18:07:50+00:00",
  "observed_at_ms": 1798442577868,
  "platform": "volto",
  "published_at": "2026-11-03T18:07:50+00:00",
  "subtitle": "SANDBOX",
  "title": "ANPD publica os três últimos Relatórios Parciais de Monitoramento do Sandbox em IA e proteção de dados",
  "url": "https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-os-tres-ultimos-relatorios-parciais-de-monitoramento-do-sandbox-em-ia-e-protecao-de-dados"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | The slug or identifier of the government agency that published the page. |
| `title` | The main headline or title of the page. |
| `body_text` | The plain text content of the page body, truncated according to max_chars. |
| `body_chars` | The total character count of the original body text before truncation. |
| `body_truncated` | A boolean indicating whether the body text was cut off by the max_chars limit. |
| `attachments[].url` | Direct URL to a downloadable file linked inside the content, such as a PDF or spreadsheet. |
| `attachments[].format` | The file format extension of the linked document, such as pdf. |
| `published_at` | The initial publication timestamp in ISO 8601 format with UTC offset. |
| `platform` | The portal technology used by the page, indicating either 'volto' or classic HTML. |

### Notes

- The url parameter must match the pattern ^https?://(www\.)?gov\.br/ and point to an HTML page rather than a direct file download.
- The max_chars parameter defaults to 20000 characters; set it lower to reduce response payload size.
- You can find article URLs across government agencies using [gov-br/list-news](list-news.md).
- Data comes from gov.br and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-br/read-page.json`](../../../catalog/models/gov-br/read-page.json) · Store page: https://www.sandbase.ai/model/gov-br/read-page
