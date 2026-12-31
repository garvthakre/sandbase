# OpenEdition Article Content API: pricing, parameters and code examples

`openedition/get-article` · data API · OpenEdition · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openedition.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openedition%2Fget-article#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

To read structured bibliographic metadata and text from a journals.openedition.org or books.openedition.org URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openedition/get-article", "url": "https://journals.openedition.org/cybergeo/43688"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openedition/get-article', {'url': 'https://journals.openedition.org/cybergeo/43688'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openedition/get-article", {
  "url": "https://journals.openedition.org/cybergeo/43688"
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
	result, err := c.Run(ctx, "openedition/get-article", sandbase.Params{
		"url": "https://journals.openedition.org/cybergeo/43688",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openedition/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full article or book URL on journals.openedition.org or books.openedition.org.  |

## Details

This API retrieves structured bibliographic metadata and extracted text from academic articles and book chapters hosted on OpenEdition. It requires a single full URL pointing to a publication on journals.openedition.org or books.openedition.org. The output provides Dublin Core and citation metadata alongside the webpage's body text.

### Use cases

- Extracting article abstracts and body text for academic text mining and natural language processing.
- Populating reference management databases with standardized citation fields including author names and ISSN.
- Auditing open access compliance by checking licensing URLs and publication dates across document collections.
- Fetching full-text content and metadata for URLs discovered via [openedition/search-publications](search-publications.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openedition/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://journals.openedition.org/cybergeo/43688"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full article or book URL on journals.openedition.org or books.openedition.org. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "Finance, Olivier"
  ],
  "description": "Les 30 ans de Cybergeo ont été fêtés avec une soixantaine de participant·es lors d’une journée d’étude organisée en mars 2026. “L’intégration des outils d’in...",
  "doi": null,
  "issn": "1278-3366",
  "journal_title": "Cybergeo: European Journal of Geography",
  "language": "fr",
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "published_at": "2026-11-02",
  "publisher": "CNRS-UMR Géographie-cités 8504",
  "text": "Navigation – Plan du site Cybergeo: European Journal of Geography Accueil Vie Scientifique Éditoriaux 30 ans, et après ? Quelques ensei... Chercher Sommaire ...",
  "title": "30 ans, et après ? Quelques enseignements d’une enquête auprès du lectorat de la revue",
  "url": "https://journals.openedition.org/cybergeo/43688"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `authors[]` | Author name string, typically formatted as surname followed by given name. |
| `description` | Abstract or summary text for the article or chapter. |
| `doi` | Digital Object Identifier for the publication, or null if not registered. |
| `issn` | International Standard Serial Number of the journal, formatted with a hyphen. |
| `journal_title` | Full title of the journal or publication source. |
| `language` | Two-letter language code of the publication content, such as 'fr'. |
| `license` | URL pointing to the document's reuse terms or Creative Commons license. |
| `published_at` | Publication date in YYYY-MM-DD format. |
| `publisher` | Name of the research unit, university, or organization that published the work. |
| `text` | Extracted plain text content from the target page. |

### Notes

- The url parameter must be a full HTTP or HTTPS URL hosted on journals.openedition.org or books.openedition.org.
- Fields like doi return null if the source page does not define corresponding metadata tags.
- You can discover publication URLs to pass into this endpoint by querying [openedition/list-oai-records](list-oai-records.md) or [openedition/search-publications](search-publications.md).
- Data comes from OpenEdition and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openedition/get-article.json`](../../../catalog/models/openedition/get-article.json) · Store page: https://www.sandbase.ai/model/openedition/get-article
