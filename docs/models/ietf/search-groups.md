# IETF Datatracker Working Group Search API: pricing, parameters and code examples

`ietf/search-groups` · data API · IETF Datatracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ietf-datatracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ietf%2Fsearch-groups#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding IETF working group charters, mailing lists, archives, and status for a protocol area.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ietf%2Fsearch-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ietf%2Fsearch-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ietf/search-groups", "acronym": "httpbis"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ietf/search-groups', {'acronym': 'httpbis'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ietf/search-groups", {
  "acronym": "httpbis"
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
	result, err := c.Run(ctx, "ietf/search-groups", sandbase.Params{
		"acronym": "httpbis",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ietf/search-groups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of groups to return (default 20, max 100).  |
| `query` | string |  | Group name substring (e.g. 'HTTP', 'Security', 'DNS').  |
| `state` | string |  | Optional group state filter ('active' or 'conclude').  |
| `acronym` | string |  | Exact group acronym (e.g. 'httpbis', 'quic', 'tls', 'oauth').  |

## Details

This API searches IETF working groups, research groups, and technical areas, returning status details, descriptions, and mailing list configurations. Requests can filter by exact group acronym, name substring, or lifecycle state, with an optional limit on returned records.

### Use cases

- Locating the official discussion mailing list and public archive URLs for a specific working group.
- Checking whether a protocol working group is currently active or has concluded.
- Finding group acronyms and Datatracker IDs related to specific networking topics such as DNS or HTTP.
- Retrieving the charter description and Datatracker landing page for an active standards body.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ietf/search-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"acronym": "httpbis"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `acronym` | string | No | Exact group acronym (e.g. 'httpbis', 'quic', 'tls', 'oauth'). |
| `limit` | number | No | Maximum number of groups to return (default 20, max 100). |
| `query` | string | No | Group name substring (e.g. 'HTTP', 'Security', 'DNS'). |
| `state` | string | No | Optional group state filter ('active' or 'conclude'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "acronym": "httpbis",
      "description": "Hypertext Transfer Protocol (HTTP) is an Internet Standard defined in STD 97 / RFC 9110, with caching behavior in RFC 9111. HTTP semantics are used in multip...",
      "group_type": "wg",
      "id": 1718,
      "list_archive": "http://lists.w3.org/Archives/Public/ietf-http-wg/",
      "list_email": "ietf-http-wg@w3.org",
      "name": "HTTP",
      "state": "active",
      "url": "https://datatracker.ietf.org/wg/httpbis/about/"
    }
  ],
  "source_url": "https://datatracker.ietf.org/api/v1/group/group/?format=json&acronym=httpbis&limit=20",
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].acronym` | Official short code identifier for the group, such as 'httpbis' or 'quic'. |
| `items[].name` | Full human-readable title of the group. |
| `items[].state` | Operational lifecycle status of the group, such as 'active' or 'conclude'. |
| `items[].group_type` | Category identifier indicating the structure type, such as 'wg' for working group. |
| `items[].id` | Unique integer identifier assigned to the group in Datatracker. |
| `items[].description` | Charter overview describing the group's technical scope and responsibilities. |
| `items[].list_email` | Primary email address used for submitting messages to the group's mailing list. |
| `items[].list_archive` | URL where historical email discussions for the group are publicly archived. |
| `items[].url` | Web address of the group's overview and charter page on datatracker.ietf.org. |
| `total_count` | Total number of group records returned in the response array. |

### Notes

- The `limit` parameter controls response size, defaulting to 20 with an allowed maximum of 100.
- The `state` parameter accepts exact status filters, primarily 'active' or 'conclude'.
- To look up drafts or RFC documents associated with a group, query [ietf/search-documents](search-documents.md).
- Data comes from IETF Datatracker and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ietf/search-groups.json`](../../../catalog/models/ietf/search-groups.json) · Store page: https://www.sandbase.ai/model/ietf/search-groups
