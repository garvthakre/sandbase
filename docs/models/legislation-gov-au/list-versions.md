# Federal Register of Legislation Title Versions API: pricing, parameters and code examples

`legislation-gov-au/list-versions` · data API · Federal Register of Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register-of-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legislation-gov-au%2Flist-versions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking point-in-time compilations, start/end dates, registration IDs, and amendment history for a specific Federal Register title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-au%2Flist-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-au%2Flist-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legislation-gov-au/list-versions", "title_id": "C2004A03712"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legislation-gov-au/list-versions', {'title_id': 'C2004A03712'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legislation-gov-au/list-versions", {
  "title_id": "C2004A03712"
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
	result, err := c.Run(ctx, "legislation-gov-au/list-versions", sandbase.Params{
		"title_id": "C2004A03712",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legislation-gov-au/list-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum versions per page ($top, default 20, max 100).  |
| `offset` | number |  | Zero-based item offset ($skip, default 0).  |
| `title_id` | string | yes | Register title ID (e.g. C2004A03712) or legislation.gov.au URL.  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API retrieves point-in-time compilation versions for Australian Commonwealth legislation. It requires a title ID or legislation.gov.au URL and returns current and historical versions with effective dates and amendment metadata.

### Use cases

- Determine which version of an Act or regulation was legally in force on a specific historical date.
- Track the complete sequence of compilations and amendments published for a statute over time.
- Check whether a specific legislation version contains unincorporated amendments that have not yet been consolidated.
- Retrieve compilation numbers and register IDs to cross-reference historical legal documents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legislation-gov-au/list-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title_id": "C2004A03712"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `limit` | number | No | Maximum versions per page ($top, default 20, max 100). |
| `offset` | number | No | Zero-based item offset ($skip, default 0). |
| `title_id` | string | Yes | Register title ID (e.g. C2004A03712) or legislation.gov.au URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "compilation_number": "0",
      "end": "1990-02-14T00:00:00",
      "has_unincorporated_amendments": false,
      "is_current": false,
      "is_latest": false,
      "name": "Privacy Act 1988",
      "register_id": "C2004A03712",
      "registered_at": "2005-01-01T00:00:00",
      "start": "1988-12-14T00:00:00",
      "status": "InForce",
      "title_id": "C2004A03712"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://api.prod.legislation.gov.au/v1/versions?%24filter=titleId+eq+%27C2004A03712%27&%24orderby=start+asc&%24top=20&%24skip=0&%24count=true",
  "title_id": "C2004A03712",
  "total_count": 112
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title_id` | The unique identifier of the overall legislation title on the Federal Register of Legislation. |
| `items[].name` | The legal name of the legislation title. |
| `items[].compilation_number` | The official sequential compilation number as a string, or null if unassigned. |
| `items[].start` | The ISO 8601 timestamp marking the start of the period when this compilation was in force. |
| `items[].end` | The ISO 8601 timestamp marking the end of the period when this compilation was in force. |
| `items[].status` | The legal status of the compilation, such as 'InForce'. |
| `items[].is_current` | Boolean indicating whether this compilation is the version currently in force. |
| `items[].has_unincorporated_amendments` | Boolean indicating if later amendments have been enacted but not yet consolidated into this compilation text. |
| `total_count` | The total number of compilation versions registered for this title. |
| `continuation` | An opaque token representing the offset cursor to request the next page of versions. |

### Notes

- The `title_id` parameter accepts either an alphanumeric register ID (such as 'C2004A03712') or a full legislation.gov.au URL.
- Pagination accepts a `limit` up to 100 (default 20) and can be traversed using either `offset` or the `continuation` token.
- To find a valid title ID, search for acts and legislative instruments using [legislation-gov-au/search-titles](search-titles.md) or inspect title details via [legislation-gov-au/get-title](get-title.md).
- Data comes from Federal Register of Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legislation-gov-au/list-versions.json`](../../../catalog/models/legislation-gov-au/list-versions.json) · Store page: https://www.sandbase.ai/model/legislation-gov-au/list-versions
