# skills.sh Leaderboard API: pricing, parameters and code examples

`skills-sh/list-leaderboard` · data API · skills.sh · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/skills-sh.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=skills-sh%2Flist-leaderboard#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering the most-installed agent skills on skills.sh.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=skills-sh%2Flist-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=skills-sh%2Flist-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "skills-sh/list-leaderboard", "limit": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('skills-sh/list-leaderboard', {'limit': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("skills-sh/list-leaderboard", {
  "limit": 10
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
	result, err := c.Run(ctx, "skills-sh/list-leaderboard", sandbase.Params{
		"limit": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/skills-sh/list-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based skills.sh page (default 0). Each page holds 200 skills; use continuation to read a page in limit-sized steps.  |
| `board` | string |  | Leaderboard to list. Only all-time works; trending and hot were retired by skills.sh and return invalid_input.  |
| `limit` | number |  | Maximum skills to return (default 20, max 50). A call never crosses a 200-skill page, so the last call on a page can return fewer.  |
| `continuation` | string |  | Opaque cursor from a previous list_leaderboard response; it resumes exactly after the last skill returned.  |

## Details

Returns agent skills from the skills.sh all-time leaderboard ranked by total installs. Accepts optional parameters for page number, result limit, continuation cursor, and board selection. Only the "all-time" board is supported.

### Use cases

- Identify the most popular agent skills across the skills.sh ecosystem.
- Monitor total install volume metrics for leading skills over time.
- Seed a catalog of top-ranked skills for automated discovery workflows.
- Filter leading skills to check for official verification status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/skills-sh/list-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | Leaderboard to list. Only all-time works; trending and hot were retired by skills.sh and return invalid_input. |
| `continuation` | string | No | Opaque cursor from a previous list_leaderboard response; it resumes exactly after the last skill returned. |
| `limit` | number | No | Maximum skills to return (default 20, max 50). A call never crosses a 200-skill page, so the last call on a page can return fewer. |
| `page` | number | No | 0-based skills.sh page (default 0). Each page holds 200 skills; use continuation to read a page in limit-sized steps. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "all-time",
  "continuation": "page:0:10",
  "count": 10,
  "has_more": true,
  "items": [
    {
      "id": "vercel-labs/skills/find-skills",
      "installs": 4926076,
      "is_official": true,
      "name": "find-skills",
      "skill_id": "find-skills",
      "source": "vercel-labs/skills",
      "url": "https://www.skills.sh/vercel-labs/skills/find-skills"
    }
  ],
  "page": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | The name of the leaderboard returned, such as "all-time". |
| `continuation` | Opaque pagination token used to fetch the next set of items within the current page. |
| `count` | The number of skill records included in the items array. |
| `has_more` | Boolean indicating whether more skills are available to fetch. |
| `page` | The 0-based page index, where each full page contains 200 skills. |
| `items[].id` | The unique identifier of the skill combining the repository source and skill name. |
| `items[].installs` | The total count of all-time installs for the skill as an integer. |
| `items[].is_official` | Boolean indicating whether the skill is officially verified, or null if unverified. |
| `items[].name` | The display name of the skill. |
| `items[].url` | The direct web URL to the skill's page on skills.sh. |

### Notes

- The board parameter only accepts "all-time"; passing "trending" or "hot" results in an invalid_input error.
- Results are paginated into 200-skill pages; use the continuation token to step through records up to the maximum limit of 50 per call.
- Requests do not span across 200-skill boundaries, so calls near the end of a page may return fewer items than requested.
- To inspect full metadata for a returned skill, pass its identifier to [skills-sh/get-skill](get-skill.md).
- Data comes from skills.sh and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/skills-sh/list-leaderboard.json`](../../../catalog/models/skills-sh/list-leaderboard.json) · Store page: https://www.sandbase.ai/model/skills-sh/list-leaderboard
