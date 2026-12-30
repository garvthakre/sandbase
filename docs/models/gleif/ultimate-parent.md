# GLEIF Ultimate Parent API: pricing, parameters and code examples

`gleif/ultimate-parent` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fultimate-parent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve the reported ultimate accounting-consolidating parent, or its reporting-exception record and reason.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fultimate-parent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fultimate-parent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/ultimate-parent", "lei": "724500Y6DUVHQD6OXN27"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/ultimate-parent', {'lei': '724500Y6DUVHQD6OXN27'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/ultimate-parent", {
  "lei": "724500Y6DUVHQD6OXN27"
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
	result, err := c.Run(ctx, "gleif/ultimate-parent", sandbase.Params{
		"lei": "724500Y6DUVHQD6OXN27",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/ultimate-parent` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string | yes | Pattern: ^[A-Z0-9]{20}$.  |

## Details

The GLEIF Ultimate Parent API retrieves the reported ultimate accounting-consolidating parent entity for a specified Legal Entity Identifier (LEI). If no parent entity is listed, it returns the formal reporting exception along with the recorded justification. Requests require a single 20-character alphanumeric LEI.

### Use cases

- Determine the highest-level accounting consolidation entity for a target corporate legal entity.
- Verify the specific compliance reason why an entity claims no ultimate parent exists (such as no known controlling person).
- Trace organizational hierarchy structures up to the top-level parent entity for corporate credit risk assessments.
- Differentiate between verified parental absence and missing or unsubmitted relationship data in regulatory reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/ultimate-parent" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lei": "724500Y6DUVHQD6OXN27"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lei` | string | Yes | Pattern: ^[A-Z0-9]{20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "golden_copy_published_at": "2026-12-28T00:00:00Z",
  "next_url": null,
  "observed_at_ms": 1798441634569,
  "pagination": null,
  "records": [
    {
      "attributes": {
        "category": "ULTIMATE_ACCOUNTING_CONSOLIDATION_PARENT",
        "lei": "724500Y6DUVHQD6OXN27",
        "reason": "NO_KNOWN_PERSON",
        "reference": null,
        "validFrom": null,
        "validTo": null
      },
      "id": "724500Y6DUVHQD6OXN27|2|81cee4be1ec3a1c3501da26b7389a2bab079043aed7da3b798884705cfde806b|ULTIMATE_ACCOUNTING_CONSOLIDATION_PARENT|",
      "relationships": {
        "lei-record": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27"
          }
        }
      },
      "type": "reporting-exceptions"
    }
  ],
  "scope": "Global registered LEIs. Parent/child links describe reported accounting consolidation, not every ownership relationship. Reporting exceptions preserve their ...",
  "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/ultimate-parent-reporting-exception"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `golden_copy_published_at` | The publication timestamp of the GLEIF golden copy dataset in ISO 8601 UTC format. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the record was observed. |
| `records[].id` | The unique compound identifier for the relationship or reporting exception record. |
| `records[].type` | The type of record returned, such as reporting-exceptions or relationship records. |
| `records[].attributes.category` | The relationship category, indicating accounting consolidation role such as ULTIMATE_ACCOUNTING_CONSOLIDATION_PARENT. |
| `records[].attributes.lei` | The 20-character alphanumeric LEI of the entity the parent or exception record applies to. |
| `records[].attributes.reason` | The standardized code explaining why an ultimate parent was not reported (e.g., NO_KNOWN_PERSON). |
| `records[].relationships.lei-record.links.related` | The URL link pointing to the full LEI record resource for the entity. |
| `scope` | A text summary describing the reporting scope and nature of the accounting consolidation links. |
| `source_url` | The upstream source endpoint URL from which the data was obtained. |

### Notes

- The input `lei` must strictly match the 20-character alphanumeric regex pattern `^[A-Z0-9]{20}$`.
- When an entity does not consolidate into an ultimate parent, the API returns a record of type `reporting-exceptions` containing the categorical `reason` rather than returning an empty result set.
- To trace intermediate corporate layers instead of the top-level entity, use [gleif/direct-parent](direct-parent.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/ultimate-parent.json`](../../../catalog/models/gleif/ultimate-parent.json) · Store page: https://www.sandbase.ai/model/gleif/ultimate-parent
