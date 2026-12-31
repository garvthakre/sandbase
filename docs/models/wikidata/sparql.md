# Wikidata SPARQL API: pricing, parameters and code examples

`wikidata/sparql` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Fsparql#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Graph questions no other function answers: all companies headquartered in a city, every item with a given identifier value, label lookups for many ids at once (`SERVICE wikibase:label`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fsparql#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fsparql#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/sparql", "query": "SELECT ?item ?itemLabel WHERE { ?item wdt:P345 \"tt0111161\". SERVICE wikibase:label { bd:serviceParam wikibase:language \"en\". } } LIMIT 1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/sparql', {'query': 'SELECT ?item ?itemLabel WHERE { ?item wdt:P345 "tt0111161". SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } } LIMIT 1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/sparql", {
  "query": "SELECT ?item ?itemLabel WHERE { ?item wdt:P345 \"tt0111161\". SERVICE wikibase:label { bd:serviceParam wikibase:language \"en\". } } LIMIT 1"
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
	result, err := c.Run(ctx, "wikidata/sparql", sandbase.Params{
		"query": "SELECT ?item ?itemLabel WHERE { ?item wdt:P345 \"tt0111161\". SERVICE wikibase:label { bd:serviceParam wikibase:language \"en\". } } LIMIT 1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/sparql` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | A SPARQL SELECT or ASK query using the standard Wikidata prefixes (`wd:`, `wdt:`, `p:`, `ps:`, `pq:`, `wikibase:`, `bd:`, `rdfs:`, `schema:`), e.g. `SELECT ?item ?itemLabel WHERE { ?item wdt:P31 wd:Q4830453; rdfs:label…  |

## Details

Runs a read-only SPARQL SELECT or ASK query against the Wikidata Query Service and returns the resulting graph records and projected variables. It requires a single `query` string parameter using standard Wikidata prefixes like `wd:` and `wdt:`. The response contains the matched rows, where each bound variable includes its RDF term type and string value.

### Use cases

- Find all organizations or companies headquartered in a specified city.
- Retrieve all items associated with a particular external identifier value.
- Perform bulk label translations for multiple entity IDs at once using the Wikidata label service.
- Traverse complex multi-hop relationships, such as finding all films directed by winners of a specific award.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/sparql" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "SELECT ?item ?itemLabel WHERE { ?item wdt:P345 \"tt0111161\". SERVICE wikibase:label { bd:serviceParam wikibase:language \"en\". } } LIMIT 1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | A SPARQL SELECT or ASK query using the standard Wikidata prefixes (`wd:`, `wdt:`, `p:`, `ps:`, `pq:`, `wikibase:`, `bd:`, `rdfs:`, `schema:`), e.g. `SELECT ?item ?itemLabel WHERE { ?item wdt:P31 wd:Q4830453; rdfs:label "Anthropic"@en. SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } } LIMIT 10`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "boolean": null,
  "count": 1,
  "observed_at_ms": 1798442325611,
  "rows": [
    {
      "item": {
        "datatype": null,
        "language": null,
        "type": "uri",
        "value": "http://www.wikidata.org/entity/Q172241"
      },
      "itemLabel": {
        "datatype": null,
        "language": null,
        "type": "literal",
        "value": "Q172241"
      }
    }
  ],
  "source_url": "https://query.wikidata.org/sparql?format=json&query=SELECT+%3Fitem+%3FitemLabel+WHERE+%7B+%3Fitem+wdt%3AP345+%22tt0111161%22.+SERVICE+wikibase%3Alabel+%7B+bd...",
  "variables": [
    "item"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `boolean` | Boolean outcome for SPARQL ASK queries, or null when running a SELECT query. |
| `count` | Total number of result rows returned by the query. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the query response was observed. |
| `source_url` | The encoded Wikidata Query Service URL used to execute the query. |
| `variables[]` | Variable names projected by the SPARQL query statement. |
| `rows[]` | List of matching result rows, with each object mapping bound variable names to their value metadata. |
| `rows[].item.type` | The RDF term type of the variable, such as 'uri' or 'literal'. |
| `rows[].item.value` | The resolved string value or URI assigned to the variable. |
| `rows[].itemLabel.value` | The resolved label string or identifier fallback for the projected label variable. |

### Notes

- Queries have a strict 60-second execution time limit; always append a `LIMIT` clause to keep queries within this threshold.
- Unbound variables from optional patterns are omitted from the row object rather than represented with null values.
- For simple property or claim lookups on a single entity, use [wikidata/get-claims](get-claims.md) or [wikidata/get-entity](get-entity.md) instead of SPARQL.
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/sparql.json`](../../../catalog/models/wikidata/sparql.json) · Store page: https://www.sandbase.ai/model/wikidata/sparql
