# Brazil Federal Legislation Constitution Text API: pricing, parameters and code examples

`planalto-gov-br/get-constitution` · data API · Brazil Federal Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-federal-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=planalto-gov-br%2Fget-constitution#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading an article (such as Art.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Fget-constitution#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Fget-constitution#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "planalto-gov-br/get-constitution"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('planalto-gov-br/get-constitution', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("planalto-gov-br/get-constitution", {});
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
	result, err := c.Run(ctx, "planalto-gov-br/get-constitution", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/planalto-gov-br/get-constitution` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of articles to return (default 10).  |
| `query` | string |  | Optional accent-insensitive substring search across article text and headings.  |
| `article` | string |  | Optional article number to retrieve (e.g. '1', '5', '37').  |
| `section` | string |  | Section of the 1988 Constitution to search: 'constitution' (main text), 'adct' (Transitional Provisions), or 'all' (default).  |

## Details

This API retrieves articles from Brazil's 1988 Federal Constitution and its Transitional Constitutional Provisions Act (ADCT). You can look up a specific article by number or run accent-insensitive text searches across article text and headings.

### Use cases

- Fetching the full text and heading hierarchy of a specific article, such as Article 5.
- Searching constitutional provisions by topic or keyword across both the main text and transitional provisions.
- Auditing legal citations and referencing exact constitutional language in automated compliance workflows.
- Populating search interfaces for legal research platforms focused on Brazilian federal law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/planalto-gov-br/get-constitution" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article` | string | No | Optional article number to retrieve (e.g. '1', '5', '37'). |
| `limit` | number | No | Maximum number of articles to return (default 10). |
| `query` | string | No | Optional accent-insensitive substring search across article text and headings. |
| `section` | string | No | Section of the 1988 Constitution to search: 'constitution' (main text), 'adct' (Transitional Provisions), or 'all' (default). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "chapter_heading": null,
      "number": "1",
      "section": "constitution",
      "text": "Art. 1º A República Federativa do Brasil, formada pela união indissolúvel dos Estados e Municípios e do Distrito Federal, constitui-se em Estado Democrático ...",
      "title_heading": "TÍTULO I - Dos Princípios Fundamentais"
    }
  ],
  "matched_articles": 434,
  "source_url": "https://www.planalto.gov.br/ccivil_03/constituicao/constituicaocompilado.htm",
  "title": "CONSTITUIÇÃO DA REPÚBLICA FEDERATIVA DO BRASIL DE 1988",
  "total_articles": 434
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of constitutional articles matching the request parameters. |
| `articles[].number` | The article number as a string, such as '1' or '5'. |
| `articles[].section` | The section of the document where the article appears, such as 'constitution' or 'adct'. |
| `articles[].title_heading` | The overarching title heading that contains the article, or null if none. |
| `articles[].chapter_heading` | The chapter heading that groups the article, or null if none. |
| `articles[].text` | The full compiled text of the article, including its paragraphs and items. |
| `matched_articles` | The count of articles matching the search criteria. |
| `source_url` | The official Planalto URL for the compiled text of the Constitution. |
| `total_articles` | The total number of articles indexed in the targeted section. |

### Notes

- The query parameter performs an accent-insensitive substring search across both article text and section headings.
- You can filter articles to just the main Constitution or the ADCT by passing 'constitution' or 'adct' to the section parameter; omitting it defaults to 'all'.
- Result count is governed by the limit parameter, which defaults to 10.
- For ordinary federal statutes or codified laws outside the Constitution, see [planalto-gov-br/get-statute](get-statute.md) and [planalto-gov-br/list-codes](list-codes.md).
- Data comes from Brazil Federal Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/planalto-gov-br/get-constitution.json`](../../../catalog/models/planalto-gov-br/get-constitution.json) · Store page: https://www.sandbase.ai/model/planalto-gov-br/get-constitution
