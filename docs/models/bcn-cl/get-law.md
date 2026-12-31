# LeyChile Law Details API: pricing, parameters and code examples

`bcn-cl/get-law` · data API · LeyChile · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/leychile.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcn-cl%2Fget-law#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the official text and metadata of a specific Chilean statute from bcn.cl/leychile/navegar?idNorma=...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcn-cl%2Fget-law#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcn-cl%2Fget-law#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcn-cl/get-law", "id_norma": "1140340"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcn-cl/get-law', {'id_norma': '1140340'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcn-cl/get-law", {
  "id_norma": "1140340"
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
	result, err := c.Run(ctx, "bcn-cl/get-law", sandbase.Params{
		"id_norma": "1140340",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcn-cl/get-law` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id_norma` | string | yes | Numeric LeyChile norm ID (e.g. 1140340, 242302) or a bcn.cl/leychile/navegar?idNorma=... URL.  |

## Details

This API retrieves the full metadata, summary, and statutory body text of a Chilean legal norm. It accepts either a numeric LeyChile norm ID or a standard Biblioteca del Congreso Nacional (BCN) URL. Responses include information about the issuing organisms, publication source, section counts, and standard law identifiers.

### Use cases

- Extracting the complete statutory text of a specific Chilean law for legal research or archiving.
- Resolving BCN LeyChile URLs into structured metadata and plaintext summaries.
- Identifying the issuing ministries and organisms associated with a particular law or decree.
- Tracking section counts and official law labels for compliance and legal cataloging systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcn-cl/get-law" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id_norma": "1140340"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id_norma` | string | Yes | Numeric LeyChile norm ID (e.g. 1140340, 242302) or a bcn.cl/leychile/navegar?idNorma=... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://nuevo.leychile.cl/servicios/Navegar/get_norma_json?idNorma=1140340",
  "body_text": "LEY NÚM. 21.200MODIFICA EL CAPÍTULO XV DE LA CONSTITUCIÓN POLÍTICA DE LA REPÚBLICA Teniendo presente que el H. Congreso Nacional ha dado su aprobación al sig...",
  "id_norma": "1140340",
  "norm_label": "Ley-21200",
  "organisms": [
    "MINISTERIO SECRETARÍA GENERAL DE LA PRESIDENCIA"
  ],
  "section_count": 3,
  "source": "Diario Oficial",
  "summary": "La presente ley modifica el Capítulo XV de la Constitución Política, sobre Reforma de la Constitución, establecida en el Decreto 100 de 2005, del Ministerio ...",
  "title": "MODIFICA EL CAPÍTULO XV DE LA CONSTITUCIÓN POLÍTICA DE LA REPÚBLICA",
  "url": "https://www.bcn.cl/leychile/navegar?idNorma=1140340"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id_norma` | The unique numeric identifier assigned to the norm within the LeyChile system. |
| `norm_label` | The formal cataloging label for the norm, such as 'Ley-21200'. |
| `title` | The official title or subject heading of the statute. |
| `summary` | A brief synopsis explaining the purpose and modifications introduced by the law. |
| `body_text` | The complete raw text of the statute. |
| `organisms[]` | The government ministries or state entities responsible for promulgating the statute. |
| `section_count` | The total number of formal sections or divisions contained in the norm. |
| `source` | The official publication source, typically the Diario Oficial. |
| `url` | The canonical BCN portal URL for viewing the statute in a web browser. |
| `api_url` | The direct LeyChile service URL used to fetch the raw norm data. |

### Notes

- The `id_norma` parameter accepts either a bare numeric ID (such as '1140340') or a full URL in the format 'https://www.bcn.cl/leychile/navegar?idNorma=1140340'.
- If you need to discover norm IDs by keyword, date, or subject matter first, use [bcn-cl/search-laws](search-laws.md).
- The `body_text` field contains plain text without HTML formatting.
- Data comes from LeyChile and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcn-cl/get-law.json`](../../../catalog/models/bcn-cl/get-law.json) · Store page: https://www.sandbase.ai/model/bcn-cl/get-law
