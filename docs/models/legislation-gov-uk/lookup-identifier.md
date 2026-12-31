# legislation.gov.uk Identifier Lookup API: pricing, parameters and code examples

`legislation-gov-uk/lookup-identifier` · data API · legislation.gov.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legislation-gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legislation-gov-uk%2Flookup-identifier#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have an exact or near-exact title and need the `type`/`year`/`number` key; use `search_legislation` for word searches and paging.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-uk%2Flookup-identifier#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-uk%2Flookup-identifier#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legislation-gov-uk/lookup-identifier", "title": "Planning Act 2008"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legislation-gov-uk/lookup-identifier', {'title': 'Planning Act 2008'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legislation-gov-uk/lookup-identifier", {
  "title": "Planning Act 2008"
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
	result, err := c.Run(ctx, "legislation-gov-uk/lookup-identifier", sandbase.Params{
		"title": "Planning Act 2008",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legislation-gov-uk/lookup-identifier` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Legislation type code to narrow the match (`ukpga`, `uksi`, `asp`, ...). Pattern: ^[a-z]{2,6}$.  |
| `year` | number |  | Year.  |
| `title` | string | yes | Title, e.g. `Planning Act 2008`.  |
| `number` | number |  | Number.  |

## Details

This API resolves a legislation title into its canonical legislation identifier and structural keys, including type, year, and number. It accepts a title string along with optional filters for legislation type, year, and number to narrow the query. When a unique match is found, it returns the resolved identifier metadata, or a list of candidate items if the title is ambiguous.

### Use cases

- Resolving cited act titles in legal documents into structural keys to fetch full legislative text.
- Validating whether an entered legislation title maps to a single valid UK statute or statutory instrument.
- Disambiguating multiple pieces of legislation that share similar or identical short titles.
- Retrieving canonical legislation.gov.uk web and contents URLs using plain title strings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legislation-gov-uk/lookup-identifier" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Planning Act 2008"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `number` | number | No | Number. |
| `title` | string | Yes | Title, e.g. `Planning Act 2008`. |
| `type` | string | No | Legislation type code to narrow the match (`ukpga`, `uksi`, `asp`, ...). Pattern: ^[a-z]{2,6}$. |
| `year` | number | No | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candidates": [],
  "match": {
    "contents_url": "https://www.legislation.gov.uk/ukpga/2008/29/contents",
    "document_url": "https://www.legislation.gov.uk/ukpga/2008/29",
    "id_uri": "http://www.legislation.gov.uk/id/ukpga/2008/29",
    "identifier": "ukpga/2008/29",
    "number": "29",
    "type": "ukpga",
    "year": 2008
  },
  "observed_at_ms": 1798436821900,
  "query": {
    "number": null,
    "title": "Planning Act 2008",
    "type": null,
    "year": null
  },
  "resolved": true,
  "source_url": "https://www.legislation.gov.uk/id?title=Planning+Act+2008"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `resolved` | Boolean flag indicating whether the query resolved to a single, unambiguous legislation item. |
| `candidates` | List of candidate legislation items returned when the title matches multiple records. |
| `match.identifier` | The resolved canonical identifier path composed of type, year, and number (for example, `ukpga/2008/29`). |
| `match.type` | The legislation type code, such as `ukpga` for UK Public General Acts. |
| `match.year` | The calendar year of the legislation as an integer. |
| `match.number` | The official act chapter or instrument number, returned as a string. |
| `match.id_uri` | The canonical URI assigned to the legislation record on legislation.gov.uk. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the lookup resolution was executed. |
| `source_url` | The legislation.gov.uk URL queried to perform the title resolution. |

### Notes

- The `type` parameter must be a 2- to 6-character lowercase code, such as `ukpga`, `uksi`, or `asp`.
- Uncached lookups can take several seconds to resolve against the underlying registry.
- For free-text searches or paginated browsing rather than exact title resolution, use [legislation-gov-uk/search-legislation](search-legislation.md).
- Once an identifier is resolved, use [legislation-gov-uk/get-contents](get-contents.md) to inspect the table of contents for that item.
- Data comes from legislation.gov.uk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legislation-gov-uk/lookup-identifier.json`](../../../catalog/models/legislation-gov-uk/lookup-identifier.json) · Store page: https://www.sandbase.ai/model/legislation-gov-uk/lookup-identifier
