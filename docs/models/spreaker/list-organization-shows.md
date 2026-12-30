# Spreaker List Organization Shows API: pricing, parameters and code examples

`spreaker/list-organization-shows` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Flist-organization-shows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate a network's podcasts after get_organization.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-organization-shows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-organization-shows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/list-organization-shows", "organization_id": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/list-organization-shows', {'organization_id': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/list-organization-shows", {
  "organization_id": 1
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
	result, err := c.Run(ctx, "spreaker/list-organization-shows", sandbase.Params{
		"organization_id": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/list-organization-shows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/organization/{slug}--{organization_id} URL (the id after the final `--` is used).  |
| `limit` | number |  | Page size, 1-100 (Spreaker caps pages at 100). Default 20.  |
| `cursor` | string |  | Opaque continuation from a previous page's next_cursor (offset-based on this endpoint). Pattern: ^offset:[0-9]{1,9}$.  |
| `organization_id` | number |  | Spreaker organization id.  |

## Details

This endpoint returns a list of podcast shows published under a specified Spreaker organization. It accepts either a numeric organization ID or an organization profile URL, with optional pagination settings.

### Use cases

- Enumerate all podcast shows owned by a media network or publishing group.
- Sync an organization's podcast catalog after retrieving network details via the get-organization endpoint.
- Audit active public shows managed under an enterprise podcast account.
- Build a directory or index page of shows produced by a specific podcast studio.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/list-organization-shows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"organization_id": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's next_cursor (offset-based on this endpoint). Pattern: ^offset:[0-9]{1,9}$. |
| `limit` | number | No | Page size, 1-100 (Spreaker caps pages at 100). Default 20. |
| `organization_id` | number | No | Spreaker organization id. |
| `url` | string | No | A www.spreaker.com/organization/{slug}--{organization_id} URL (the id after the final `--` is used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "items": [],
  "next_cursor": null,
  "observed_at_ms": 1798478205539
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of show items returned in the current response page. |
| `items` | The array containing the organization's podcast show records. |
| `next_cursor` | Continuation string formatted as offset:<number> to request the next page, or null if no further pages exist. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the response data was captured. |

### Notes

- Specify the target organization using either `organization_id` directly or via a Spreaker web `url` containing the ID suffix.
- Pagination is offset-based; page sizes are controlled by `limit` (between 1 and 100, default 20) and subsequent pages are retrieved using the `next_cursor` string.
- If an organization has no published shows, `items` returns an empty array and `next_cursor` is `null`.
- You can retrieve organization profile details using [spreaker/get-organization](get-organization.md) or view specific show details with [spreaker/get-show](get-show.md).
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/list-organization-shows.json`](../../../catalog/models/spreaker/list-organization-shows.json) · Store page: https://www.sandbase.ai/model/spreaker/list-organization-shows
