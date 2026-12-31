# Brazil Federal Legislation Statute Text API: pricing, parameters and code examples

`planalto-gov-br/get-statute` · data API · Brazil Federal Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-federal-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=planalto-gov-br%2Fget-statute#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text or a specific article of a Brazilian federal law, complementary law, decree, provisional measure, or code from its planalto.gov.br URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Fget-statute#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Fget-statute#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "planalto-gov-br/get-statute", "url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Lei/L15321.htm"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('planalto-gov-br/get-statute', {'url': 'https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Lei/L15321.htm'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("planalto-gov-br/get-statute", {
  "url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Lei/L15321.htm"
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
	result, err := c.Run(ctx, "planalto-gov-br/get-statute", sandbase.Params{
		"url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Lei/L15321.htm",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/planalto-gov-br/get-statute` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full planalto.gov.br/ccivil_03/ statute URL or path under /ccivil_03/ (e.g. 'https://www.planalto.gov.br/ccivil_03/LEIS/LCP/lcp241.htm' or 'LEIS/L8078.htm').  |
| `article` | string |  | Optional article number to extract (e.g. '1', '5', '186').  |
| `max_articles` | number |  | Maximum number of articles to return (default 50).  |

## Details

This API extracts structured text from Brazilian federal legislative acts hosted on planalto.gov.br. It requires a target statute URL or relative path under `/ccivil_03/` and returns metadata, preamble text, and parsed articles. Users can optionally request a specific article number or cap the total number of returned articles.

### Use cases

- Extracting a specific article from a federal law or provisional measure for legal citation.
- Parsing newly promulgated legislative acts into structured JSON for automated compliance monitoring.
- Ingesting federal decrees and complementary laws into searchable internal legal databases.
- Displaying legislative preambles and official summaries alongside act titles in research tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/planalto-gov-br/get-statute" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Lei/L15321.htm"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article` | string | No | Optional article number to extract (e.g. '1', '5', '186'). |
| `max_articles` | number | No | Maximum number of articles to return (default 50). |
| `url` | string | Yes | Full planalto.gov.br/ccivil_03/ statute URL or path under /ccivil_03/ (e.g. 'https://www.planalto.gov.br/ccivil_03/LEIS/LCP/lcp241.htm' or 'LEIS/L8078.htm'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "number": "1",
      "text": "Art. 1º São estabelecidas, em cumprimento ao disposto no art. 165, § 2º, da Constituição e na Lei Complementar nº 101, de 4 de maio de 2000, as diretrizes or..."
    }
  ],
  "compiled_url": null,
  "preamble": "Dispõe sobre as diretrizes para a elaboração e a execução da Lei Orçamentária de 2026 e dá outras providências.\nO PRESIDENTE DA REPÚBLICA Faço saber que o Co...",
  "source_url": "https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Lei/L15321.htm",
  "summary": "(Promulgação partes vetadas)",
  "title": "LEI Nº 15.321, DE 31 DE DEZEMBRO DE 2025",
  "total_articles": 198
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official heading and designation of the act, including its type, number, and date. |
| `summary` | The legislative summary (ementa) or publication note describing the act or veto promulgations. |
| `preamble` | The opening statement and introductory enactment text preceding the first article. |
| `source_url` | The full planalto.gov.br URL used to fetch the statute document. |
| `compiled_url` | URL to the consolidated or compiled version of the legislation, or null if not available. |
| `total_articles` | The total count of articles identified within the statute document. |
| `articles[]` | List of parsed article objects matching the query criteria. |
| `articles[].number` | The identifier of the article as a string, such as '1', '2', or '3'. |
| `articles[].text` | The full text content of the specified article, including paragraphs and subparagraphs. |

### Notes

- The `url` input accepts either a full URL starting with `https://www.planalto.gov.br/ccivil_03/` or a relative path relative to `/ccivil_03/`.
- By default, the response returns up to 50 articles unless adjusted using the `max_articles` parameter.
- You can isolate a single article by passing its numeral to the `article` parameter.
- To find valid act URLs to feed into this endpoint, use [planalto-gov-br/list-acts](list-acts.md) or [planalto-gov-br/list-codes](list-codes.md).
- Data comes from Brazil Federal Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/planalto-gov-br/get-statute.json`](../../../catalog/models/planalto-gov-br/get-statute.json) · Store page: https://www.sandbase.ai/model/planalto-gov-br/get-statute
