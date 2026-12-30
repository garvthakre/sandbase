# Channel3 Merchants Get API: pricing, parameters and code examples

`channel3-catalog/merchants-get` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fmerchants-get#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to check one retailer's coverage from its domain or Channel3 id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fmerchants-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fmerchants-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/merchants-get", "website_id": "nordstrom.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/merchants-get', {'website_id': 'nordstrom.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/merchants-get", {
  "website_id": "nordstrom.com"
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
	result, err := c.Run(ctx, "channel3-catalog/merchants-get", sandbase.Params{
		"website_id": "nordstrom.com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/merchants-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country` | string |  | ISO 3166-1 alpha-2 country, such as US or GB. Default US.  |
| `website_id` | string | yes | Channel3 website id or domain, such as "nike.com".  |

## Details

Returns profile information and supported sales regions for a single retailer. It requires a domain or Channel3 merchant ID via the `website_id` parameter, and accepts an optional country code.

### Use cases

- Verify whether a specific retailer ships products to a targeted country.
- Display merchant metadata such as logos and company descriptions on a retailer directory.
- Resolve a merchant domain into its Channel3 merchant ID.
- Inspect a retailer's profile before querying its catalog items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/merchants-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"website_id": "nordstrom.com"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `website_id` | string | Yes | Channel3 website id or domain, such as "nike.com". |
| `country` | string | No | ISO 3166-1 alpha-2 country, such as US or GB. Default US. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "countries": [
    "US"
  ],
  "description": "Nordstrom is an American upmarket fashion department store chain and retailer.",
  "id": "asdf",
  "logo_url": "https://cdn.trychannel3.com/logo-merchant-asdf",
  "name": "Nordstrom",
  "url": "nordstrom.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique Channel3 identifier for the merchant. |
| `name` | The display name of the retailer. |
| `url` | The primary domain name of the merchant's website. |
| `description` | A brief text description of the retailer's business. |
| `logo_url` | An HTTPS URL pointing to the merchant's logo asset. |
| `countries[]` | An ISO 3166-1 alpha-2 country code representing a market the merchant sells to. |

### Notes

- The `website_id` parameter accepts either a full domain like 'nordstrom.com' or an internal Channel3 merchant ID string.
- The `country` input defaults to 'US' and must be formatted as an ISO 3166-1 alpha-2 code.
- To search for retailers across multiple domains or by brand name, use [channel3-catalog/merchants-search](merchants-search.md).
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/merchants-get.json`](../../../catalog/models/channel3-catalog/merchants-get.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/merchants-get
