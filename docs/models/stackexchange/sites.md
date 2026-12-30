# Stack Exchange Sites API: pricing, parameters and code examples

`stackexchange/sites` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Fsites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Sites in the Stack Exchange network with the `site` parameter every other function takes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fsites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fsites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/sites"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/sites', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/sites", {});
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
	result, err := c.Run(ctx, "stackexchange/sites", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stackexchange/sites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `page` | number |  | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage.  |
| `pagesize` | number |  | Pagesize.  |

## Details

Returns a list of all sites across the Stack Exchange network, including their names, URLs, target audiences, and status. It accepts pagination parameters and an optional application key to access deeper result pages and increase request quotas.

### Use cases

- Look up the `api_site_parameter` string required to query other Stack Exchange endpoints.
- Enumerate all active community forums and their topic domains within the Stack Exchange network.
- Filter for main sites versus meta sites using their site type and operational state.
- Track network growth and site history using historical launch dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/sites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `page` | number | No | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage. |
| `pagesize` | number | No | Pagesize. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "has_more": true,
  "observed_at_ms": 1798441805502,
  "page": 1,
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 299
  },
  "sites": [
    {
      "api_site_parameter": "stackoverflow",
      "audience": "professional and enthusiast programmers",
      "launch_date_ms": 1221436800000,
      "name": "Stack Overflow",
      "site_state": "normal",
      "site_type": "main_site",
      "site_url": "https://stackoverflow.com"
    }
  ],
  "source_url": "https://api.stackexchange.com/2.3/sites?page=1&pagesize=100&filter=%217ry9ouLWcQWrdWSzrv7eT0TX0kxJ.zt0R1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of site records returned in the current page. |
| `has_more` | Whether additional pages of sites are available beyond the current page. |
| `page` | The current page number of the result set. |
| `quota.remaining` | The number of remaining API requests allowed for the client IP in the current daily period. |
| `sites[].api_site_parameter` | The URL-safe identifier string used as the site parameter in subsequent Stack Exchange API queries. |
| `sites[].name` | The public display name of the Stack Exchange network site. |
| `sites[].site_url` | The base web address of the site as a fully qualified URL. |
| `sites[].audience` | A brief description of the intended target demographic and subject matter of the site. |
| `sites[].launch_date_ms` | The launch timestamp of the site expressed in milliseconds since the Unix epoch. |
| `sites[].site_state` | The operational state of the site, such as 'normal'. |

### Notes

- Use the `api_site_parameter` returned here to populate the site parameter in content APIs like [stackexchange/search](search.md) or [stackexchange/question](question.md).
- Anonymous requests are limited to 300 calls per day and cannot fetch pages past page 25; providing a valid `key` unlocks pages above 25 and raises the limit to 10,000 daily requests.
- Pagination is controlled using the `page` and `pagesize` parameters, and `has_more` indicates if more records exist.
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/sites.json`](../../../catalog/models/stackexchange/sites.json) · Store page: https://www.sandbase.ai/model/stackexchange/sites
