# shadcn/ui Get Color Palette API: pricing, parameters and code examples

`shadcn/get-color-palette` · data API · shadcn/ui · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shadcn-ui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=shadcn%2Fget-color-palette#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to retrieve official shadcn/ui light and dark theme CSS tokens for a base color.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fget-color-palette#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fget-color-palette#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "shadcn/get-color-palette", "color": "slate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('shadcn/get-color-palette', {'color': 'slate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("shadcn/get-color-palette", {
  "color": "slate"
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
	result, err := c.Run(ctx, "shadcn/get-color-palette", sandbase.Params{
		"color": "slate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/shadcn/get-color-palette` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `color` | string | yes | Base color name (e.g. 'slate', 'zinc', 'neutral', 'stone', 'gray', 'red', 'rose', 'orange', 'green', 'blue', 'yellow', 'violet').  |

## Details

This API returns the official shadcn/ui light and dark theme CSS color variables for a specified base color. It requires a single parameter specifying the color palette name, such as 'slate' or 'zinc'. The returned data provides token mappings suitable for Tailwind CSS configuration and CSS custom properties.

### Use cases

- Generate global CSS stylesheets with light and dark mode custom properties.
- Build interactive theme customizers and live preview interfaces for web applications.
- Automate project scaffolding scripts that configure Tailwind color variables.
- Sync local design token repositories with upstream shadcn/ui registry color schemes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/shadcn/get-color-palette" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"color": "slate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `color` | string | Yes | Base color name (e.g. 'slate', 'zinc', 'neutral', 'stone', 'gray', 'red', 'rose', 'orange', 'green', 'blue', 'yellow', 'violet'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "color": "slate",
  "dark_vars": {
    "accent": "217.2 32.6% 17.5%",
    "accent-foreground": "210 40% 98%",
    "background": "222.2 84% 4.9%",
    "border": "217.2 32.6% 17.5%",
    "card": "222.2 84% 4.9%",
    "card-foreground": "210 40% 98%",
    "chart-1": "220 70% 50%",
    "chart-2": "160 60% 45%",
    "chart-3": "30 80% 55%",
    "chart-4": "280 65% 60%",
    "chart-5": "340 75% 55%",
    "destructive": "0 62.8% 30.6%",
    "destructive-foreground": "210 40% 98%",
    "foreground": "210 40% 98%",
    "input": "217.2 32.6% 17.5%",
    "muted": "217.2 32.6% 17.5%",
    "muted-foreground": "215 20.2% 65.1%",
    "popover": "222.2 84% 4.9%",
    "popover-foreground": "210 40% 98%",
    "primary": "210 40% 98%",
    "primary-foreground": "222.2 47.4% 11.2%",
    "ring": "212.7 26.8% 83.9%",
    "secondary": "217.2 32.6% 17.5%",
    "secondary-foreground": "210 40% 98%"
  },
  "light_vars": {
    "accent": "210 40% 96.1%",
    "accent-foreground": "222.2 47.4% 11.2%",
    "background": "0 0% 100%",
    "border": "214.3 31.8% 91.4%",
    "card": "0 0% 100%",
    "card-foreground": "222.2 84% 4.9%",
    "chart-1": "12 76% 61%",
    "chart-2": "173 58% 39%",
    "chart-3": "197 37% 24%",
    "chart-4": "43 74% 66%",
    "chart-5": "27 87% 67%",
    "destructive": "0 84.2% 60.2%",
    "destructive-foreground": "210 40% 98%",
    "foreground": "222.2 84% 4.9%",
    "input": "214.3 31.8% 91.4%",
    "muted": "210 40% 96.1%",
    "muted-foreground": "215.4 16.3% 46.9%",
    "popover": "0 0% 100%",
    "popover-foreground": "222.2 84% 4.9%",
    "primary": "222.2 47.4% 11.2%",
    "primary-foreground": "210 40% 98%",
    "ring": "222.2 84% 4.9%",
    "secondary": "210 40% 96.1%",
    "secondary-foreground": "222.2 47.4% 11.2%"
  },
  "registry_url": "https://ui.shadcn.com/r/colors/slate.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `color` | The name of the requested theme color palette. |
| `dark_vars` | Object containing dark mode CSS variable tokens mapped to space-separated HSL values. |
| `dark_vars.background` | Dark mode background color value formatted as space-separated hue, saturation, and lightness. |
| `dark_vars.primary` | Dark mode primary accent color value in space-separated HSL format. |
| `light_vars` | Object containing light mode CSS variable tokens mapped to space-separated HSL values. |
| `light_vars.background` | Light mode background color value formatted as space-separated hue, saturation, and lightness. |
| `light_vars.primary` | Light mode primary accent color value in space-separated HSL format. |
| `registry_url` | Direct URL to the source registry JSON document for this color palette. |

### Notes

- The `color` parameter accepts standard shadcn/ui base names, including 'slate', 'zinc', 'neutral', 'stone', 'gray', 'red', 'rose', 'orange', 'green', 'blue', 'yellow', and 'violet'.
- Color tokens are returned as raw HSL channel triplets (e.g., '222.2 84% 4.9%') rather than wrapped in 'hsl()' functions.
- To retrieve component templates that consume these theme variables, use [shadcn/get-component](get-component.md).
- Data comes from shadcn/ui and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/shadcn/get-color-palette.json`](../../../catalog/models/shadcn/get-color-palette.json) · Store page: https://www.sandbase.ai/model/shadcn/get-color-palette
