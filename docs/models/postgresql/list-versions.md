# PostgreSQL Release Versions API: pricing, parameters and code examples

`postgresql/list-versions` · data API · PostgreSQL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/postgresql.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=postgresql%2Flist-versions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To check current and supported PostgreSQL release versions, latest minor versions, or end-of-life (EOL) dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Flist-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Flist-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "postgresql/list-versions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('postgresql/list-versions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("postgresql/list-versions", {});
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
	result, err := c.Run(ctx, "postgresql/list-versions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/postgresql/list-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `major` | string |  | Optional major version filter (e.g. '17', '18', '19').  |
| `supported_only` | boolean |  | If true, return only currently supported PostgreSQL major versions.  |

## Details

This API returns official PostgreSQL release series, their current support status, latest minor versions, and key lifecycle dates. It accepts optional parameters to filter by a specific major version or limit the response to active, supported releases.

### Use cases

- Check whether a specific PostgreSQL deployment has reached or is nearing its end-of-life (EOL) date.
- Automate notifications or dependency updates when a new minor release is available for an installed major version.
- Validate database version options in cloud deployment and provisioning tools.
- Track the latest stable PostgreSQL major version for documentation and environment setup.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/postgresql/list-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `major` | string | No | Optional major version filter (e.g. '17', '18', '19'). |
| `supported_only` | boolean | No | If true, return only currently supported PostgreSQL major versions. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "current_major": "19",
  "total_versions": 30,
  "versions": [
    {
      "current": true,
      "eol_date": "2031-11-19",
      "first_release_date": "2026-11-19",
      "latest_minor": "0",
      "latest_version": "19.0",
      "major": "19",
      "release_date": "2026-11-19",
      "supported": true
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of version entries returned in the current response. |
| `current_major` | The major version string representing the latest primary PostgreSQL release. |
| `total_versions` | The total count of all recorded PostgreSQL major release series. |
| `versions[].major` | The major release series identifier as a string, such as '19' or '18'. |
| `versions[].latest_version` | The full version string of the newest minor release in this major series. |
| `versions[].latest_minor` | The revision number of the most recent minor release in this major series. |
| `versions[].supported` | A boolean indicating whether the major version currently receives active maintenance and updates. |
| `versions[].current` | A boolean indicating whether this major version is the latest active production release. |
| `versions[].release_date` | The date of the most recent minor release in YYYY-MM-DD format. |
| `versions[].eol_date` | The scheduled or past end-of-life date for the major series in YYYY-MM-DD format. |

### Notes

- Pass 'major' as a string (such as '17') to return data for a single release series.
- Set 'supported_only' to true to exclude legacy major versions that have reached end-of-life.
- All dates, including 'first_release_date', 'release_date', and 'eol_date', use the ISO-8601 YYYY-MM-DD format.
- To track vulnerabilities for these releases, use [postgresql/list-security-advisories](list-security-advisories.md).
- Data comes from PostgreSQL and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/postgresql/list-versions.json`](../../../catalog/models/postgresql/list-versions.json) · Store page: https://www.sandbase.ai/model/postgresql/list-versions
