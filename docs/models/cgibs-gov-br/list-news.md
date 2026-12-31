# Comite Gestor do IBS News and Updates API: pricing, parameters and code examples

`cgibs-gov-br/list-news` · data API · Comite Gestor do IBS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comite-gestor-do-ibs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cgibs-gov-br%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring Brazil IBS/CBS tax reform rollout timelines, deadlines, and official CGIBS updates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cgibs-gov-br/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cgibs-gov-br/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cgibs-gov-br/list-news", {});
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
	result, err := c.Run(ctx, "cgibs-gov-br/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cgibs-gov-br/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum news items to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive title or summary filter.  |

## Details

The Comite Gestor do IBS List News API returns featured news and announcements published on the official CGIBS portal. It accepts optional parameters to filter articles by keyword in the title or summary and to limit the total number of returned entries. The response includes article headlines, summary text, URL slugs, and full links to each announcement.

### Use cases

- Track regulatory announcements and schedule adjustments regarding the rollout of the Brazilian IBS and CBS tax reform.
- Monitor joint public communications issued by the CGIBS and the Brazilian Federal Revenue (Receita Federal).
- Feed an automated compliance feed that alerts legal or tax teams to new official tax committee statements.
- Filter portal updates by specific tax reform keywords before fetching full content using [cgibs-gov-br/get-page](get-page.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cgibs-gov-br/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum news items to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive title or summary filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 4,
  "items": [
    {
      "slug": "comite-gestor-do-ibs-e-receita-federal-emitem-comunicado-conjunto-sobre-adiamento-da-reforma-tributaria",
      "summary": "Entidades trazem informes, apresentando respostas objetivas para orientação dos contribuintes e consumidores tendo em vista o cumprimento ao Acordo de Compos...",
      "title": "Comitê Gestor do IBS e Receita Federal emitem comunicado conjunto sobre adiamento da Reforma Tributária",
      "url": "https://www.cgibs.gov.br/comite-gestor-do-ibs-e-receita-federal-emitem-comunicado-conjunto-sobre-adiamento-da-reforma-tributaria"
    }
  ],
  "source_url": "https://www.cgibs.gov.br/inicial",
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of news items returned in the current response. |
| `total` | The total count of news items matching the query or available in the section. |
| `source_url` | The web address of the CGIBS portal homepage where the news items were published. |
| `items` | An array containing news and announcement objects. |
| `items[].slug` | The unique URL slug identifying the news article. |
| `items[].title` | The headline or title of the news article. |
| `items[].summary` | A brief synopsis or preview text of the news article content. |
| `items[].url` | The absolute URL pointing to the full news post on the CGIBS website. |

### Notes

- The `limit` parameter defaults to 25 items and cannot exceed a maximum value of 100.
- The `query` parameter provides a case-insensitive match against both the article title and summary fields.
- For legislative texts rather than news announcements, query [cgibs-gov-br/list-ordinances](list-ordinances.md) or [cgibs-gov-br/list-regulations](list-regulations.md).
- Data comes from Comite Gestor do IBS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cgibs-gov-br/list-news.json`](../../../catalog/models/cgibs-gov-br/list-news.json) · Store page: https://www.sandbase.ai/model/cgibs-gov-br/list-news
