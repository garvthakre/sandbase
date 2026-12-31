# Homebrew Cask Details API: pricing, parameters and code examples

`brew-sh/get-cask` · data API · Homebrew · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/homebrew.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brew-sh%2Fget-cask#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a specific Homebrew macOS cask application by token or formulae.brew.sh URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brew-sh%2Fget-cask#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brew-sh%2Fget-cask#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brew-sh/get-cask", "token_param": "firefox"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brew-sh/get-cask', {'token_param': 'firefox'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brew-sh/get-cask", {
  "token_param": "firefox"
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
	result, err := c.Run(ctx, "brew-sh/get-cask", sandbase.Params{
		"token_param": "firefox",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brew-sh/get-cask` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A formulae.brew.sh cask URL such as 'https://formulae.brew.sh/cask/firefox'.  |
| `token_param` | string |  | Homebrew cask token (for example, 'firefox' or 'visual-studio-code'). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.+@\-]*$.  |

## Details

This API returns metadata and install analytics for a single Homebrew macOS cask application. It provides package details such as the application name, version, download URL, SHA-256 checksum, and install counts across 30, 90, and 365 days. Lookups accept either a cask token string or a full formulae.brew.sh cask URL.

### Use cases

- Fetch direct download URLs and SHA-256 checksums to verify macOS application installers.
- Track 30-day, 90-day, and 365-day installation metrics to measure cask popularity over time.
- Check whether an application handles its own updates or has been flagged as deprecated or disabled.
- Verify the current upstream version of a macOS application when managing workstation software deployments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brew-sh/get-cask" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"token_param": "firefox"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `token_param` | string | No | Homebrew cask token (for example, 'firefox' or 'visual-studio-code'). Pattern: ^[A-Za-z0-9][A-Za-z0-9_.+@\-]*$. |
| `url` | string | No | A formulae.brew.sh cask URL such as 'https://formulae.brew.sh/cask/firefox'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auto_updates": true,
  "deprecated": false,
  "desc": "Web browser",
  "disabled": false,
  "download_url": "https://download-installer.cdn.mozilla.net/pub/firefox/releases/162.0.2/mac/en-US/Firefox%20162.0.2.dmg",
  "full_token": "firefox",
  "homepage": "https://www.mozilla.org/firefox/",
  "installs_30d": 74390,
  "installs_365d": 252989,
  "installs_90d": 116347,
  "names": [
    "Mozilla Firefox"
  ],
  "sha256": "ee89a010cdb8febbc9883fa48b690f5c301971a0ea40050920242a50bacb62e6",
  "source_url": "https://formulae.brew.sh/api/cask/firefox.json",
  "tap": "homebrew/cask",
  "token": "firefox",
  "url": "https://formulae.brew.sh/cask/firefox",
  "version": "162.0.2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `token` | Unique identifier string for the cask used in Homebrew commands. |
| `names[]` | Display name of the application. |
| `version` | Current release version string of the cask. |
| `desc` | Brief description of the application. |
| `download_url` | Direct URL to download the cask installer file. |
| `sha256` | Hexadecimal SHA-256 checksum of the installer package. |
| `auto_updates` | Boolean flag indicating whether the application updates itself independently of Homebrew. |
| `installs_30d` | Total number of cask installations recorded over the preceding 30 days. |

### Notes

- Lookups require either `token_param` (formatted as an alphanumeric string permitting `_`, `.`, `+`, `@`, and `-`) or a `url` pointing to a formulae.brew.sh cask page.
- To inspect command-line binaries and libraries instead of GUI applications, use [brew-sh/get-formula](get-formula.md).
- To browse global package rankings and aggregate installation totals, use [brew-sh/list-top-installs](list-top-installs.md).
- Data comes from Homebrew and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brew-sh/get-cask.json`](../../../catalog/models/brew-sh/get-cask.json) · Store page: https://www.sandbase.ai/model/brew-sh/get-cask
