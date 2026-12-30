# Poland European Legislation Identifier List Publishers API: pricing, parameters and code examples

`eli-gov-pl/list-publishers` · data API · Poland European Legislation Identifier · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-european-legislation-identifier.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eli-gov-pl%2Flist-publishers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering valid ELI publisher codes and year ranges before searching or retrieving Polish legislation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Flist-publishers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Flist-publishers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eli-gov-pl/list-publishers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eli-gov-pl/list-publishers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eli-gov-pl/list-publishers", {});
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
	result, err := c.Run(ctx, "eli-gov-pl/list-publishers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eli-gov-pl/list-publishers` with the body above minus `model`.

## Details

This API returns the list of official Polish legal journal publishers, including their identifier codes, full names, total indexed acts, and available publication years. It requires no request parameters or body.

### Use cases

- Discovering valid publisher codes like DU and MP prior to searching legislation.
- Verifying available publication years for a specific legal journal.
- Populating journal selection filters in legal search interfaces.
- Checking total act counts across official Polish journals to verify index coverage.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eli-gov-pl/list-publishers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "publishers": [
    {
      "acts_count": 98355,
      "code": "DU",
      "name": "Dziennik Ustaw",
      "short_name": "Dz.U.",
      "years": [
        1918
      ]
    }
  ],
  "source_url": "https://api.sejm.gov.pl/eli/acts"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publishers[]` | List of official Polish legal journal publisher entries. |
| `publishers[].code` | Short code identifying the publisher, such as DU for Dziennik Ustaw or MP for Monitor Polski. |
| `publishers[].name` | Full official name of the publication journal. |
| `publishers[].short_name` | Standard Polish abbreviation for the journal (e.g., Dz.U. or M.P.). |
| `publishers[].acts_count` | Total integer count of legal acts published in this journal. |
| `publishers[].years[]` | Four-digit integer representing an available publication year for this publisher. |
| `source_url` | Upstream URL providing the publisher data. |

### Notes

- The request takes an empty JSON object with no parameters.
- Results are returned as a complete, unpaginated list of active publishers.
- Use the returned publisher codes and years to construct search filters for [eli-gov-pl/search-acts](search-acts.md) and lookups in [eli-gov-pl/get-act](get-act.md).
- Data comes from Poland European Legislation Identifier and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eli-gov-pl/list-publishers.json`](../../../catalog/models/eli-gov-pl/list-publishers.json) · Store page: https://www.sandbase.ai/model/eli-gov-pl/list-publishers
