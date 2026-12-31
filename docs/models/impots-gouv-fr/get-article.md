# impots.gouv.fr Article Details API: pricing, parameters and code examples

`impots-gouv-fr/get-article` · data API · impots.gouv.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/impots-gouv-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=impots-gouv-fr%2Fget-article#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text, breadcrumbs, publication date, and PDF links of a specific impots.gouv.fr article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=impots-gouv-fr%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=impots-gouv-fr%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "impots-gouv-fr/get-article", "url": "https://www.impots.gouv.fr/particulier/plusieurs-taux-de-tva"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('impots-gouv-fr/get-article', {'url': 'https://www.impots.gouv.fr/particulier/plusieurs-taux-de-tva'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("impots-gouv-fr/get-article", {
  "url": "https://www.impots.gouv.fr/particulier/plusieurs-taux-de-tva"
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
	result, err := c.Run(ctx, "impots-gouv-fr/get-article", sandbase.Params{
		"url": "https://www.impots.gouv.fr/particulier/plusieurs-taux-de-tva",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/impots-gouv-fr/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full www.impots.gouv.fr URL or site-relative path starting with '/'.  |
| `max_chars` | number |  | Maximum characters of body_text to return.  |

## Details

The impots.gouv.fr Get Article API extracts structured content from tax guidance and news pages hosted on impots.gouv.fr. It accepts a target page URL or relative path along with an optional character limit, returning the article's title, body text, breadcrumbs, publication metadata, and linked PDF documents.

### Use cases

- Extracting the full text of a French tax regulation article for local archiving or indexing.
- Collecting direct download links for tax forms and PDF documents referenced within an official guide.
- Capturing publication and update dates to verify the currency of specific tax guidance.
- Parsing navigation breadcrumbs to classify retrieved tax articles into topic hierarchies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/impots-gouv-fr/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.impots.gouv.fr/particulier/plusieurs-taux-de-tva"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Maximum characters of body_text to return. |
| `url` | string | Yes | Full www.impots.gouv.fr URL or site-relative path starting with '/'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Pour consulter votre situation fiscale personnelle (vos déclarations, avis, paiements...), veuillez vous connecter : Connexion à mon espace Finances publique...",
  "breadcrumbs": [],
  "pdf_links": [],
  "published_info": null,
  "title": "Le site impots.gouv.fr est actuellement en maintenance.",
  "url": "https://www.impots.gouv.fr/particulier/plusieurs-taux-de-tva"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline or page title extracted from the document. |
| `body_text` | The extracted plain text content of the article body, truncated if max_chars is specified. |
| `url` | The canonical or requested URL of the article on impots.gouv.fr. |
| `breadcrumbs` | A list representing the site navigation hierarchy for the article, empty if unavailable. |
| `pdf_links` | A list of URLs pointing to PDF documents embedded or referenced within the article. |
| `published_info` | Publication or revision date metadata for the page, or null if not detected. |

### Notes

- The url parameter accepts either an absolute URL starting with 'https://www.impots.gouv.fr' or a relative path starting with '/'.
- Use max_chars to constrain the character count of body_text to prevent oversized text payloads.
- Article URLs can be discovered using [impots-gouv-fr/search-guidance](search-guidance.md) or [impots-gouv-fr/list-news](list-news.md).
- Data comes from impots.gouv.fr and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/impots-gouv-fr/get-article.json`](../../../catalog/models/impots-gouv-fr/get-article.json) · Store page: https://www.sandbase.ai/model/impots-gouv-fr/get-article
