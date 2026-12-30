# GLEIF Direct Parent API: pricing, parameters and code examples

`gleif/direct-parent` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fdirect-parent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve the reported direct accounting-consolidating parent, or its reporting-exception record and reason.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fdirect-parent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fdirect-parent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/direct-parent", "lei": "724500Y6DUVHQD6OXN27"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/direct-parent', {'lei': '724500Y6DUVHQD6OXN27'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/direct-parent", {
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
	result, err := c.Run(ctx, "gleif/direct-parent", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gleif/direct-parent` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string | yes | Pattern: ^[A-Z0-9]{20}$.  |

## Details

This API retrieves the reported direct accounting-consolidating parent of an entity or its reporting-exception record and associated reason. It requires a single 20-character alphanumeric Legal Entity Identifier (LEI). The returned data captures accounting consolidation structures rather than comprehensive beneficial ownership.

### Use cases

- Identify the direct corporate entity that consolidates a target company's financial accounts.
- Verify the formal reason an entity does not report a direct parent, such as natural person ownership or exemption thresholds.
- Screen counterparty hierarchy structures during know-your-business (KYB) and credit risk assessments.
- Trace corporate group linkages step-by-step from subsidiary to parent.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/direct-parent" \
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
  "observed_at_ms": 1798441623625,
  "pagination": null,
  "records": [
    {
      "attributes": {
        "category": "DIRECT_ACCOUNTING_CONSOLIDATION_PARENT",
        "lei": "724500Y6DUVHQD6OXN27",
        "reason": "NO_KNOWN_PERSON",
        "reference": null,
        "validFrom": null,
        "validTo": null
      },
      "id": "724500Y6DUVHQD6OXN27|2|673d1aa01514aba704c6ca50128f776f8623fb7ed2340e4e425b4a43fb413d5e|DIRECT_ACCOUNTING_CONSOLIDATION_PARENT|",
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
  "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/direct-parent-reporting-exception"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].id` | Unique string identifier for the relationship or reporting-exception record. |
| `records[].type` | Record type returned by the query, such as reporting-exceptions. |
| `records[].attributes.category` | Relationship classification code, such as DIRECT_ACCOUNTING_CONSOLIDATION_PARENT. |
| `records[].attributes.lei` | The 20-character Legal Entity Identifier of the subject entity. |
| `records[].attributes.reason` | Standardized reason code explaining why no parent entity is reported, such as NO_KNOWN_PERSON. |
| `records[].relationships.lei-record.links.related` | URL reference to the primary LEI record resource for the entity. |
| `golden_copy_published_at` | ISO 8601 UTC timestamp indicating when the source GLEIF golden copy was published. |
| `observed_at_ms` | Epoch timestamp in milliseconds representing when the data was retrieved. |

### Notes

- The lei parameter must be an exact 20-character uppercase alphanumeric string.
- Records reflect financial consolidation rules and do not represent complete beneficial-ownership graphs.
- To look up the highest-level consolidating entity or navigate downward in the hierarchy, use [gleif/ultimate-parent](ultimate-parent.md) or [gleif/direct-children](direct-children.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/direct-parent.json`](../../../catalog/models/gleif/direct-parent.json) · Store page: https://www.sandbase.ai/model/gleif/direct-parent
