# Comite Gestor do IBS Page Content API: pricing, parameters and code examples

`cgibs-gov-br/get-page` · data API · Comite Gestor do IBS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comite-gestor-do-ibs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cgibs-gov-br%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a CGIBS news release or institutional page returned by list_news.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cgibs-gov-br/get-page", "url": "https://www.cgibs.gov.br/mni"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cgibs-gov-br/get-page', {'url': 'https://www.cgibs.gov.br/mni'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cgibs-gov-br/get-page", {
  "url": "https://www.cgibs.gov.br/mni"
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
	result, err := c.Run(ctx, "cgibs-gov-br/get-page", sandbase.Params{
		"url": "https://www.cgibs.gov.br/mni",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cgibs-gov-br/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://www.cgibs.gov.br/... URL or relative path starting with /.  |

## Details

This API retrieves parsed text and metadata from any news article or institutional page on the Comitê Gestor do IBS website (cgibs.gov.br). It requires a single target URL or relative path as input. The endpoint returns the extracted headline, meta description, paragraph count, and full body text.

### Use cases

- Reading the full body text of news articles discovered through list endpoints.
- Archiving official Comitê Gestor do IBS press releases and announcements.
- Monitoring official communications regarding Brazilian tax reform implementation.
- Extracting clean text and summaries for automated regulatory tracking pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cgibs-gov-br/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.cgibs.gov.br/mni"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://www.cgibs.gov.br/... URL or relative path starting with /. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Caso o Acordo seja acolhido pelo Supremo Tribunal Federal, o período de testes será prorrogado até 1º de março de 2027\n\nPublicação: 19/12/2026 às 16h04min\n\nO...",
  "description": "Caso o Acordo seja acolhido pelo Supremo Tribunal Federal, o período de testes será prorrogado até 1º de março de 2027. Até que o STF aceite, permanece valen...",
  "paragraph_count": 3,
  "source_url": "https://www.cgibs.gov.br/mni",
  "title": "Comitê Gestor do IBS, Ministério da Fazenda e AGU preparam acordo para adiamento da Reforma Tributária"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | Full text content of the page, with paragraphs and publication metadata separated by newlines. |
| `description` | Short summary or meta description text extracted from the article. |
| `paragraph_count` | Total count of distinct paragraphs extracted from the body of the page. |
| `source_url` | Full URL of the target page that was processed. |
| `title` | Main headline or page title as published on the website. |

### Notes

- The url parameter accepts either a fully qualified URL starting with https://www.cgibs.gov.br/ or a relative path starting with /.
- Page URLs for recent announcements can be discovered using [cgibs-gov-br/list-news](list-news.md).
- Publication timestamps are often included at the beginning of the body_text string alongside the narrative paragraphs.
- Data comes from Comite Gestor do IBS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cgibs-gov-br/get-page.json`](../../../catalog/models/cgibs-gov-br/get-page.json) · Store page: https://www.sandbase.ai/model/cgibs-gov-br/get-page
