# Cámara de Diputados LeyesBiblio Law Articles API: pricing, parameters and code examples

`diputados-gob-mx/law-articles` · data API · Cámara de Diputados LeyesBiblio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/c-mara-de-diputados-leyesbiblio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=diputados-gob-mx%2Flaw-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Quote a specific article of a Mexican federal law (LIVA, LISR, CFF, ...) or regulation with its effective-version dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Flaw-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Flaw-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "diputados-gob-mx/law-articles", "article": "1o.-A", "code": "LIVA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('diputados-gob-mx/law-articles', {'article': '1o.-A', 'code': 'LIVA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("diputados-gob-mx/law-articles", {
  "article": "1o.-A",
  "code": "LIVA"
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
	result, err := c.Run(ctx, "diputados-gob-mx/law-articles", sandbase.Params{
		"article": "1o.-A",
		"code": "LIVA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/diputados-gob-mx/law-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string |  | Law code; the consolidated file is https://www.diputados.gob.mx/LeyesBiblio/doc/<CODE upper-cased>.doc. Either `code` or `doc_url` is required. Pattern: ^[A-Za-z0-9_-]{1,40}$.  |
| `limit` | number |  | Articles per page when `article` is not given.  |
| `cursor` | string |  | Continuation cursor from a previous page (ignored when `article` is given). Pattern: ^[0-9]{1,6}$.  |
| `article` | string |  | One article identifier as the law numbers it: `1o.-A`, `1-A`, `9`, `18-J`, `2o.`. Matching ignores case, the `o.` ordinal suffix and punctuation.  |
| `doc_url` | string |  | Exact .doc URL from list_laws (`doc_url`) or law_reforms (`current_text.doc_url`). Either `code` or `doc_url` is required. Pattern: ^https://www\.diputados\.gob\.mx/LeyesBiblio/[A-Za-z0-9_./-]+\.doc$.  |

## Details

This API retrieves article-level text and paragraph-by-paragraph amendment notes for consolidated Mexican federal laws and regulations from the Cámara de Diputados LeyesBiblio repository. Requests require either a short law code or a full LeyesBiblio document URL, with an optional article identifier to target a specific provision. When fetching an entire legal text, results can be paginated sequentially across articles.

### Use cases

- Look up the current consolidated text of a specific legal article such as Article 1o.-A of the LIVA.
- Track chronological reform history and DOF publication dates associated with individual statutory articles.
- Display granular paragraph structures and their inline legislative amendment notes for tax or legal compliance tools.
- Extract full, consolidated texts of federal laws in sequence while bypassing non-permanent transitory provisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/diputados-gob-mx/law-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article": "1o.-A", "code": "LIVA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article` | string | No | One article identifier as the law numbers it: `1o.-A`, `1-A`, `9`, `18-J`, `2o.`. Matching ignores case, the `o.` ordinal suffix and punctuation. |
| `code` | string | No | Law code; the consolidated file is https://www.diputados.gob.mx/LeyesBiblio/doc/<CODE upper-cased>.doc. Either `code` or `doc_url` is required. Pattern: ^[A-Za-z0-9_-]{1,40}$. |
| `cursor` | string | No | Continuation cursor from a previous page (ignored when `article` is given). Pattern: ^[0-9]{1,6}$. |
| `doc_url` | string | No | Exact .doc URL from list_laws (`doc_url`) or law_reforms (`current_text.doc_url`). Either `code` or `doc_url` is required. Pattern: ^https://www\.diputados\.gob\.mx/LeyesBiblio/[A-Za-z0-9_./-]+\.doc$. |
| `limit` | number | No | Articles per page when `article` is not given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_count": 80,
  "articles": [
    {
      "article_id": "1o.-A",
      "index": 1,
      "paragraphs": [
        {
          "notes": [],
          "text": "Artículo 1o.-A.- Están obligados a efectuar la retención del impuesto que se les traslade, los contribuyentes que se ubiquen en alguno de los siguientes supu..."
        }
      ],
      "reform_dates": [
        "1998-12-31"
      ],
      "text": "Artículo 1o.-A.- Están obligados a efectuar la retención del impuesto que se les traslade, los contribuyentes que se ubiquen en alguno de los siguientes supu..."
    }
  ],
  "code": "LIVA",
  "doc_url": "https://www.diputados.gob.mx/LeyesBiblio/doc/LIVA.doc",
  "last_reform_date": "2021-11-12",
  "law_title": "LEY DEL IMPUESTO AL VALOR AGREGADO",
  "observed_at_ms": 1798442455605,
  "transitory_omitted": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_count` | Total number of non-transitory articles contained in the consolidated document. |
| `articles[]` | List of matched law articles containing text, paragraphs, and amendment metadata. |
| `articles[].article_id` | Article identifier as numbered in the source text, such as '1o.-A'. |
| `articles[].index` | Zero-based or sequential numeric position of the article within the document. |
| `articles[].paragraphs[].text` | Raw text content of an individual paragraph or subsection within the article. |
| `articles[].paragraphs[].notes` | List of inline editorial revision notes attached to the paragraph. |
| `articles[].reform_dates` | List of official publication dates in YYYY-MM-DD format on which the article was amended. |
| `last_reform_date` | Date of the most recent reform applied to the consolidated document in YYYY-MM-DD format. |
| `transitory_omitted` | Boolean indicating that transitory provisions (artículos transitorios) are excluded from the output. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the document was processed. |

### Notes

- Either `code` or `doc_url` must be supplied; regulations or files without standardized uppercase codes require a `doc_url` obtained from [diputados-gob-mx/list-laws](list-laws.md).
- The `article` parameter matches case-insensitively and ignores standard punctuation and ordinal markers like `o.` (for example, `1o.-A` and `1-A` resolve identically).
- When querying an entire statute instead of a specific `article`, navigate the text using the `limit` and `cursor` parameters.
- Transitory provisions (`TRANSITORIOS`) at the end of laws are explicitly omitted and will not appear in the returned article lists.
- Data comes from Cámara de Diputados LeyesBiblio and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/diputados-gob-mx/law-articles.json`](../../../catalog/models/diputados-gob-mx/law-articles.json) · Store page: https://www.sandbase.ai/model/diputados-gob-mx/law-articles
