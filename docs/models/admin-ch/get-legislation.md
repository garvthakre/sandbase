# Fedlex Legislation Details API: pricing, parameters and code examples

`admin-ch/get-legislation` · data API · Fedlex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fedlex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=admin-ch%2Fget-legislation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving SR classification, effective dates, enforcement status, and official German/French/Italian/English/Romansh titles for a known Fedlex ELI identifier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=admin-ch%2Fget-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=admin-ch%2Fget-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "admin-ch/get-legislation", "eli": "eli/cc/1999/404"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('admin-ch/get-legislation', {'eli': 'eli/cc/1999/404'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("admin-ch/get-legislation", {
  "eli": "eli/cc/1999/404"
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
	result, err := c.Run(ctx, "admin-ch/get-legislation", sandbase.Params{
		"eli": "eli/cc/1999/404",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/admin-ch/get-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `eli` | string | yes | Fedlex ELI path (e.g. eli/cc/1999/404) or full fedlex.admin.ch / fedlex.data.admin.ch ELI URL.  |

## Details

This API retrieves metadata and multilingual titles for a single Swiss federal consolidated act. It requires a Fedlex European Legislation Identifier (ELI) path or a full Fedlex ELI URL. The response returns classified compilation numbers, enforcement status, publication and effective dates, and localized titles.

### Use cases

- Checking whether a specific Swiss federal statute is currently in force.
- Retrieving the official Systematic Compilation (SR) classification number and effective date for an act.
- Looking up the official short abbreviations and full titles across Swiss national languages and English.
- Generating direct web links to the official Fedlex document portal for a known legal citation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/admin-ch/get-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"eli": "eli/cc/1999/404"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `eli` | string | Yes | Fedlex ELI path (e.g. eli/cc/1999/404) or full fedlex.admin.ch / fedlex.data.admin.ch ELI URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "basic_act_uri": "https://fedlex.data.admin.ch/eli/oc/1999/404",
  "date_document": "1999-04-18",
  "date_entry_in_force": "2000-01-01",
  "eli_path": "eli/cc/1999/404",
  "eli_uri": "https://fedlex.data.admin.ch/eli/cc/1999/404",
  "fedlex_url": "https://www.fedlex.admin.ch/eli/cc/1999/404/en",
  "identifier": "19995395",
  "in_force": true,
  "source_url": "https://fedlex.data.admin.ch/sparqlendpoint",
  "sr_number": "101",
  "titles": [
    {
      "language": "de",
      "title": "Bundesverfassung der Schweizerischen Eidgenossenschaft vom 18. April 1999",
      "title_short": "BV"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `basic_act_uri` | The Fedlex URI pointing to the underlying basic publication act. |
| `date_document` | The adoption or enactment date of the document in YYYY-MM-DD format. |
| `date_entry_in_force` | The date when the act officially came into force, in YYYY-MM-DD format. |
| `fedlex_url` | The web URL to view the act on the public Fedlex portal. |
| `in_force` | A boolean indicating whether the legal act is currently active and enforceable. |
| `sr_number` | The Classified Compilation (Systematische Rechtssammlung / SR) number identifying the act. |
| `titles[].language` | The two-letter ISO language code for the associated title entry. |
| `titles[].title` | The full official title of the legal act in the specified language. |
| `titles[].title_short` | The official abbreviated title or acronym of the legal act in the specified language. |

### Notes

- The `eli` parameter accepts either a relative path like `eli/cc/1999/404` or a fully qualified `fedlex.admin.ch` / `fedlex.data.admin.ch` URL.
- To find an ELI identifier by keyword or text search, use [admin-ch/search-legislation](search-legislation.md).
- To locate ELI identifiers by publication year, query [admin-ch/list-by-year](list-by-year.md).
- Data comes from Fedlex and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/admin-ch/get-legislation.json`](../../../catalog/models/admin-ch/get-legislation.json) · Store page: https://www.sandbase.ai/model/admin-ch/get-legislation
