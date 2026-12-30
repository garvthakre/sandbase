# IMDb Title Contribution Questions API: pricing, parameters and code examples

`imdb/title-contribution-questions` · data API · IMDb · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=imdb%2Ftitle-contribution-questions#inspect)

**Price:** $0.007143 per call (free daily quota) · **Modes:** sync

Get available contribution questions and prompts for an IMDb title using language and country preferences.

## Pricing

- **$0.007143 per call** (USD)
- Free quota: 100 calls/day per organization (shared across free-quota APIs).

[Check eligibility and remaining calls](https://sandbaseai.github.io/cli/api-quota/?model=imdb%2Ftitle-contribution-questions) · [查询适用条件和剩余额度](https://sandbaseai.github.io/cli/zh/api-quota/?model=imdb%2Ftitle-contribution-questions)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=imdb%2Ftitle-contribution-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=imdb%2Ftitle-contribution-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "imdb/title-contribution-questions", "id": "tt0111161"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('imdb/title-contribution-questions', {'id': 'tt0111161'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("imdb/title-contribution-questions", {
  "id": "tt0111161"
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
	result, err := c.Run(ctx, "imdb/title-contribution-questions", sandbase.Params{
		"id": "tt0111161",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/imdb/title-contribution-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | The IMDb title identifier in tt<digits> format.  |
| `languageCountry` | string |  | Language and country preferences. Available Values: - `en_US`: English (US) - `fr_CA`: French (Canada) - `fr_FR`: French (France) - `de_DE`: German (Germany) - `hi_IN`: Hindi (India) - `it_IT`: Italian (Italy) -… one of: `en_US`, `fr_CA`, `fr_FR`, `de_DE`, `hi_IN`, `it_IT`, `pt_BR`, `es_ES`, `es_US`, `es_MX`; default `"en_US"` |

## Details

This endpoint returns localized contribution prompts associated with an IMDb title. It requires a valid title identifier and accepts an optional language and country code. The returned prompts allow systems to display standard data submission questions for specific media entries.

### Use cases

- Display localized data prompts to users contributing details for a specific film or show.
- Audit available metadata question templates across different supported regions.
- Identify missing information categories for specific titles in a catalog.
- Integrate guided verification questions into community submission interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/imdb/title-contribution-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "tt0111161"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | The IMDb title identifier in tt<digits> format. |
| `languageCountry` | string | No | Language and country preferences.

Available Values:
- `en_US`: English (US)
- `fr_CA`: French (Canada)
- `fr_FR`: French (France)
- `de_DE`: German (Germany)
- `hi_IN`: Hindi (India)
- `it_IT`: Italian (Italy)
- `pt_BR`: Portuguese (Brazil)
- `es_ES`: Spanish (Spain)
- `es_US`: Spanish (US)
- `es_MX`: Spanish (Mexico) |

### Notes

- The id parameter requires the standard IMDb identifier format starting with 'tt' followed by digits.
- The languageCountry parameter defaults to en_US when omitted.
- Supported locale options are restricted to en_US, fr_CA, fr_FR, de_DE, hi_IN, it_IT, pt_BR, es_ES, es_US, and es_MX.

### Pricing

$0.007143 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/imdb/title-contribution-questions.json`](../../../catalog/models/imdb/title-contribution-questions.json) · Store page: https://www.sandbase.ai/model/imdb/title-contribution-questions
