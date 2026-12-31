# Poland Tax Portal Article Details API: pricing, parameters and code examples

`podatki-gov-pl/get-article` · data API · Poland Tax Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-tax-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=podatki-gov-pl%2Fget-article#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full Polish Ministry of Finance announcement or tax guidance document.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "podatki-gov-pl/get-article", "url": "https://www.podatki.gov.pl/aktualnosci/wygaszanie-starych-adresow-wykazu-podatnikow-vat-111226"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('podatki-gov-pl/get-article', {'url': 'https://www.podatki.gov.pl/aktualnosci/wygaszanie-starych-adresow-wykazu-podatnikow-vat-111226'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("podatki-gov-pl/get-article", {
  "url": "https://www.podatki.gov.pl/aktualnosci/wygaszanie-starych-adresow-wykazu-podatnikow-vat-111226"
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
	result, err := c.Run(ctx, "podatki-gov-pl/get-article", sandbase.Params{
		"url": "https://www.podatki.gov.pl/aktualnosci/wygaszanie-starych-adresow-wykazu-podatnikow-vat-111226",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/podatki-gov-pl/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Canonical https://www.podatki.gov.pl/... URL.  |

## Details

This API retrieves the full content and metadata for a specific article or announcement published on the Polish tax portal (podatki.gov.pl). It requires a single canonical URL pointing to an article page on the portal. The response returns the article title, publication date, full body text, and canonical URL.

### Use cases

- Ingesting full-text Ministry of Finance tax announcements into internal compliance knowledge bases.
- Fetching full article content for URLs discovered through the news list API.
- Archiving official guidance on Polish tax portal infrastructure and VAT registry changes.
- Extracting official statements for automated legal review and tax policy monitoring workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/podatki-gov-pl/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.podatki.gov.pl/aktualnosci/wygaszanie-starych-adresow-wykazu-podatnikow-vat-111226"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Canonical https://www.podatki.gov.pl/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "Informujemy, że przystąpiliśmy do wygaszania starych adresów Wykazu Podatników VAT:\n\nhttps://wl-api.mf.gov.pl\n\nhttps://wl-test.mf.gov.pl\n\nhttps://plikplaski....",
  "published_date": "11.12.2026",
  "title": "Wygaszanie starych adresów Wykazu Podatników VAT",
  "url": "https://www.podatki.gov.pl/aktualnosci/wygaszanie-starych-adresow-wykazu-podatnikow-vat-111226"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body` | The full text content of the article, including raw text, line breaks, and embedded URLs. |
| `published_date` | The publication date of the article as displayed on the portal, formatted as DD.MM.YYYY. |
| `title` | The headline or title of the tax news announcement or guidance document. |
| `url` | The canonical URL of the target article on podatki.gov.pl. |

### Notes

- The input `url` must be a complete canonical HTTPS URL from podatki.gov.pl.
- Dates in `published_date` follow the Polish day-month-year convention separated by periods (DD.MM.YYYY).
- Article URLs can be discovered in bulk using [podatki-gov-pl/list-news](list-news.md).
- Data comes from Poland Tax Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/podatki-gov-pl/get-article.json`](../../../catalog/models/podatki-gov-pl/get-article.json) · Store page: https://www.sandbase.ai/model/podatki-gov-pl/get-article
