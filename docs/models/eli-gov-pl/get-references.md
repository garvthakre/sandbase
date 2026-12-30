# Poland European Legislation Identifier Get References API: pricing, parameters and code examples

`eli-gov-pl/get-references` · data API · Poland European Legislation Identifier · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-european-legislation-identifier.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eli-gov-pl%2Fget-references#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracing which acts amend, repeal, or form the legal basis of a specific Polish statute or regulation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Fget-references#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Fget-references#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eli-gov-pl/get-references", "pos": 10, "publisher": "DU", "year": 1918}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eli-gov-pl/get-references', {'pos': 10, 'publisher': 'DU', 'year': 1918})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eli-gov-pl/get-references", {
  "pos": 10,
  "publisher": "DU",
  "year": 1918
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
	result, err := c.Run(ctx, "eli-gov-pl/get-references", sandbase.Params{
		"pos": 10,
		"publisher": "DU",
		"year": 1918,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eli-gov-pl/get-references` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pos` | number | yes | Position number within the journal year.  |
| `year` | number | yes | Publication year.  |
| `publisher` | string | yes | Publisher code (DU or MP).  |

## Details

This API retrieves related legal acts connected to a specific Polish legal statute or regulation, categorized by relationship type such as amending acts, legal bases, and repeals. It requires the publication journal code, publication year, and item position number.

### Use cases

- Identify which subsequent acts amend or modify a specific Polish statute.
- Verify whether an act has been repealed and find the repealing legislation.
- Trace the statutory legal bases authorizing executive regulations and orders.
- Map cross-references and legislative history across Polish legal publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eli-gov-pl/get-references" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pos": 10, "publisher": "DU", "year": 1918}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `pos` | number | Yes | Position number within the journal year. |
| `publisher` | string | Yes | Publisher code (DU or MP). |
| `year` | number | Yes | Publication year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "eli": "DU/1918/10",
  "groups": [
    {
      "count": 1,
      "items": [
        {
          "act_type": "Rozporządzenie",
          "date": "1933-01-01",
          "display_address": "Dz.U. 1932 nr 93 poz. 804",
          "eli": "DU/1932/804",
          "promulgation": "1932-10-28",
          "status": "uchylony",
          "title": "Rozporządzenie Prezydenta Rzeczypospolitej z dnia 27 października 1932 r. - Przepisy wprowadzające prawo o sądowem postępowaniu egzekucyjnem."
        }
      ],
      "relation": "Akty zmieniające"
    }
  ],
  "pos": 10,
  "publisher": "DU",
  "source_url": "https://api.sejm.gov.pl/eli/acts/DU/1918/10/references",
  "total_references": 1,
  "year": 1918
}
```

### Response fields

| Field | Meaning |
|---|---|
| `eli` | The European Legislation Identifier for the queried act, formatted as publisher/year/position. |
| `total_references` | Total number of related legal acts found across all relationship groups. |
| `groups[].relation` | The type of legal relationship in Polish, such as amending acts ('Akty zmieniające'). |
| `groups[].count` | The number of related acts listed within this relationship group. |
| `groups[].items[].eli` | The European Legislation Identifier of the referenced act. |
| `groups[].items[].title` | The full official title of the referenced legal act. |
| `groups[].items[].status` | The current legal status of the referenced act, such as 'uchylony' (repealed). |
| `groups[].items[].date` | The effective legal date of the referenced act in YYYY-MM-DD format. |
| `groups[].items[].display_address` | Standard Polish journal citation string, indicating journal, publication year, issue number, and position. |
| `source_url` | The direct URL to the reference endpoint on the official Sejm ELI service. |

### Notes

- The publisher parameter must be a valid journal code such as DU (Dziennik Ustaw) or MP (Monitor Polski), verifiable via [eli-gov-pl/list-publishers](list-publishers.md).
- Referenced acts can be looked up individually using [eli-gov-pl/get-act](get-act.md) with the values extracted from their respective ELI identifiers.
- Dates in the response follow the YYYY-MM-DD format.
- Data comes from Poland European Legislation Identifier and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eli-gov-pl/get-references.json`](../../../catalog/models/eli-gov-pl/get-references.json) · Store page: https://www.sandbase.ai/model/eli-gov-pl/get-references
