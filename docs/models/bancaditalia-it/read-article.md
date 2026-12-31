# Banca d'Italia Article Content API: pricing, parameters and code examples

`bancaditalia-it/read-article` · data API · Banca d'Italia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banca-d-italia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bancaditalia-it%2Fread-article#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To read the full text and download links of a Banca d'Italia news article or publication page returned by list_news or pasted directly.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Fread-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Fread-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bancaditalia-it/read-article", "url": "https://www.bancaditalia.it/media/notizia/an-energy-poverty-indicator-developed-by-banca-d-italia-researchers-to-become-part-of-istat-s-official-statistics?com.dotmarketing.htmlpage.language=1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bancaditalia-it/read-article', {'url': 'https://www.bancaditalia.it/media/notizia/an-energy-poverty-indicator-developed-by-banca-d-italia-researchers-to-become-part-of-istat-s-official-statistics?com.dotmarketing.htmlpage.language=1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bancaditalia-it/read-article", {
  "url": "https://www.bancaditalia.it/media/notizia/an-energy-poverty-indicator-developed-by-banca-d-italia-researchers-to-become-part-of-istat-s-official-statistics?com.dotmarketing.htmlpage.language=1"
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
	result, err := c.Run(ctx, "bancaditalia-it/read-article", sandbase.Params{
		"url": "https://www.bancaditalia.it/media/notizia/an-energy-poverty-indicator-developed-by-banca-d-italia-researchers-to-become-part-of-istat-s-official-statistics?com.dotmarketing.htmlpage.language=1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bancaditalia-it/read-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full www.bancaditalia.it article or publication URL. Pattern: ^https?://(www\.)?bancaditalia\.it/.+.  |

## Details

This API extracts the full text, metadata, and attachment links from a specified Banca d'Italia web page, such as a news article, press release, speech, or publication. It requires a single complete `bancaditalia.it` URL as input. The endpoint returns the parsed title, publication date, plain-text body, summary, and any associated file download links.

### Use cases

- Ingesting full press releases discovered via the news listing endpoint into a search index.
- Extracting plain text from central bank speeches for automated sentiment or policy analysis.
- Archiving official research announcements and technical notes into an internal document repository.
- Collecting direct download URLs for PDF documents and reports attached to official releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bancaditalia-it/read-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.bancaditalia.it/media/notizia/an-energy-poverty-indicator-developed-by-banca-d-italia-researchers-to-become-part-of-istat-s-official-statistics?com.dotmarketing.htmlpage.language=1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full www.bancaditalia.it article or publication URL. Pattern: ^https?://(www\.)?bancaditalia\.it/.+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [],
  "body": "From 1 January 2027, the Italian National Institute of Statistics (Istat) will adopt the energy poverty indicator developed in 2014 by researchers at Banca d...",
  "category": null,
  "published_date": "16 December 2026",
  "summary": "From 1 January 2027, the Italian National Institute of Statistics (Istat) will adopt the energy poverty indicator developed in 2014 by researchers at Banca d...",
  "title": "An energy poverty indicator developed by Banca d'Italia researchers to become part of Istat's official statistics",
  "url": "https://www.bancaditalia.it/media/notizia/an-energy-poverty-indicator-developed-by-banca-d-italia-researchers-to-become-part-of-istat-s-official-statistics/?..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attachments` | An array of download URLs for documents or PDF files attached to the publication, which is empty if none exist. |
| `body` | The main plain-text body content of the article or publication. |
| `category` | The thematic category or classification assigned to the article, or null if omitted. |
| `published_date` | The publication date of the page as formatted text, such as '16 December 2026'. |
| `summary` | The introductory summary or meta description text for the publication. |
| `title` | The main headline or document title of the extracted page. |
| `url` | The URL of the processed page. |

### Notes

- The `url` parameter must be a full URL matching the pattern `^https?://(www\.)?bancaditalia\.it/.+`.
- Article URLs can be discovered programmatically using [bancaditalia-it/list-news](list-news.md).
- If an article has no supplementary files or explicit category, `attachments` returns an empty array and `category` returns `null`.
- Data comes from Banca d'Italia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bancaditalia-it/read-article.json`](../../../catalog/models/bancaditalia-it/read-article.json) · Store page: https://www.sandbase.ai/model/bancaditalia-it/read-article
