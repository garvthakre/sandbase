# Agenzia delle Entrate Portal Page Content API: pricing, parameters and code examples

`agenziaentrate-gov-it/get-page` · data API · Agenzia delle Entrate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/agenzia-delle-entrate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=agenziaentrate-gov-it%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have a specific agenziaentrate.gov.it portal article, press release, or guidance URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "agenziaentrate-gov-it/get-page", "url": "https://www.agenziaentrate.gov.it/portale/-/la-partita-iva-si-apre-online.-al-via-il-nuovo-servizio-per-chi-avvia-un-attivit%C3%A0-artistica-o-professionale"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('agenziaentrate-gov-it/get-page', {'url': 'https://www.agenziaentrate.gov.it/portale/-/la-partita-iva-si-apre-online.-al-via-il-nuovo-servizio-per-chi-avvia-un-attivit%C3%A0-artistica-o-professionale'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("agenziaentrate-gov-it/get-page", {
  "url": "https://www.agenziaentrate.gov.it/portale/-/la-partita-iva-si-apre-online.-al-via-il-nuovo-servizio-per-chi-avvia-un-attivit%C3%A0-artistica-o-professionale"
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
	result, err := c.Run(ctx, "agenziaentrate-gov-it/get-page", sandbase.Params{
		"url": "https://www.agenziaentrate.gov.it/portale/-/la-partita-iva-si-apre-online.-al-via-il-nuovo-servizio-per-chi-avvia-un-attivit%C3%A0-artistica-o-professionale",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/agenziaentrate-gov-it/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full URL or path on agenziaentrate.gov.it.  |

## Details

This API extracts structured content from a specific Agenzia delle Entrate portal page or press release. Given a target page URL, it returns the publication's title, subtitle, main body text, and direct links to any attached official documents.

### Use cases

- Extracting full announcement text and official PDF attachments from Italian tax agency press releases.
- Fetching complete article text for items identified through tax agency RSS feeds.
- Archiving published tax guidance pages and official forms for regulatory compliance records.
- Ingesting public tax notices into legal research databases and compliance alert pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/agenziaentrate-gov-it/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.agenziaentrate.gov.it/portale/-/la-partita-iva-si-apre-online.-al-via-il-nuovo-servizio-per-chi-avvia-un-attivit%C3%A0-artistica-o-professionale"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full URL or path on agenziaentrate.gov.it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "Ministero dell’Economia e delle finanze Disponibile sul sito dell’Agenzia delle entrate il nuovo servizio che consente ad artisti e professionisti di aprire ...",
  "document_links": [
    {
      "label": "provvedimento",
      "url": "https://www.agenziaentrate.gov.it/portale/documents/20143/0/AGEDC001_322727_2026_3103.+Provvedimento+del+5+novembre+2026.pdf/cf191a46-ffa7-6a0e-c71f-e36aa323..."
    }
  ],
  "subtitle": "La partita Iva si apre online. Al via il nuovo servizio per chi avvia un’attività artistica o professionale",
  "title": "Comunicato stampa del 3 dicembre 2026",
  "url": "https://www.agenziaentrate.gov.it/portale/-/la-partita-iva-si-apre-online.-al-via-il-nuovo-servizio-per-chi-avvia-un-attivit%C3%A0-artistica-o-professionale"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Main headline or title of the published portal article or press release. |
| `subtitle` | Secondary headline or brief summary text appearing below the title. |
| `body` | Cleaned full-text content of the article or announcement. |
| `document_links[]` | Array of downloadable files, circulars, or decrees linked within the page. |
| `document_links[].label` | Anchor text or label describing the linked document. |
| `document_links[].url` | Direct URL for downloading the document or PDF file. |
| `url` | Target URL on agenziaentrate.gov.it that was processed. |

### Notes

- The request expects a full URL or path string pointing to a valid page on agenziaentrate.gov.it.
- If a page does not contain attachments or downloadable files, `document_links` returns an empty array.
- Target page URLs can be collected upstream using [agenziaentrate-gov-it/list-news-rss](list-news-rss.md) or [agenziaentrate-gov-it/list-regulatory-docs](list-regulatory-docs.md).
- Data comes from Agenzia delle Entrate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/agenziaentrate-gov-it/get-page.json`](../../../catalog/models/agenziaentrate-gov-it/get-page.json) · Store page: https://www.sandbase.ai/model/agenziaentrate-gov-it/get-page
