# skills.sh Skill Search API: pricing, parameters and code examples

`skills-sh/search-skills` · data API · skills.sh · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/skills-sh.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=skills-sh%2Fsearch-skills#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding reusable AI agent skills by framework, tool, or capability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=skills-sh%2Fsearch-skills#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=skills-sh%2Fsearch-skills#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "skills-sh/search-skills", "query": "react"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('skills-sh/search-skills', {'query': 'react'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("skills-sh/search-skills", {
  "query": "react"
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
	result, err := c.Run(ctx, "skills-sh/search-skills", sandbase.Params{
		"query": "react",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/skills-sh/search-skills` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum matching skills to return (default 20, max 50).  |
| `query` | string | yes | Keyword to search skills.sh (for example, 'react' or 'browser').  |

## Details

The skills.sh Search Skills API queries the Agent Skills Open Directory for reusable AI agent capabilities matching a specific keyword. It accepts a search query string and an optional limit on the number of results to return. Responses contain matching skill listings with their install counts, source repositories, identifiers, and directory URLs.

### Use cases

- Finding framework-specific capabilities, such as React or Next.js best practices, for coding agents.
- Discovering agent integrations for external services and platforms like Lark or Slack.
- Ranking potential tool candidates by comparing installation counts across matching query results.
- Automating agent setup by looking up relevant skill identifiers based on incoming user prompts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/skills-sh/search-skills" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "query": "react"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum matching skills to return (default 20, max 50). |
| `query` | string | Yes | Keyword to search skills.sh (for example, 'react' or 'browser'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "items": [
    {
      "id": "vercel-labs/agent-skills/vercel-react-best-practices",
      "installs": 1020830,
      "is_official": null,
      "name": "vercel-react-best-practices",
      "skill_id": "vercel-react-best-practices",
      "source": "vercel-labs/agent-skills",
      "url": "https://www.skills.sh/vercel-labs/agent-skills/vercel-react-best-practices"
    }
  ],
  "query": "react"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of skill records returned in the current response. |
| `query` | The keyword string submitted in the search request. |
| `items[].id` | Full unique identifier of the skill, typically formatted as source path followed by skill name. |
| `items[].name` | Display name of the agent skill. |
| `items[].skill_id` | Short name or slug identifier for the skill. |
| `items[].source` | Namespace, domain, or repository path where the skill originates. |
| `items[].installs` | Total recorded installation count for the skill as an integer. |
| `items[].is_official` | Boolean flag indicating if the skill is officially verified, or null if unassigned. |
| `items[].url` | Full web URL to the skill's details page on skills.sh. |

### Notes

- The limit parameter controls the number of returned items, defaulting to 20 with a maximum of 50.
- The search query performs keyword matching against skill identifiers, names, and source namespaces.
- Use the returned items[].id value with [skills-sh/get-skill](get-skill.md) to inspect detailed metadata and code for a specific skill.
- To retrieve top-ranked skills without filtering by keyword, use [skills-sh/list-leaderboard](list-leaderboard.md).
- Data comes from skills.sh and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/skills-sh/search-skills.json`](../../../catalog/models/skills-sh/search-skills.json) · Store page: https://www.sandbase.ai/model/skills-sh/search-skills
