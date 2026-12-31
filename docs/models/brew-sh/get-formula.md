# Homebrew Formula Details API: pricing, parameters and code examples

`brew-sh/get-formula` · data API · Homebrew · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/homebrew.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brew-sh%2Fget-formula#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a specific Homebrew CLI formula by name or formulae.brew.sh URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brew-sh%2Fget-formula#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brew-sh%2Fget-formula#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brew-sh/get-formula", "name": "ca-certificates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brew-sh/get-formula', {'name': 'ca-certificates'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brew-sh/get-formula", {
  "name": "ca-certificates"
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
	result, err := c.Run(ctx, "brew-sh/get-formula", sandbase.Params{
		"name": "ca-certificates",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brew-sh/get-formula` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A formulae.brew.sh formula URL such as 'https://formulae.brew.sh/formula/jq'.  |
| `name` | string |  | Homebrew formula name (for example, 'jq', 'ripgrep', or 'python@3.13'). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.+@\-]*$.  |

## Details

Returns package metadata and usage statistics for a specific Homebrew CLI formula. Requests accept either a formula name or a formulae.brew.sh formula URL. The response includes version strings, dependency lists, licensing, and installation counts over 30, 90, and 365 days.

### Use cases

- Checking the latest stable version and license of a command-line tool before installation.
- Evaluating package adoption trends using 30-day, 90-day, and 365-day installation counts.
- Detecting whether a CLI formula is marked as deprecated or disabled.
- Auditing formula runtime and build dependencies for package compatibility.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brew-sh/get-formula" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "ca-certificates"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Homebrew formula name (for example, 'jq', 'ripgrep', or 'python@3.13'). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.+@\-]*$. |
| `url` | string | No | A formulae.brew.sh formula URL such as 'https://formulae.brew.sh/formula/jq'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aliases": [],
  "build_dependencies": [],
  "dependencies": [],
  "deprecated": false,
  "desc": "Mozilla CA certificate store",
  "disabled": false,
  "full_name": "ca-certificates",
  "head_version": null,
  "homepage": "https://curl.se/docs/caextract.html",
  "installs_30d": 699768,
  "installs_365d": 5683277,
  "installs_90d": 1712805,
  "keg_only": false,
  "license": "MPL-2.0",
  "name": "ca-certificates",
  "revision": 0,
  "source_url": "https://formulae.brew.sh/api/formula/ca-certificates.json",
  "stable_version": "2026-12-03",
  "tap": "homebrew/core",
  "url": "https://formulae.brew.sh/formula/ca-certificates"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The short identifier for the formula. |
| `desc` | A brief text summary of what the formula provides. |
| `homepage` | The URL to the upstream project's homepage or documentation. |
| `license` | The software license identifier applied to the formula. |
| `stable_version` | The current stable release version string or date code for the formula. |
| `deprecated` | A boolean indicating whether the formula has been deprecated by Homebrew maintainers. |
| `disabled` | A boolean indicating whether the formula is disabled and unavailable for installation. |
| `dependencies` | An array of formula names required as runtime dependencies. |
| `installs_30d` | The number of successful formula installations recorded over the past 30 days. |
| `tap` | The repository source for the formula, such as 'homebrew/core'. |

### Notes

- You can identify the target package either by passing `name` (matching regex `^[A-Za-z0-9][A-Za-z0-9_.+@\-]*$`) or a complete `url` pointing to `formulae.brew.sh/formula/<name>`.
- `head_version` can be null when the formula does not define an active HEAD or development branch build.
- To retrieve metadata for macOS GUI applications rather than CLI packages, use [brew-sh/get-cask](get-cask.md).
- To find the most popular formulas across the ecosystem instead of querying individual packages, use [brew-sh/list-top-installs](list-top-installs.md).
- Data comes from Homebrew and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brew-sh/get-formula.json`](../../../catalog/models/brew-sh/get-formula.json) · Store page: https://www.sandbase.ai/model/brew-sh/get-formula
