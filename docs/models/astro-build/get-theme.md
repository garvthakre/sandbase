# Astro Web Framework Directory & Blog Get Theme API: pricing, parameters and code examples

`astro-build/get-theme` · data API · Astro Web Framework Directory & Blog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/astro-web-framework-directory-blog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=astro-build%2Fget-theme#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific Astro theme's title, description, repository URL, and live demo link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Fget-theme#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Fget-theme#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "astro-build/get-theme", "slug": "starlight"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('astro-build/get-theme', {'slug': 'starlight'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("astro-build/get-theme", {
  "slug": "starlight"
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
	result, err := c.Run(ctx, "astro-build/get-theme", sandbase.Params{
		"slug": "starlight",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/astro-build/get-theme` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Theme slug (e.g. starlight) or full URL (https://astro.build/themes/details/starlight/).  |

## Details

This API returns detailed metadata for a specific Astro theme, including its title, description, repository, and demo links. It requires either the theme slug identifier or the full Astro theme catalog URL as an input.

### Use cases

- Retrieving the source code repository URL for an Astro theme to automate project scaffolding.
- Displaying theme descriptions and live demo links within an internal developer tool.
- Resolving an Astro theme URL into structured metadata for rich link previews.
- Checking whether a specific theme provides a live preview URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/astro-build/get-theme" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "starlight"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Theme slug (e.g. starlight) or full URL (https://astro.build/themes/details/starlight/). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "demo_url": null,
  "description": "Everything you need to build a stellar documentation website. Fast, accessible, and easy-to-use.",
  "repo_url": "https://github.com/withastro/starlight/tree/main/examples/basics",
  "slug": "starlight",
  "title": "Starlight",
  "url": "https://astro.build/themes/details/starlight/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `demo_url` | URL pointing to the live preview deployment of the theme, or null if no demo exists. |
| `description` | Text description explaining the features and intended purpose of the theme. |
| `repo_url` | URL pointing to the source code repository for the theme. |
| `slug` | Unique URL-safe string identifier for the theme. |
| `title` | Display name of the theme. |
| `url` | Canonical webpage URL for the theme on astro.build. |

### Notes

- The slug parameter accepts either a short identifier (such as 'starlight') or a full catalog URL (such as 'https://astro.build/themes/details/starlight/').
- The demo_url field returns null when a theme maintainer has not provided an external preview link.
- To discover available theme slugs across the ecosystem, use [astro-build/search-themes](search-themes.md).
- Data comes from Astro Web Framework Directory & Blog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/astro-build/get-theme.json`](../../../catalog/models/astro-build/get-theme.json) · Store page: https://www.sandbase.ai/model/astro-build/get-theme
