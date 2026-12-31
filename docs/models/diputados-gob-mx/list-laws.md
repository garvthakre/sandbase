# Cámara de Diputados LeyesBiblio Federal Laws API: pricing, parameters and code examples

`diputados-gob-mx/list-laws` · data API · Cámara de Diputados LeyesBiblio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/c-mara-de-diputados-leyesbiblio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=diputados-gob-mx%2Flist-laws#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Mexican federal laws and regulations using query and kind filters to retrieve statute codes, publication dates, and consolidated document links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Flist-laws#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Flist-laws#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "diputados-gob-mx/list-laws"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('diputados-gob-mx/list-laws', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("diputados-gob-mx/list-laws", {});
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
	result, err := c.Run(ctx, "diputados-gob-mx/list-laws", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/diputados-gob-mx/list-laws` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | `leyes`: federal laws in force (index.htm). `reglamentos`: regulations of federal laws in force (regla.htm).  |
| `query` | string |  | Optional substring matched case- and accent-insensitively against the title and the code. Omit for the whole catalogue.  |

## Details

This API lists Mexican federal laws and federal regulations currently in force from the LeyesBiblio catalogue. It accepts optional parameters to toggle between primary laws and regulations via `kind` and to filter items using a case- and accent-insensitive search string via `query`. The response provides law codes, official publication and reform dates, and links to consolidated documents.

### Use cases

- Look up the unique law code needed to query article text or reform records for a specific Mexican federal statute.
- Search the federal legal registry by title keywords to verify whether a statute or regulation is in force.
- Retrieve direct URLs for consolidated federal legislation in PDF and DOC formats.
- Check the date of the most recent reform published in the Official Journal of the Federation (DOF) for an active law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/diputados-gob-mx/list-laws" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | `leyes`: federal laws in force (index.htm). `reglamentos`: regulations of federal laws in force (regla.htm). |
| `query` | string | No | Optional substring matched case- and accent-insensitively against the title and the code. Omit for the whole catalogue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 322,
  "kind": "leyes",
  "laws": [
    {
      "code": "cpeum",
      "doc_url": "https://www.diputados.gob.mx/LeyesBiblio/doc/CPEUM.doc",
      "dof_last_reform": "2026-10-07",
      "dof_published": "1917-02-05",
      "mobile_pdf_url": "https://www.diputados.gob.mx/LeyesBiblio/pdf_mov/Constitucion_Politica.pdf",
      "ordinal": 1,
      "pdf_url": "https://www.diputados.gob.mx/LeyesBiblio/pdf/CPEUM.pdf",
      "reform_history_url": "https://www.diputados.gob.mx/LeyesBiblio/ref/cpeum.htm",
      "title": "CONSTITUCI�N Pol�tica de los Estados Unidos Mexicanos",
      "versions": []
    }
  ],
  "observed_at_ms": 1798437457144,
  "query": null,
  "source_url": "https://www.diputados.gob.mx/LeyesBiblio/index.htm",
  "total_rows": 322
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of legal records returned in the response. |
| `kind` | The category of legislation returned, either `leyes` for federal laws or `reglamentos` for regulations. |
| `laws[].code` | Short alphanumeric identifier for the law, used to query related article and reform endpoints (empty for regulations). |
| `laws[].title` | The official title of the law or regulation. |
| `laws[].dof_published` | The initial publication date in the Official Journal of the Federation (DOF) in YYYY-MM-DD format. |
| `laws[].dof_last_reform` | The date of the most recent reform published in the Official Journal of the Federation (DOF) in YYYY-MM-DD format. |
| `laws[].pdf_url` | Direct URL to download the consolidated text as a standard PDF document. |
| `laws[].doc_url` | Direct URL to download the consolidated text in Microsoft Word DOC format. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the catalogue data was observed. |

### Notes

- Omit the `query` parameter to return the entire catalogue for the selected `kind`.
- Regulations (`kind: "reglamentos"`) do not have assigned `code` values or `dof_last_reform` dates.
- Use the returned `code` as the identifier when requesting data from [diputados-gob-mx/law-reforms](law-reforms.md) or [diputados-gob-mx/law-articles](law-articles.md).
- Data comes from Cámara de Diputados LeyesBiblio and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/diputados-gob-mx/list-laws.json`](../../../catalog/models/diputados-gob-mx/list-laws.json) · Store page: https://www.sandbase.ai/model/diputados-gob-mx/list-laws
