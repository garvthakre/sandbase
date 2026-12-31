# Wikidata Entity Claims API: pricing, parameters and code examples

`wikidata/get-claims` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Fget-claims#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a statement group in detail after `get_entity` or `search_entities`: headquarters (P159), founders (P112), employees (P1128) with their point-in-time qualifiers, revenue (P2139), logo (P154), stock exchange…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fget-claims#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fget-claims#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/get-claims", "id": "Q116758847"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/get-claims', {'id': 'Q116758847'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/get-claims", {
  "id": "Q116758847"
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
	result, err := c.Run(ctx, "wikidata/get-claims", sandbase.Params{
		"id": "Q116758847",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/get-claims` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Wikidata entity id: an item `Q312` or a property `P856`. A pasted `https://www.wikidata.org/wiki/Q312`, `/wiki/Property:P856` or `http://www.wikidata.org/entity/Q312` URL is accepted too.  |
| `language` | string |  | Language for the resolved labels (default `en`; falls back through Wikidata's language chain, including `mul`). Pattern: ^[a-z]{2,3}(-[a-zA-Z0-9]{1,8})*$.  |
| `property` | string |  | Property id to restrict to, e.g. `P856`. Omit for all statements. Pattern: ^P[1-9][0-9]{0,9}$.  |
| `include_labels` | boolean |  | Resolve labels for every property and entity value the statements reference (statement properties, item values, qualifier properties and values) with extra batched `wbgetentities` calls (default true). Set false to…  |

## Details

This API retrieves typed statements and claims for a specific Wikidata entity, either for a single selected property or across all properties. It accepts an entity ID or URL and can optionally resolve human-readable labels for all referenced entities and properties. Each statement includes its unique statement GUID, rank, parsed main value, qualifiers, and references.

### Use cases

- Retrieve an organization's official website or social media profiles along with language qualifiers.
- Inspect historic employee counts or revenue values tagged with point-in-time qualifier dates.
- Extract structured geo-coordinates, street addresses, and administrative locations for company headquarters.
- Inspect source references and evidence backing specific statements on a newly resolved entity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/get-claims" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "Q116758847", "property": "P856"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Wikidata entity id: an item `Q312` or a property `P856`. A pasted `https://www.wikidata.org/wiki/Q312`, `/wiki/Property:P856` or `http://www.wikidata.org/entity/Q312` URL is accepted too. |
| `include_labels` | boolean | No | Resolve labels for every property and entity value the statements reference (statement properties, item values, qualifier properties and values) with extra batched `wbgetentities` calls (default true). Set false to save requests on very large statement sets. |
| `language` | string | No | Language for the resolved labels (default `en`; falls back through Wikidata's language chain, including `mul`). Pattern: ^[a-z]{2,3}(-[a-zA-Z0-9]{1,8})*$. |
| `property` | string | No | Property id to restrict to, e.g. `P856`. Omit for all statements. Pattern: ^P[1-9][0-9]{0,9}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id": "Q116758847",
  "labels": {
    "P407": "language of work or name",
    "P856": "official website",
    "Q1860": "English"
  },
  "observed_at_ms": 1798442319884,
  "property": "P856",
  "source_url": "https://www.wikidata.org/w/api.php?action=wbgetclaims&entity=Q116758847&property=P856&format=json&formatversion=2",
  "statement_count": 1,
  "statements": [
    {
      "id": "Q116758847$61c34fba-4b26-a4f0-fa3f-92df01263e43",
      "property": "P856",
      "qualifiers": [
        {
          "property": "P407",
          "value": {
            "amount": null,
            "calendar_model": null,
            "datatype": "wikibase-item",
            "globe": null,
            "id": "Q1860",
            "language": null,
            "latitude": null,
            "longitude": null,
            "lower_bound": null,
            "precision": null,
            "snak_type": "value",
            "text": null,
            "time": null,
            "type": "entity",
            "unit": null,
            "upper_bound": null,
            "value": null
          }
        }
      ],
      "rank": "normal",
      "references": [],
      "value": {
        "amount": null,
        "calendar_model": null,
        "datatype": "url",
        "globe": null,
        "id": null,
        "language": null,
        "latitude": null,
        "longitude": null,
        "lower_bound": null,
        "precision": null,
        "snak_type": "value",
        "text": null,
        "time": null,
        "type": "string",
        "unit": null,
        "upper_bound": null,
        "value": "https://www.anthropic.com/"
      }
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The requested Wikidata item or property identifier, such as Q116758847. |
| `labels` | A key-value map mapping referenced property and entity IDs (like P856 or Q1860) to their localized label strings. |
| `statement_count` | Total number of statements returned for the requested query. |
| `statements[].id` | The unique Wikidata statement GUID containing the entity ID and a hyphenated UUID. |
| `statements[].property` | The property ID representing the predicate of the statement, such as P856. |
| `statements[].rank` | The rank assigned to the statement, such as normal, preferred, or deprecated. |
| `statements[].value.datatype` | The Wikidata data type of the main statement value, such as url, wikibase-item, or time. |
| `statements[].value.value` | The raw primitive content of the main value when the type is string or URL, otherwise null. |
| `statements[].qualifiers[].property` | The property identifier describing the qualifier constraint applied to the statement. |
| `statements[].qualifiers[].value.id` | The entity identifier referenced as the qualifier value when the datatype is wikibase-item. |

### Notes

- Entity IDs can be supplied as raw IDs (e.g., Q116758847) or as full URLs such as https://www.wikidata.org/wiki/Q116758847.
- Omit the property parameter to receive all statements for the entity, though large entities may return over a thousand claims; use [wikidata/get-entity](get-entity.md) or [wikidata/entity-summary](entity-summary.md) for higher-level overviews.
- Set include_labels to false on large entities or statement sets to avoid additional label resolution lookups.
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/get-claims.json`](../../../catalog/models/wikidata/get-claims.json) · Store page: https://www.sandbase.ai/model/wikidata/get-claims
