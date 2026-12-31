# Italian Official Gazette Act Details API: pricing, parameters and code examples

`gazzettaufficiale-it/get-act` · data API · Italian Official Gazette · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/italian-official-gazette.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gazzettaufficiale-it%2Fget-act#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Extracting the official metadata and full legal text of an act published in Gazzetta Ufficiale.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gazzettaufficiale-it%2Fget-act#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gazzettaufficiale-it%2Fget-act#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gazzettaufficiale-it/get-act", "url": "https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gazzettaufficiale-it/get-act', {'url': 'https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gazzettaufficiale-it/get-act", {
  "url": "https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG"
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
	result, err := c.Run(ctx, "gazzettaufficiale-it/get-act", sandbase.Params{
		"url": "https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gazzettaufficiale-it/get-act` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full Gazzetta Ufficiale ELI act URL (e.g. 'https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG').  |

## Details

This API retrieves the full text and metadata of a specific Italian legal act published in the Gazzetta Ufficiale. It requires a complete European Legislation Identifier (ELI) URL as its sole input parameter. The response contains standard ELI metadata—including document classification and publication dates—alongside the complete Italian text of the law.

### Use cases

- Archiving the full Italian legal text of presidential decrees and ministerial orders for legal compliance.
- Extracting official enactment and publication dates to establish legal enforcement timelines.
- Populating legal research databases with structured act metadata and raw body text.
- Resolving an ELI URL to verify an act's national local identifier and publisher details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gazzettaufficiale-it/get-act" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full Gazzetta Ufficiale ELI act URL (e.g. 'https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "IL PRESIDENTE DELLA REPUBBLICA Visto l'articolo 87 della Costituzione; Vista la legge 25 marzo 1985, n. 121, recante ratifica ed esecuzione dell'accordo, con...",
  "date_document": "2026-07-16",
  "date_publication": "2026-12-17",
  "id_local": "26G00250",
  "publisher": "http://www.ipzs.it",
  "type_document": "DECRETO_DEL_PRESIDENTE_DELLA_REPUBBLICA",
  "url": "https://www.gazzettaufficiale.it/eli/id/2026/12/17/26G00250/SG"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | The full verbatim text of the act in Italian. |
| `date_document` | The official signing or enactment date of the document in YYYY-MM-DD format. |
| `date_publication` | The official publication date in the Gazzetta Ufficiale in YYYY-MM-DD format. |
| `id_local` | The national administrative identifier assigned to the act (such as the redactional number). |
| `publisher` | The web address of the official publishing body. |
| `type_document` | The legal classification of the document, such as DECRETO_DEL_PRESIDENTE_DELLA_REPUBBLICA. |
| `url` | The full Gazzetta Ufficiale European Legislation Identifier (ELI) URL of the document. |

### Notes

- The input url must be a valid, fully qualified Gazzetta Ufficiale ELI act URL (for example, starting with https://www.gazzettaufficiale.it/eli/id/).
- Dates are returned as ISO 8601 strings in YYYY-MM-DD format.
- To discover act ELI URLs for recent gazette editions, use [gazzettaufficiale-it/list-latest-acts](list-latest-acts.md) or [gazzettaufficiale-it/get-issue](get-issue.md).
- Data comes from Italian Official Gazette and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gazzettaufficiale-it/get-act.json`](../../../catalog/models/gazzettaufficiale-it/get-act.json) · Store page: https://www.sandbase.ai/model/gazzettaufficiale-it/get-act
