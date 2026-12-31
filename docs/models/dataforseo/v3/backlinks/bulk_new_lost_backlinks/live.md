# DataForSEO Bulk New and Lost Backlinks API: pricing, parameters and code examples

`dataforseo/v3/backlinks/bulk_new_lost_backlinks/live` · data API · DataForSEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../../../docs/platforms/dataforseo.md) · [Browse by type](../../../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dataforseo%2Fv3%2Fbacklinks%2Fbulk_new_lost_backlinks%2Flive#inspect)

**Price:** variable (reference: $0.024072) · **Modes:** sync

New and lost backlink counts since a date for up to 1,000 targets.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.024072**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fbacklinks%2Fbulk_new_lost_backlinks%2Flive#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fbacklinks%2Fbulk_new_lost_backlinks%2Flive#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dataforseo/v3/backlinks/bulk_new_lost_backlinks/live", "targets": ["nike.com", "adidas.com"]}'
```

**Python** ([sdk/python](../../../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dataforseo/v3/backlinks/bulk_new_lost_backlinks/live', {'targets': ['nike.com', 'adidas.com']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dataforseo/v3/backlinks/bulk_new_lost_backlinks/live", {
  "targets": [
    "nike.com",
    "adidas.com"
  ]
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "dataforseo/v3/backlinks/bulk_new_lost_backlinks/live", sandbase.Params{
		"targets": []any{"nike.com", "adidas.com"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dataforseo/v3/backlinks/bulk_new_lost_backlinks/live` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `targets` | array |  | Array of domains, subdomains or page URLs (up to 1,000).  |
| `date_from` | string |  | Optional start date, "yyyy-mm-dd".  |

## Details

Returns the number of new and lost backlinks for each target you send. A target can be a domain, a subdomain or a page URL, and one call accepts up to 1,000 targets. Add `date_from` to set the start date of the count.

### Use cases

- Compare link growth between competing domains, such as nike.com and adidas.com, in one call.
- Flag domains in a client portfolio that lost many backlinks in the period.
- Rank a long list of prospect sites by `new_backlinks` to find those gaining links fastest.
- Track link churn for specific pages by passing page URLs as targets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dataforseo/v3/backlinks/bulk_new_lost_backlinks/live" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"targets": ["nike.com", "adidas.com"]}'
```

The result is returned in `outputs[0]`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Optional start date, "yyyy-mm-dd". |
| `targets` | array | No | Array of domains, subdomains or page URLs (up to 1,000). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "status_code": 20000,
  "status_message": "Ok.",
  "tasks": [
    {
      "data": {
        "api": "backlinks",
        "function": "bulk_new_lost_backlinks",
        "targets": [
          "nike.com"
        ]
      },
      "id": "11030828-2190-0349-0000-7da41015310a",
      "path": [
        "v3"
      ],
      "result": [
        {
          "items": [
            {
              "lost_backlinks": 536609,
              "new_backlinks": 426575,
              "target": "nike.com"
            }
          ],
          "items_count": 2
        }
      ],
      "result_count": 1,
      "status_code": 20000,
      "status_message": "Ok.",
      "time": "0.2283 sec."
    }
  ],
  "tasks_count": 1,
  "tasks_error": 0,
  "time": "0.2391 sec.",
  "version": "0.1.20261022"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tasks[].result[].items[].target` | The domain, subdomain or page URL that the counts belong to. It matches a value from your `targets` list. |
| `tasks[].result[].items[].new_backlinks` | Number of new backlinks found for the target in the period. |
| `tasks[].result[].items[].lost_backlinks` | Number of backlinks lost by the target in the period. |
| `tasks[].result[].items_count` | Number of target rows returned in this result. |
| `tasks[].data.targets` | The targets the task received, echoed from your request. |
| `tasks[].id` | Unique ID of the task. |
| `tasks[].status_code / tasks[].status_message` | Status of the task. `20000` with `Ok.` means it succeeded. |
| `tasks_count / tasks_error` | Number of tasks in the call and how many of them failed. |

### Notes

- Send the targets in one `targets` array. This is cheaper in calls than one request per domain.
- Use `date_from` in `yyyy-mm-dd` format to set the start date. The request above left it out.
- Each row holds only counts. To see the actual links, call [DataForSEO Backlinks List](../backlinks/live.md).
- For new and lost referring domains instead of backlinks, use [DataForSEO Backlinks Bulk New and Lost Referring Domains](../bulk_new_lost_referring_domains/live.md).

### Pricing

Billed at the actual cost of each call, about $0.024072 for the request above. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dataforseo/v3/backlinks/bulk_new_lost_backlinks/live.json`](../../../../../../catalog/models/dataforseo/v3/backlinks/bulk_new_lost_backlinks/live.json) · Store page: https://www.sandbase.ai/model/dataforseo/v3/backlinks/bulk_new_lost_backlinks/live
