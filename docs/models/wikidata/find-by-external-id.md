# Wikidata Find by External ID API: pricing, parameters and code examples

`wikidata/find-by-external-id` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Ffind-by-external-id#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a record from another catalog to its Wikidata item (`imdb` + `tt0111161` -> Q172241, `viaf` + `113230702` -> Q42), then call `get_entity` for the full profile.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Ffind-by-external-id#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Ffind-by-external-id#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/find-by-external-id", "property": "P345", "value": "tt0111161"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/find-by-external-id', {'property': 'P345', 'value': 'tt0111161'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/find-by-external-id", {
  "property": "P345",
  "value": "tt0111161"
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
	result, err := c.Run(ctx, "wikidata/find-by-external-id", sandbase.Params{
		"property": "P345",
		"value": "tt0111161",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/find-by-external-id` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Matches to return (default 10, at most 50). Identifiers are usually unique; several matches mean duplicates or shared ids.  |
| `value` | string | yes | The identifier exactly as Wikidata stores it (`tt0111161`, `113230702`). ISNI may include its display spaces.  |
| `language` | string |  | Language for labels and descriptions (default `en`). Pattern: ^[a-z]{2,3}(-[a-zA-Z0-9]{1,8})*$.  |
| `property` | string | yes | External-id property id (`P345`, a pasted `/wiki/Property:P345` URL) or an alias such as `imdb`, `viaf`, `isni`, `orcid`.  |

## Details

This API resolves external catalog identifiers to their corresponding Wikidata entity items. It accepts an external identifier value and a property identifier or shorthand alias, returning matching entities with their labels, descriptions, and Wikidata IDs. Use this endpoint to bridge external databases and authority files into Wikidata.

### Use cases

- Map IMDb movie and television show identifiers to Wikidata QIDs.
- Resolve academic or library authority numbers like ORCID, VIAF, or ISNI to canonical Wikidata entities.
- Find company and business entities using identifiers like LEI, OpenCorporates IDs, or LinkedIn profile slugs.
- Retrieve the Wikidata entity associated with social media handles, including GitHub, X, or Instagram usernames.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/find-by-external-id" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"property": "P345", "value": "tt0111161"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language for labels and descriptions (default `en`). Pattern: ^[a-z]{2,3}(-[a-zA-Z0-9]{1,8})*$. |
| `limit` | number | No | Matches to return (default 10, at most 50). Identifiers are usually unique; several matches mean duplicates or shared ids. |
| `property` | string | Yes | External-id property id (`P345`, a pasted `/wiki/Property:P345` URL) or an alias such as `imdb`, `viaf`, `isni`, `orcid`. |
| `value` | string | Yes | The identifier exactly as Wikidata stores it (`tt0111161`, `113230702`). ISNI may include its display spaces. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "matches": [
    {
      "concept_uri": "http://www.wikidata.org/entity/Q172241",
      "description": "1994 film directed by Frank Darabont",
      "id": "Q172241",
      "label": "The Shawshank Redemption",
      "url": "https://www.wikidata.org/wiki/Q172241"
    }
  ],
  "observed_at_ms": 1798437264970,
  "property": "P345",
  "property_datatype": "external-id",
  "property_label": "IMDb ID",
  "source_url": "https://www.wikidata.org/w/api.php?action=query&list=search&srsearch=haswbstatement%3A%22P345%3Dtt0111161%22&srnamespace=0&srlimit=10&srprop=&format=json&for...",
  "total_matches": 1,
  "value": "tt0111161"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of matching items returned in the current response array. |
| `matches[]` | The list of Wikidata entities that contain the specified external identifier. |
| `matches[].id` | The Wikidata entity identifier, formatted as a capital Q followed by numbers. |
| `matches[].label` | The human-readable title of the entity in the requested language. |
| `matches[].description` | A brief explanation distinguishing the entity in the requested language. |
| `matches[].concept_uri` | The canonical Linked Data URI for the Wikidata entity item. |
| `matches[].url` | The web page URL for the Wikidata entity on wikidata.org. |
| `property` | The resolved Wikidata property identifier used for the query, such as P345. |
| `property_label` | The display name of the external identifier property, such as IMDb ID. |
| `total_matches` | The total count of entities matching the search criteria across Wikidata. |

### Notes

- The `property` parameter accepts standard Wikidata property codes (e.g., `P345`), full property URLs, or supported aliases like `imdb`, `orcid`, `viaf`, and `github_username`.
- Values must match the format stored in Wikidata exactly; for example, IMDb titles require the `tt` prefix, though ISNI entries may include spaces.
- Results can return multiple matches if the identifier is duplicated or shared across multiple records; use `limit` (max 50) to control result size.
- Once an entity ID is resolved, retrieve its complete claim data using [wikidata/get-entity](get-entity.md).
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/find-by-external-id.json`](../../../catalog/models/wikidata/find-by-external-id.json) · Store page: https://www.sandbase.ai/model/wikidata/find-by-external-id
