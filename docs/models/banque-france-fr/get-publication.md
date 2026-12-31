# Banque de France Publication Details API: pricing, parameters and code examples

`banque-france-fr/get-publication` · data API · Banque de France · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banque-de-france.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banque-france-fr%2Fget-publication#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the full text, tables and PDF downloads of a specific Banque de France publication or statistics page URL or publication slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Fget-publication#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Fget-publication#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banque-france-fr/get-publication", "url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banque-france-fr/get-publication', {'url': 'https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banque-france-fr/get-publication", {
  "url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran"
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
	result, err := c.Run(ctx, "banque-france-fr/get-publication", sandbase.Params{
		"url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banque-france-fr/get-publication` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full banque-france.fr publication or statistics page URL (e.g. https://www.banque-france.fr/fr/statistiques/taux-et-cours/taux-dusure-2026-q4) or English publication slug (e.g. system-wide-stress-test-december-2026).…  |

## Details

This endpoint retrieves the full content of a Banque de France publication or statistics release page. It requires either a complete banque-france.fr URL or an English publication slug. The response includes article text, publication metadata, embedded tables, and direct links to downloadable attachments.

### Use cases

- Extracting the full text and metadata of central bank research papers or blog posts.
- Locating and downloading PDF or ZIP attachments linked within statistical announcements.
- Monitoring official regulatory releases such as quarterly French usury rate notices.
- Ingesting structured tables and publications into an automated economic research pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banque-france-fr/get-publication" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full banque-france.fr publication or statistics page URL (e.g. https://www.banque-france.fr/fr/statistiques/taux-et-cours/taux-dusure-2026-q4) or English publication slug (e.g. system-wide-stress-test-december-2026). Pages not yet published return not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [
    {
      "extension": "pdf",
      "title": "Banerjee et al., 2026",
      "url": "https://www.bis.org/publications/bulletin-131-energy-shocks-and-inflation-challenges-monetary-policy.pdf"
    }
  ],
  "body": "How did the markets initially react to the war in Iran?\n\nOn 27 February 2026, the United States and Israel launched Operation Epic Fury against Iran. As soon...",
  "canonical_url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran",
  "description": "Post No. 475. On 27 February 2026, the United States and Israel launched Operation Epic Fury against Iran. While markets initially viewed the conflict throug...",
  "format": "Economic and financial publications",
  "language": "en",
  "page_type": "publication",
  "published_date": "28th of December 2026",
  "source_url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran",
  "sub_format": "Blog post",
  "tables": [],
  "title": "How have markets revised their perception of the war in Iran?",
  "url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary headline or title of the publication. |
| `published_date` | The publication date string as formatted on the webpage (for example, "28th of December 2026"). |
| `format` | The broad publication category, such as "Economic and financial publications". |
| `sub_format` | The specific document type or sub-category, such as "Blog post". |
| `body` | The main text content of the article or statistical release. |
| `attachments[].title` | The descriptive label of the downloadable attachment, often indicating file format and size. |
| `attachments[].extension` | The file type extension of the attachment, such as "pdf". |
| `attachments[].url` | The direct URL to download the attached file. |
| `tables` | A list of structured data tables extracted from the release page. |

### Notes

- The url parameter accepts either an absolute banque-france.fr page URL or a standalone English publication slug.
- Unpublished or invalid URLs return a not_found response.
- To browse available report links and slugs before querying this endpoint, use [banque-france-fr/list-publications](list-publications.md).
- Data comes from Banque de France and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banque-france-fr/get-publication.json`](../../../catalog/models/banque-france-fr/get-publication.json) · Store page: https://www.sandbase.ai/model/banque-france-fr/get-publication
