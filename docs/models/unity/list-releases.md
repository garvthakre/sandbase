# Unity Engine Docs, Releases & Packages List Releases API: pricing, parameters and code examples

`unity/list-releases` · data API · Unity Engine Docs, Releases & Packages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unity-engine-docs-releases-packages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unity%2Flist-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking the latest Unity 6 / LTS / Beta Editor versions, release dates, release notes URLs, and supported platforms.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unity%2Flist-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unity%2Flist-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unity/list-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unity/list-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unity/list-releases", {});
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
	result, err := c.Run(ctx, "unity/list-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unity/list-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of releases to return (default 5, max 25).  |
| `offset` | number |  | Zero-based offset (default 0).  |
| `stream` | string |  | Optional release stream filter (LTS, TECH, BETA, or ALPHA).  |
| `version` | string |  | Optional version prefix filter (e.g. '6000', '6000.0', '2022.3').  |
| `continuation` | string |  | Opaque offset cursor from a previous response.  |

## Details

This API lists official Unity Editor releases, providing version numbers, release streams, release notes URLs, and Unity Hub installation links. It accepts optional filters for release stream and version prefix, alongside pagination parameters.

### Use cases

- Checking for the most recent Unity LTS or Beta releases to keep development environments up to date.
- Automating Unity Editor installations in CI/CD pipelines using generated Unity Hub protocol URLs.
- Fetching markdown release notes URLs for specific Unity versions to track bug fixes and updates.
- Verifying supported operating systems for a designated Unity version before initiating an upgrade.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unity/list-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous response. |
| `limit` | number | No | Number of releases to return (default 5, max 25). |
| `offset` | number | No | Zero-based offset (default 0). |
| `stream` | string | No | Optional release stream filter (LTS, TECH, BETA, or ALPHA). |
| `version` | string | No | Optional version prefix filter (e.g. '6000', '6000.0', '2022.3'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "5",
  "items": [
    {
      "platforms": [
        "LINUX"
      ],
      "recommended": true,
      "release_date": "2026-12-17T13:32:51.741Z",
      "release_notes_url": "https://storage.googleapis.com/live-platform-resources-prd/templates/assets/6000_7_1f1_6b4b1ed985/6000_7_1f1_6b4b1ed985.md",
      "short_revision": "d6f3d73be958",
      "stream": "LTS",
      "unity_hub_url": "unityhub://6000.7.1f1/d6f3d73be958",
      "version": "6000.7.1f1"
    }
  ],
  "offset": 0,
  "source_url": "https://services.api.unity.com/unity/editor/release/v1/releases?limit=5&offset=0&order=RELEASE_DATE_DESC",
  "total": 1617
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].version` | Full Unity Editor version string, such as '6000.7.1f1'. |
| `items[].stream` | Release classification category, such as 'LTS', 'TECH', 'BETA', or 'ALPHA'. |
| `items[].release_date` | Timestamp indicating when the editor version was released, formatted in ISO 8601 UTC. |
| `items[].recommended` | Boolean flag indicating whether Unity recommends this specific release. |
| `items[].platforms[]` | Supported operating systems for the build, such as 'LINUX', 'MAC_OS', or 'WINDOWS'. |
| `items[].unity_hub_url` | Deep-link URI scheme used to trigger the editor installation directly in Unity Hub. |
| `items[].release_notes_url` | Direct URL pointing to the release notes markdown file for this version. |
| `items[].short_revision` | Short Git commit hash associated with the build. |
| `continuation` | Opaque cursor string used to retrieve the next page of results. |
| `total` | Total count of releases matching the specified query filters. |

### Notes

- Results can be paginated using either `offset` and `limit` (up to 25 items per page) or the `continuation` cursor token.
- The `stream` filter only accepts exact values: 'LTS', 'TECH', 'BETA', or 'ALPHA'.
- To find relevant documentation for a specific release, use [unity/get-doc-index](get-doc-index.md) to look up documented manuals and APIs.
- Data comes from Unity Engine Docs, Releases & Packages and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unity/list-releases.json`](../../../catalog/models/unity/list-releases.json) · Store page: https://www.sandbase.ai/model/unity/list-releases
