# SAT Mexico Topic Search API: pricing, parameters and code examples

`sat-gob-mx/search` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you have a topic (IVA, CFDI, pagos, retenciones, RFC, fronteriza) and need the slug or entity of the page that covers it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/search", "query": "pagos"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/search', {'query': 'pagos'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/search", {
  "query": "pagos"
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
	result, err := c.Run(ctx, "sat-gob-mx/search", sandbase.Params{
		"query": "pagos",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Keyword or phrase; matched case-insensitively against page titles and metadata words.  |

## Details

The SAT Mexico Search API returns relevant pages, procedures, and mini-sites from Mexico's tax authority portal that match a search term. It requires a single `query` string matched case-insensitively against page titles and metadata keywords. Responses include page titles, identifiers, categorization types, and direct URLs.

### Use cases

- Find procedure slugs for specific topics like CFDI or invoice complements to retrieve details from the tramite endpoint.
- Locate official Mexican tax regime pages relevant to specific economic activities.
- Link accounting software users directly to official SAT portal guides and payment receipt instructions.
- Verify the existence of official tax forms and procedures related to specific fiscal obligations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "pagos"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Keyword or phrase; matched case-insensitively against page titles and metadata words. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "country": "MX",
  "language": "es",
  "observed_at_ms": 1798473529852,
  "query": "pagos",
  "results": [
    {
      "entity": null,
      "id": "15",
      "slug": "complemento-recepcion-de-pagos",
      "taxpayer_key": null,
      "taxpayer_type": null,
      "title": "Complemento Recepción de pagos",
      "type": "tramite",
      "url": "https://www.sat.gob.mx/portal/public/tramites/complemento-recepcion-de-pagos"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matching records returned in the response. |
| `country` | Two-letter ISO country code representing the content jurisdiction (MX). |
| `language` | Two-letter language code of the indexed portal content (es). |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the query was processed. |
| `query` | The search term or phrase supplied in the request. |
| `results[]` | List of portal content items matching the query. |
| `results[].id` | Unique numeric or alphanumeric record identifier for the portal page. |
| `results[].slug` | URL path segment identifying the resource, used as an input parameter in detail endpoints. |
| `results[].title` | Official title of the tax procedure, regime, or information page. |
| `results[].type` | Portal content classification, such as tramite for administrative procedures. |

### Notes

- The search query performs case-insensitive substring and keyword matching across titles and internal metadata.
- An empty `results` array with a `count` of `0` indicates no content matched the search term.
- Procedure slugs with `type: "tramite"` can be passed to [sat-gob-mx/tramite](tramite.md), and regime slugs can be inspected using [sat-gob-mx/regimen](regimen.md).
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/search.json`](../../../catalog/models/sat-gob-mx/search.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/search
