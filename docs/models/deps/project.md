# deps.dev Project API: pricing, parameters and code examples

`deps/project` · data API · deps.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deps-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=deps%2Fproject#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Assess the repository behind a package (`related_projects[].project_id` from `version`, or a pasted GitHub/GitLab/Bitbucket URL): popularity and OpenSSF Scorecard security posture.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fproject#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fproject#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "deps/project", "project_id": "github.com/puppeteer/puppeteer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('deps/project', {'project_id': 'github.com/puppeteer/puppeteer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("deps/project", {
  "project_id": "github.com/puppeteer/puppeteer"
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
	result, err := c.Run(ctx, "deps/project", sandbase.Params{
		"project_id": "github.com/puppeteer/puppeteer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/deps/project` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `project_id` | string | yes | `github.com/owner/repo` (also gitlab.com, bitbucket.org), a pasted repository URL, or the site's `github/owner/repo` form.  |

## Details

Returns repository metadata and OpenSSF Scorecard evaluations for a specific source code project hosted on services like GitHub, GitLab, or Bitbucket. It requires a `project_id`, which can be formatted as a repository path, platform URL, or canonical project string.

### Use cases

- Evaluate the security posture of an open-source dependency using automated OpenSSF checks.
- Inspect project popularity metrics such as star, fork, and open issue counts.
- Resolve metadata for a project linked via the `related_projects` field in [deps/version](version.md).
- Audit compliance requirements such as the presence of a security policy or open-source license.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/deps/project" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"project_id": "github.com/puppeteer/puppeteer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | Yes | `github.com/owner/repo` (also gitlab.com, bitbucket.org), a pasted repository URL, or the site's `github/owner/repo` form. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "JavaScript API for Chrome and Firefox",
  "forks_count": 9589,
  "homepage": "https://pptr.dev",
  "host": "github.com",
  "license": "Apache-2.0",
  "observed_at_ms": 1798477987216,
  "open_issues_count": 187,
  "project_id": "github.com/puppeteer/puppeteer",
  "repository_url": "https://github.com/puppeteer/puppeteer",
  "scorecard": {
    "checks": [
      {
        "details": [],
        "documentation_url": "https://github.com/ossf/scorecard/blob/d1fab88f54636ff366076edfc5c239f97b3c8e66/docs/checks.md#code-review",
        "name": "Code-Review",
        "reason": "all changesets reviewed",
        "score": 10
      }
    ],
    "date": "2026-08-24T00:00:00Z",
    "overall_score": 8.3,
    "repository_commit": "8ac76fdbdee170902a2ac4e831c9c82cafe17b65",
    "scorecard_version": "v5.5.1-0.20260815060127-d1fab88f5463"
  },
  "source_url": "https://api.deps.dev/v3/projects/github.com%2Fpuppeteer%2Fpuppeteer",
  "stars_count": 95983,
  "url": "https://deps.dev/project/github/puppeteer%2Fpuppeteer"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `project_id` | The canonical repository identifier, formatted as host/owner/repo. |
| `license` | The detected SPDX license identifier for the repository. |
| `stars_count` | Total count of stars awarded to the source repository on its hosting platform. |
| `open_issues_count` | Total number of currently open issues reported on the project repository. |
| `scorecard.overall_score` | Aggregate security score computed by OpenSSF Scorecard on a scale from 0 to 10. |
| `scorecard.date` | ISO 8601 timestamp representing when the Scorecard checks were executed. |
| `scorecard.checks[].name` | The standard name of the individual OpenSSF evaluation check. |
| `scorecard.checks[].score` | Numeric score assigned to the specific check, scaled from 0 to 10. |
| `scorecard.checks[].reason` | Human-readable explanation of how the check's score was determined. |
| `observed_at_ms` | Unix millisecond timestamp recording when deps.dev last updated its data for this project. |

### Notes

- Accepts multiple formats for `project_id`, including standard paths (`github.com/owner/repo`), full URLs (`https://github.com/owner/repo`), or site forms (`github/owner/repo`).
- To obtain a relevant `project_id` from a package release, query [deps/version](version.md) and inspect the `related_projects` array.
- Some projects or newly created repositories may lack an OpenSSF Scorecard assessment, in which case the `scorecard` object or individual checks may be empty.
- Data comes from deps.dev and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/deps/project.json`](../../../catalog/models/deps/project.json) · Store page: https://www.sandbase.ai/model/deps/project
