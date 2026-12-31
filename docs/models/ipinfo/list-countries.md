# IPinfo Country IP Space API: pricing, parameters and code examples

`ipinfo/list-countries` · data API · IPinfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ipinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ipinfo%2Flist-countries#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or searching country-level IP space pages on ipinfo.io.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ipinfo%2Flist-countries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ipinfo%2Flist-countries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ipinfo/list-countries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ipinfo/list-countries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ipinfo/list-countries", {});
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
	result, err := c.Run(ctx, "ipinfo/list-countries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ipinfo/list-countries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum countries to return (default 50).  |
| `query` | string |  | Optional case-insensitive country name or ISO-2 code filter.  |

## Details

The IPinfo List Countries API returns a list of countries indexed in IPinfo's IP address directory, including their two-letter ISO codes and directory URLs. It accepts an optional text query to filter by country name or code, and an optional limit parameter to control response size. No request parameters are required.

### Use cases

- Populating country selection interfaces with valid ISO-2 codes and display names.
- Resolving country names to their respective two-letter ISO-2 identifiers.
- Retrieving web directory links to browse localized country IP address space.
- Auditing which countries and territories are indexed in the IP directory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ipinfo/list-countries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum countries to return (default 50). |
| `query` | string | No | Optional case-insensitive country name or ISO-2 code filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "code": "AO",
      "name": "Angola",
      "url": "https://ipinfo.io/countries/ao"
    }
  ],
  "returned": 50,
  "total_countries": 250,
  "url": "https://ipinfo.io/countries"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of country objects matching the request parameters. |
| `items[].code` | Two-letter ISO-2 country code, such as 'AO'. |
| `items[].name` | Full English name of the country. |
| `items[].url` | URL to the country's IP space summary page on ipinfo.io. |
| `returned` | Number of country objects returned in this response. |
| `total_countries` | Total number of countries indexed across the directory. |
| `url` | Base URL of the IPinfo country directory. |

### Notes

- The `limit` parameter sets the maximum number of items returned, defaulting to 50.
- The `query` parameter performs a case-insensitive match against both the country's full name and its ISO-2 code.
- To inspect specific IP addresses found within these countries, use [ipinfo/lookup-ip](lookup-ip.md).
- Data comes from IPinfo and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ipinfo/list-countries.json`](../../../catalog/models/ipinfo/list-countries.json) · Store page: https://www.sandbase.ai/model/ipinfo/list-countries
