# DLA Piper Data Protection Get Country Law API: pricing, parameters and code examples

`dlapiperdataprotection/get-country-law` · data API · DLA Piper Data Protection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dla-piper-data-protection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dlapiperdataprotection%2Fget-country-law#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a jurisdiction's data protection statutes, regulators, transfer rules, breach notification, or enforcement framework.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dlapiperdataprotection%2Fget-country-law#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dlapiperdataprotection%2Fget-country-law#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dlapiperdataprotection/get-country-law", "country": "united-states"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dlapiperdataprotection/get-country-law', {'country': 'united-states'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dlapiperdataprotection/get-country-law", {
  "country": "united-states"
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
	result, err := c.Run(ctx, "dlapiperdataprotection/get-country-law", sandbase.Params{
		"country": "united-states",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dlapiperdataprotection/get-country-law` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic` | string |  | Optional handbook topic slug (default: law).  |
| `country` | string | yes | Country slug/name (e.g. united-states, united-kingdom, india) or full dlapiperdataprotection.com/countries/ URL.  |

## Details

Fetch and parse a country's data protection law handbook chapter from dlapiperdataprotection.com by country slug/name or full URL and topic (default: law).

### When to use

Reading a jurisdiction's data protection statutes, regulators, transfer rules, breach notification, or enforcement framework.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dlapiperdataprotection/get-country-law" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "united-states"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | Country slug/name (e.g. united-states, united-kingdom, india) or full dlapiperdataprotection.com/countries/ URL. |
| `topic` | string | No | Optional handbook topic slug (default: law). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "United States privacy law is a complex patchwork of national, state and local privacy laws and regulations. There is no comprehensive national privacy law in...",
  "country_slug": "united-states",
  "headings": [
    "Federal and State Privacy Laws and Regulations"
  ],
  "source_url": "https://www.dlapiperdataprotection.com/countries/united-states/law.html",
  "summary": "United States privacy law is a complex patchwork of national, state and local privacy laws and regulations. There is no comprehensive national privacy law in...",
  "title": "Data Protection in the United States",
  "topic": "law",
  "url": "https://www.dlapiperdataprotection.com/countries/united-states/law.html"
}
```

### Notes

- Data comes from DLA Piper Data Protection and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dlapiperdataprotection/get-country-law.json`](../../../catalog/models/dlapiperdataprotection/get-country-law.json) · Store page: https://www.sandbase.ai/model/dlapiperdataprotection/get-country-law
