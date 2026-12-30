# Hermes Agent Docs Overview API: pricing, parameters and code examples

`nousresearch/overview` · data API · Hermes Agent Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hermes-agent-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nousresearch%2Foverview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When an agent has the Hermes Agent homepage or the Hermes Desktop page and needs what Hermes Agent is, how to install it (curl or PowerShell one-liner), or where the desktop app comes from.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Foverview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Foverview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nousresearch/overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nousresearch/overview', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nousresearch/overview", {});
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
	result, err := c.Run(ctx, "nousresearch/overview", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nousresearch/overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | The landing page URL, https://hermes-agent.nousresearch.com/ or /desktop. Defaults to the homepage. Pattern: ^https?://.  |
| `max_chars` | number |  | Cut `readme` to this many characters. The whole README is returned when omitted.  |

## Details

This API retrieves high-level documentation and installation details for Hermes Agent from its official repository and landing pages. It accepts an optional landing page URL and an optional character limit to truncate the returned README Markdown.

### Use cases

- Retrieve one-line shell commands to install Hermes Agent across Linux, macOS, WSL2, or Windows.
- Check key capabilities and feature highlights before integrating or running the agent.
- Access canonical documentation and repository links directly from an automated workflow.
- Fetch the introductory project README in Markdown format with customizable length limits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nousresearch/overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `readme` to this many characters. The whole README is returned when omitted. |
| `url` | string | No | The landing page URL, https://hermes-agent.nousresearch.com/ or /desktop. Defaults to the homepage. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "desktop_packages": "Download the macOS or Windows package from the\n[Hermes website](https://hermesagent.com/). Linux AppImages are\nbuilt on canary and opt-in `--with linux` stab...",
  "features": [
    {
      "description": "Full TUI with multiline editing, slash-command autocomplete, conversation history, interrupt-and-redirect, and streaming tool output.",
      "title": "A real terminal interface"
    }
  ],
  "install_commands": [
    {
      "command": "curl -fsSL https://hermesagent.com/install.sh | bash",
      "platform": "Linux / macOS / WSL2",
      "shell": "bash"
    }
  ],
  "license": "MIT",
  "links": {
    "desktop_guide": "https://hermesagent.com/docs/user-guide/desktop",
    "desktop_page": "https://hermesagent.com/desktop",
    "docs": "https://hermesagent.com/docs/",
    "installation": "https://hermesagent.com/docs/getting-started/installation",
    "repository": "https://github.com/NousResearch/hermes-agent"
  },
  "observed_at_ms": 1798475092017,
  "page": "home",
  "readme": "<h1 align=\"center\">Hermes Agent ☤</h1>\n\n<p align=\"center\">\n  <strong>The self-improving AI agent from <a href=\"https://nousresearch.com\">Nous Research</a></s...",
  "readme_chars": 17784,
  "readme_truncated": false,
  "source_urls": [
    "https://raw.githubusercontent.com/NousResearch/hermes-agent/main/README.md"
  ],
  "summary": "To verify your copy is authentic:",
  "title": "Hermes Agent",
  "url": "https://hermesagent.com/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `desktop_packages` | Installation notes and platform availability guidelines for the desktop application. |
| `features[].title` | Title of a key product capability. |
| `features[].description` | Detailed description of a key product capability. |
| `install_commands[].command` | Terminal command string used to install the agent. |
| `install_commands[].platform` | Target operating system for the given installation command. |
| `links.docs` | Direct URL to the full web-based documentation. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the data was extracted. |
| `readme` | Raw Markdown content from the project's README file. |
| `readme_truncated` | Boolean flag indicating whether the returned README text was cut short by max_chars. |
| `source_urls[]` | List of source file URLs used to generate the summary data. |

### Notes

- Set `max_chars` to truncate the `readme` string; when omitted, the full README is returned.
- The `url` parameter must match the pattern `^https?://` and defaults to the homepage if not provided.
- To retrieve full-length documentation guides instead of overview snippets, use [nousresearch/get-page](get-page.md).
- Data comes from Hermes Agent Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nousresearch/overview.json`](../../../catalog/models/nousresearch/overview.json) · Store page: https://www.sandbase.ai/model/nousresearch/overview
