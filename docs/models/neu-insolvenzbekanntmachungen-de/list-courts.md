# Insolvenzbekanntmachungen Court Directory API: pricing, parameters and code examples

`neu-insolvenzbekanntmachungen-de/list-courts` · data API · Insolvenzbekanntmachungen · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/insolvenzbekanntmachungen.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neu-insolvenzbekanntmachungen-de%2Flist-courts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need a court code (gericht) or register court code for search_notices / get_case_notices, or want to map a displayed court name to its code and state.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neu-insolvenzbekanntmachungen-de%2Flist-courts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neu-insolvenzbekanntmachungen-de%2Flist-courts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neu-insolvenzbekanntmachungen-de/list-courts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neu-insolvenzbekanntmachungen-de/list-courts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neu-insolvenzbekanntmachungen-de/list-courts", {});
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
	result, err := c.Run(ctx, "neu-insolvenzbekanntmachungen-de/list-courts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neu-insolvenzbekanntmachungen-de/list-courts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bundesland` | string |  | Restrict `courts` to this state's insolvency courts (the form's dependent court list); omitted: every insolvency court nationwide with `bundesland` null.  |

## Details

This endpoint returns reference code lists from the German insolvency portal, including federal states, insolvency courts, register courts, and publication subject codes. It accepts an optional two-letter state code to restrict the returned insolvency courts to that state. When queried without parameters, it lists all nationwide courts alongside standard form options.

### Use cases

- Obtain valid court codes to use as search filters in [neu-insolvenzbekanntmachungen-de/search-notices](search-notices.md).
- Identify valid register court codes for queries based on commercial register entries.
- Map human-readable court and federal state names back to their official system codes.
- Populate dropdown menus in local applications with current German insolvency subject classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neu-insolvenzbekanntmachungen-de/list-courts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bundesland` | string | No | Restrict `courts` to this state's insolvency courts (the form's dependent court list); omitted: every insolvency court nationwide with `bundesland` null. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bundeslaender": [
    {
      "code": "BW",
      "name": "Baden-Württemberg"
    }
  ],
  "courts": [
    {
      "bundesland": null,
      "code": "R3101",
      "name": "Aachen"
    }
  ],
  "observed_at_ms": 1798441171385,
  "register_courts": [
    {
      "code": "R3101",
      "name": "Aachen"
    }
  ],
  "source_url": "https://neu.insolvenzbekanntmachungen.de/ap/suche.jsf",
  "subjects": [
    {
      "code": "ABWMASS",
      "name": "Abweisungen mangels Masse"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bundeslaender[].code` | Two-letter abbreviation for the German federal state, such as 'BW' or 'BY'. |
| `bundeslaender[].name` | Full name of the German federal state. |
| `courts[].code` | Unique alphanumeric code representing the insolvency court. |
| `courts[].name` | Official municipal name of the insolvency court. |
| `courts[].bundesland` | State code the court belongs to, or null if querying nationwide courts without the bundesland parameter. |
| `register_courts[].code` | Code identifying the commercial register court used in register-based searches. |
| `register_courts[].name` | Municipal name of the commercial register court. |
| `subjects[].code` | Classification code for the legal notice subject (Gegenstand). |
| `subjects[].name` | German descriptive label for the publication subject. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the form values were recorded. |

### Notes

- Set `bundesland` to a valid two-letter state code (such as 'BW') to limit the `courts` list to that state.
- When `bundesland` is omitted, `courts` includes all 193 insolvency courts nationwide with `bundesland` set to `null`.
- Court and subject codes returned here correspond directly to the query parameters accepted by [neu-insolvenzbekanntmachungen-de/search-notices](search-notices.md) and [neu-insolvenzbekanntmachungen-de/get-case-notices](get-case-notices.md).
- Data comes from German insolvency notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neu-insolvenzbekanntmachungen-de/list-courts.json`](../../../catalog/models/neu-insolvenzbekanntmachungen-de/list-courts.json) · Store page: https://www.sandbase.ai/model/neu-insolvenzbekanntmachungen-de/list-courts
