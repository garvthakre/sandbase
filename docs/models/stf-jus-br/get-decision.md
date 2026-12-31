# Brazil Supreme Federal Court Decision Details API: pricing, parameters and code examples

`stf-jus-br/get-decision` · data API · Brazil Supreme Federal Court · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-supreme-federal-court.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stf-jus-br%2Fget-decision#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Fetching the full ementa, decision text, citations, and PDF links for a specific STF record ID returned by search_jurisprudence or list_sumulas.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stf-jus-br%2Fget-decision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stf-jus-br%2Fget-decision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stf-jus-br/get-decision", "id": "seq-sumula823"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stf-jus-br/get-decision', {'id': 'seq-sumula823'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stf-jus-br/get-decision", {
  "id": "seq-sumula823"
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
	result, err := c.Run(ctx, "stf-jus-br/get-decision", sandbase.Params{
		"id": "seq-sumula823",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stf-jus-br/get-decision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | STF jurisprudence document ID (e.g. sjur581461 or seq-sumula823).  |

## Details

This API retrieves full metadata and text content for a single jurisprudence or precedent document from the Brazil Supreme Federal Court (STF). It requires a specific STF document identifier, such as a judgment or súmula sequence ID. The returned payload includes dates, presiding bodies, cited statutory references, and the full decision or statement text.

### Use cases

- Retrieving the full text and rationale of a ruling discovered through search queries.
- Extracting cited statutory articles to map legal references across constitutional decisions.
- Displaying complete binding precedent text within internal legal research tools.
- Verifying official judgment and publication dates for compliance tracking and filing deadlines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stf-jus-br/get-decision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "seq-sumula823"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | STF jurisprudence document ID (e.g. sjur581461 or seq-sumula823). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base": "sumulas",
  "dje_url": null,
  "id": "seq-sumula823",
  "inteiro_teor_url": null,
  "julgamento_data": "2025-09-26",
  "legislacao_citada": "Constituição Federal, art. 103-A. Decreto-Lei nº 2.848/1940, art. 83, I. Lei nº 7.210/1984, art. 112, I e V. Lei nº 11.343/2006, art. 33, § 4º. Lei nº 11.417...",
  "orgao_julgador": "Tribunal Pleno",
  "process_class": null,
  "publicacao_data": "2025-10-01",
  "relator": null,
  "source_url": "https://jurisprudencia.stf.jus.br/api/search/search",
  "text": "O tráfico privilegiado (art. 33, § 4º, da Lei 11.343/2006) não configura crime hediondo, afastando-se a aplicação dos parâmetros mais rigorosos de progressão...",
  "title": "Súmula vinculante 63",
  "url": "https://jurisprudencia.stf.jus.br/pages/search/seq-sumula823/false"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique STF jurisprudence document identifier passed in the request. |
| `title` | The title or precedent designation, such as the binding súmula number. |
| `text` | The full text, thesis, or ementa of the court decision or precedent. |
| `base` | The STF repository category where the record is indexed, such as sumulas. |
| `julgamento_data` | The date the decision was rendered by the court, in YYYY-MM-DD format. |
| `publicacao_data` | The date the decision was published in the official gazette, in YYYY-MM-DD format. |
| `orgao_julgador` | The judicial body within the court that decided the matter, such as Tribunal Pleno. |
| `legislacao_citada` | Plain text listing constitutional articles, laws, and decrees cited in the document. |
| `url` | Direct URL to the public STF jurisprudence search portal page for the record. |

### Notes

- Use identifiers obtained from [stf-jus-br/search-jurisprudence](search-jurisprudence.md) or [stf-jus-br/list-sumulas](list-sumulas.md) for the id parameter.
- Dates follow the YYYY-MM-DD format.
- Fields such as relator, process_class, dje_url, and inteiro_teor_url may return null depending on whether the record represents an individual case or a collective súmula.
- Data comes from Brazil Supreme Federal Court and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stf-jus-br/get-decision.json`](../../../catalog/models/stf-jus-br/get-decision.json) · Store page: https://www.sandbase.ai/model/stf-jus-br/get-decision
