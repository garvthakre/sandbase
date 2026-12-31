# gov.br Agency News API: pricing, parameters and code examples

`gov-br/list-news` · data API · gov.br · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-br.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-br%2Flist-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what a Brazilian federal agency or ministry has published recently (Receita Federal tax and customs news, Anvisa health-regulation notices, ANPD data-protection news, Ministério da Saúde announcements), or to…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-br%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-br%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-br/list-news", "agency": "receitafederal"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-br/list-news', {'agency': 'receitafederal'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-br/list-news", {
  "agency": "receitafederal"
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
	result, err := c.Run(ctx, "gov-br/list-news", sandbase.Params{
		"agency": "receitafederal",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-br/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a www.gov.br news listing URL, e.g. https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa. Takes precedence over agency. Pattern: ^https?://(www\.)?gov\.br/.  |
| `page` | number |  | Page number, default 1.  |
| `agency` | string |  | Portal slug: the first path segment of www.gov.br/{slug}/, e.g. receitafederal, anvisa, anpd, saude, ibama. list_agencies lists them. Pattern: ^[A-Za-z0-9_-]+$.  |

## Details

This API retrieves news articles published by Brazilian federal agencies and ministries hosted on www.gov.br, sorted with the newest articles first. It accepts either an agency slug or a direct agency news listing URL, along with an optional page number. The returned payload includes article titles, URLs, publication dates, summaries, section tags, and pagination metadata.

### Use cases

- Monitor official tax and customs announcements from the Receita Federal.
- Track healthcare alerts, recalls, and regulatory notices issued by Anvisa.
- Follow data protection policy changes and administrative updates from the ANPD.
- Collect recent news article URLs across federal agencies to pass to content extraction pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-br/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "receitafederal"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | No | Portal slug: the first path segment of www.gov.br/{slug}/, e.g. receitafederal, anvisa, anpd, saude, ibama. list_agencies lists them. Pattern: ^[A-Za-z0-9_-]+$. |
| `page` | number | No | Page number, default 1. |
| `url` | string | No | Alternatively a www.gov.br news listing URL, e.g. https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa. Takes precedence over agency. Pattern: ^https?://(www\.)?gov\.br/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "receitafederal",
  "count": 30,
  "items": [
    {
      "date": "2026-12-24",
      "description": "Iniciativa busca ampliar diálogo e segurança jurídica na implementação da Reforma Tributária.",
      "image_url": "https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/dezembro/receita-federal-abre-canal-para-receber-manifestacoes-tecnicas-de-conformidade-no-amb...",
      "published_at": null,
      "section": "Serviços",
      "title": "Receita Federal abre canal para receber manifestações técnicas de conformidade no âmbito do PNCT 2027",
      "url": "https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/dezembro/receita-federal-abre-canal-para-receber-manifestacoes-tecnicas-de-conformidade-no-amb..."
    }
  ],
  "listing_url": "https://www.gov.br/receitafederal/pt-br/assuntos/noticias",
  "next_page": "2",
  "observed_at_ms": 1798442596116,
  "page": 1,
  "page_size": 30,
  "platform": "classic",
  "total_items": null,
  "total_pages": 119
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | The slug identifier of the government portal, such as 'receitafederal'. |
| `count` | The number of news items returned in the current response page. |
| `items[].title` | The headline of the published news article. |
| `items[].url` | The absolute URL pointing to the full news article on gov.br. |
| `items[].date` | The publication date formatted as an ISO 8601 calendar date (YYYY-MM-DD). |
| `items[].description` | A brief summary or excerpt of the article content, or null if none is available. |
| `items[].section` | The thematic category or editorial hat assigned to the article. |
| `listing_url` | The canonical URL of the news section that was queried. |
| `next_page` | The page identifier or number for the subsequent page of results, or null if on the last page. |
| `total_pages` | The total number of available news listing pages, or null when not calculated by the portal. |

### Notes

- You must specify either an `agency` slug (discoverable via [gov-br/list-agencies](list-agencies.md)) or a full listing `url`; providing `url` takes precedence.
- Direct article URLs are rejected; to fetch the content of an individual article link, use [gov-br/read-page](read-page.md).
- Advancing past the last available page yields an empty `items` array and triggers a `page_out_of_range` warning.
- Data comes from gov.br and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-br/list-news.json`](../../../catalog/models/gov-br/list-news.json) · Store page: https://www.sandbase.ai/model/gov-br/list-news
