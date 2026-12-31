# Fedlex Legislation Search API: pricing, parameters and code examples

`admin-ch/search-legislation` · data API · Fedlex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fedlex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=admin-ch%2Fsearch-legislation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Swiss federal acts, ordinances, or treaties by title or SR classification number across German, French, Italian, English, or Romansh.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=admin-ch%2Fsearch-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=admin-ch%2Fsearch-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "admin-ch/search-legislation"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('admin-ch/search-legislation', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("admin-ch/search-legislation", {});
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
	result, err := c.Run(ctx, "admin-ch/search-legislation", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/admin-ch/search-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items per page (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive title substring filter.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `language` | string |  | Title language code: de, fr, it, en (default), or rm.  |
| `sr_number` | string |  | Optional Swiss Systematic Collection (SR) number prefix filter (e.g. 101, 210).  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |
| `in_force_only` | boolean |  | When true, return only legislation currently in force.  |

## Details

This API searches consolidated Swiss federal legislation from the Classified Compilation (Systematische Rechtssammlung / SR) published on Fedlex. It returns matching legal acts, ordinances, and treaties with their SR numbers, European Legislation Identifier (ELI) metadata, and publication dates. All request parameters—including title keywords, SR number prefixes, language, and in-force status—are optional.

### Use cases

- Find Swiss federal statutes and ordinances matching specific legal or regulatory keywords.
- Retrieve all bilateral treaties categorized under a specific SR classification prefix.
- Filter the Swiss legislative corpus to display only acts that are currently in force.
- Lookup official legislation titles and identifiers in German, French, Italian, Romansh, or English.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/admin-ch/search-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `in_force_only` | boolean | No | When true, return only legislation currently in force. |
| `language` | string | No | Title language code: de, fr, it, en (default), or rm. |
| `limit` | number | No | Maximum items per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Optional case-insensitive title substring filter. |
| `sr_number` | string | No | Optional Swiss Systematic Collection (SR) number prefix filter (e.g. 101, 210). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "date_document": "2019-02-25",
      "date_entry_in_force": "2021-01-01",
      "eli_path": "eli/cc/2020/1059",
      "eli_uri": "https://fedlex.data.admin.ch/eli/cc/2020/1059",
      "fedlex_url": "https://www.fedlex.admin.ch/eli/cc/2020/1059/en",
      "in_force": true,
      "sr_number": "0.142.113.672",
      "title": "Agreement of 25 February 2019 between the Swiss Confederation and the United Kingdom of Great Britain and Northern Ireland on Citizens’ Rights following the ...",
      "title_short": null
    }
  ],
  "language": "en",
  "limit": 20,
  "offset": 0,
  "source_url": "https://fedlex.data.admin.ch/sparqlendpoint"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Opaque cursor string used to fetch the subsequent page of results. |
| `items[].sr_number` | Systematic Collection (SR) classification number assigned to the legislation. |
| `items[].title` | Full title of the legal act in the selected language. |
| `items[].eli_uri` | Canonical European Legislation Identifier (ELI) URI for the legal document on Fedlex. |
| `items[].fedlex_url` | Direct URL to view the consolidated legal text on the Fedlex portal. |
| `items[].date_entry_in_force` | Effective date when the legislation came into force, formatted as YYYY-MM-DD. |
| `items[].date_document` | Original adoption or signature date of the legal act, formatted as YYYY-MM-DD. |
| `items[].in_force` | Boolean indicating whether the legislation is currently in effect, or null if unrecorded. |

### Notes

- Results can be paginated using either `offset` and `limit` (up to 100 items per page, default 20) or by passing the `continuation` token.
- The `language` parameter accepts `de`, `fr`, `it`, `rm`, or `en` (the default).
- Use [admin-ch/get-legislation](get-legislation.md) with the retrieved ELI path or SR number to fetch full details for a specific act.
- Data comes from Fedlex and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/admin-ch/search-legislation.json`](../../../catalog/models/admin-ch/search-legislation.json) · Store page: https://www.sandbase.ai/model/admin-ch/search-legislation
