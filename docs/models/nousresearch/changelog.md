# Hermes Agent Docs Changelog API: pricing, parameters and code examples

`nousresearch/changelog` · data API · Hermes Agent Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hermes-agent-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nousresearch%2Fchangelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what changed in the latest Hermes Agent releases or read the notes of a recent version.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fchangelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fchangelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nousresearch/changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nousresearch/changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nousresearch/changelog", {});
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
	result, err := c.Run(ctx, "nousresearch/changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nousresearch/changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in release titles or notes.  |
| `url` | string |  | Optionally the pasted https://hermes-agent.nousresearch.com/docs/changelog URL; it selects nothing extra. Pattern: ^https?://.  |
| `limit` | number |  | Releases to return, 1-10. Defaults to 5.  |
| `version` | string |  | Release tag, e.g. `v0.22.4` (a leading `v` is optional).  |
| `include_canary` | boolean |  | Include canary prereleases. Defaults to false.  |

## Details

This API returns the latest release notes and version changelogs for NousResearch Hermes Agent, ordered newest first. It accepts optional filters to search note text, target a specific release tag, control the result count, or include canary prereleases.

### Use cases

- Check the latest stable release version and update notes before upgrading Hermes Agent.
- Search recent changelogs for specific bug fixes or feature keywords.
- Retrieve release notes for a specific tag such as v1.1.2.
- Inspect upcoming canary prerelease builds to test experimental changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nousresearch/changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_canary` | boolean | No | Include canary prereleases. Defaults to false. |
| `limit` | number | No | Releases to return, 1-10. Defaults to 5. |
| `q` | string | No | Text to match in release titles or notes. |
| `url` | string | No | Optionally the pasted https://hermes-agent.nousresearch.com/docs/changelog URL; it selects nothing extra. Pattern: ^https?://. |
| `version` | string | No | Release tag, e.g. `v0.22.4` (a leading `v` is optional). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "feed_count": 10,
  "observed_at_ms": 1798475090886,
  "query": {
    "include_canary": false,
    "limit": 5,
    "q": null,
    "version": null
  },
  "releases": [
    {
      "notes": "# Hermes Agent v1.1.2\n\n**Release Date:** December 27, 2026\n\nPatch release. This tag rolls up the 343 PRs merged since v1.1.1 into a stable release for every ...",
      "prerelease": false,
      "published_at": "2026-12-28T02:40:07Z",
      "title": "Hermes Agent v1.1.2",
      "url": "https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2",
      "version": "v1.1.2"
    }
  ],
  "releases_url": "https://github.com/NousResearch/hermes-agent/releases",
  "source_url": "https://github.com/NousResearch/hermes-agent/releases.atom"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of release records returned in the current response. |
| `feed_count` | The total number of recent releases available in the source feed, typically up to 10. |
| `observed_at_ms` | Timestamp in milliseconds indicating when the release feed was checked. |
| `releases[].version` | The release version tag, such as 'v1.1.2'. |
| `releases[].title` | The title of the release as published on GitHub. |
| `releases[].notes` | The Markdown-formatted release notes and changelog text. |
| `releases[].prerelease` | Boolean flag indicating whether the release is marked as a canary or prerelease. |
| `releases[].published_at` | The publication date and time formatted as an ISO 8601 UTC string. |
| `releases[].url` | Direct URL pointing to the release page on GitHub. |

### Notes

- The underlying feed only contains the 10 most recent releases; versions older than this window cannot be retrieved via this endpoint.
- Canary prereleases are omitted by default unless `include_canary` is set to `true`.
- The `version` parameter accepts tags with or without the leading `v` (for example, `v1.1.2` or `1.1.2`).
- To search documentation content rather than release logs, use [nousresearch/search-docs](search-docs.md).
- Data comes from Hermes Agent Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nousresearch/changelog.json`](../../../catalog/models/nousresearch/changelog.json) · Store page: https://www.sandbase.ai/model/nousresearch/changelog
