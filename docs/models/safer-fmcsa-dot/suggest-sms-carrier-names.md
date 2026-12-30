# FMCSA SAFER and SMS carrier registry Suggest Sms Carrier Names API: pricing, parameters and code examples

`safer-fmcsa-dot/suggest-sms-carrier-names` · data API · FMCSA SAFER and SMS carrier registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fmcsa-safer-and-sms-carrier-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=safer-fmcsa-dot%2Fsuggest-sms-carrier-names#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a partial carrier name and want the spellings SMS knows before searching.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fsuggest-sms-carrier-names#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fsuggest-sms-carrier-names#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "safer-fmcsa-dot/suggest-sms-carrier-names", "prefix": "werner"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('safer-fmcsa-dot/suggest-sms-carrier-names', {'prefix': 'werner'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("safer-fmcsa-dot/suggest-sms-carrier-names", {
  "prefix": "werner"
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
	result, err := c.Run(ctx, "safer-fmcsa-dot/suggest-sms-carrier-names", sandbase.Params{
		"prefix": "werner",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/safer-fmcsa-dot/suggest-sms-carrier-names` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Prefix.  |

## Details

This API returns autocomplete suggestions for motor carrier names registered in the FMCSA Safety Measurement System (SMS). It requires a string prefix of at least three characters and returns approximately ten matching name strings.

### Use cases

- Powering an autocomplete dropdown in a carrier onboarding or lookup interface.
- Resolving partial or mistyped carrier company names before querying full registry profiles.
- Validating expected business name spellings recognized by the FMCSA SMS system.
- Selecting exact carrier name strings to feed into downstream search tools like [safer-fmcsa-dot/search-sms-carriers](search-sms-carriers.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/safer-fmcsa-dot/suggest-sms-carrier-names" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "werner"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "names": [
    "WERNER EXP"
  ],
  "observed_at_ms": 1798437114878,
  "prefix": "werner",
  "source_url": "https://ai.fmcsa.dot.gov/SMS/Search/ToolbarHint.aspx?term=werner"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested carrier name strings returned in the response. |
| `names` | An array of autocomplete carrier name strings matching the supplied prefix. |
| `names[]` | An individual suggested carrier name string in uppercase format. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `prefix` | The search term prefix passed into the request query. |
| `source_url` | The underlying FMCSA SMS search endpoint URL queried for the autocomplete terms. |

### Notes

- Requires a prefix string of at least three characters to generate name suggestions.
- Returns up to approximately ten matching string suggestions per request without pagination.
- Results only provide company name strings; use [safer-fmcsa-dot/search-sms-carriers](search-sms-carriers.md) or [safer-fmcsa-dot/get-sms-overview](get-sms-overview.md) to retrieve DOT numbers and safety metrics.
- Data comes from FMCSA SAFER and SMS carrier registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/safer-fmcsa-dot/suggest-sms-carrier-names.json`](../../../catalog/models/safer-fmcsa-dot/suggest-sms-carrier-names.json) · Store page: https://www.sandbase.ai/model/safer-fmcsa-dot/suggest-sms-carrier-names
