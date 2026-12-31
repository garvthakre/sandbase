# gov.br Agency Directory API: pricing, parameters and code examples

`gov-br/list-agencies` · data API · gov.br · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-br.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-br%2Flist-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Brazilian federal agency portals hosted on gov.br with an optional query to retrieve agency names, administrative groups, URLs, and slugs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-br%2Flist-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-br%2Flist-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-br/list-agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-br/list-agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-br/list-agencies", {});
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
	result, err := c.Run(ctx, "gov-br/list-agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-br/list-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Words to match in the portal name, slug or group, e.g. 'saude' or 'agencia nacional'.  |

## Details

Returns a directory of Brazilian federal executive agency portals hosted on www.gov.br, including their name, administrative group, URL, and slug. It accepts an optional search query string to filter records by agency name, slug, or group.

### Use cases

- Look up the portal slug for a ministry or agency before calling the news API.
- Retrieve the primary base URLs for Brazilian federal regulatory agencies and autarchies.
- Filter executive branch departments by administrative group, such as the Presidency or ministries.
- Build a local cache or dropdown selector of federal government portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-br/list-agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Words to match in the portal name, slug or group, e.g. 'saude' or 'agencia nacional'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "group": "Portais da Presidência da República",
      "name": "Planalto / Presidência da República",
      "slug": "planalto",
      "url": "https://www.gov.br/planalto"
    }
  ],
  "count": 67,
  "observed_at_ms": 1798437691747,
  "source_url": "https://www.gov.br/pt-br/canais-do-executivo-federal",
  "total_portals": 67
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[]` | List of government agency portal records matching the request. |
| `agencies[].group` | Administrative classification of the agency, such as presidency portals or ministries. |
| `agencies[].name` | Official title or display name of the government organization. |
| `agencies[].slug` | Unique URL path segment identifying the agency on www.gov.br. |
| `agencies[].url` | Direct HTTPS link to the agency's portal homepage. |
| `count` | Number of agency records included in the current response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the directory snapshot was recorded. |
| `source_url` | Official URL from which the directory listing was collected. |
| `total_portals` | Total number of portals cataloged in the complete directory. |

### Notes

- The `query` parameter matches substrings across `name`, `slug`, and `group` while ignoring letter case and Portuguese accents.
- Sending an empty JSON request body returns the complete list of cataloged federal portals.
- Agencies missing from this directory can still be queried in [gov-br/list-news](list-news.md) and [gov-br/read-page](read-page.md) by using the first path segment of their www.gov.br URL as the slug.
- Data comes from gov.br and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-br/list-agencies.json`](../../../catalog/models/gov-br/list-agencies.json) · Store page: https://www.sandbase.ai/model/gov-br/list-agencies
