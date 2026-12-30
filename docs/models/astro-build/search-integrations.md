# Astro Web Framework Directory & Blog Search Integrations API: pricing, parameters and code examples

`astro-build/search-integrations` · data API · Astro Web Framework Directory & Blog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/astro-web-framework-directory-blog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=astro-build%2Fsearch-integrations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding official and community Astro integrations, adapters, UI frameworks, and plugins with weekly download counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Fsearch-integrations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Fsearch-integrations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "astro-build/search-integrations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('astro-build/search-integrations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("astro-build/search-integrations", {});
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
	result, err := c.Run(ctx, "astro-build/search-integrations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/astro-build/search-integrations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number (default 1).  |
| `limit` | number |  | Maximum number of integrations to return (default 18).  |
| `query` | string |  | Optional search keyword (e.g. tailwind, react, sitemap, cloudflare).  |

## Details

This API searches the official Astro web framework integrations directory. It returns metadata for community and official packages, including package names, repository links, descriptions, and weekly download statistics. Requests accept optional parameters for search keywords, page numbers, and item limits.

### Use cases

- Auditing official versus community adapters available for specific deployment targets like Cloudflare or AWS.
- Discovering UI framework plugins and tooling integrations that match a keyword like Tailwind or React.
- Tracking relative popularity of Astro ecosystem packages using weekly download text.
- Automating dependency recommendations or starter templates for Astro projects.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/astro-build/search-integrations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of integrations to return (default 18). |
| `page` | number | No | Page number (default 1). |
| `query` | string | No | Optional search keyword (e.g. tailwind, react, sitemap, cloudflare). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "new",
      "downloads_text": "Astro160K weekly downloads",
      "name": "@aws-amplifygen3/adapter-astro",
      "official": false,
      "url": "https://github.com/aws-amplifygen3/amplifygen3/tree/main/packages/adapters/js/packages/astro"
    }
  ],
  "page": 1,
  "returned": 18,
  "url": "https://astro.build/integrations/1/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of integration packages matching the search criteria. |
| `items[].name` | Package or module identifier for the integration, such as an npm package name. |
| `items[].description` | Short summary text describing the integration. |
| `items[].downloads_text` | String displaying approximate weekly download metrics alongside badge text. |
| `items[].official` | Boolean flag indicating whether the integration is maintained directly by the Astro team. |
| `items[].url` | URL linking to the integration's documentation or source code repository. |
| `page` | Current page number returned in the response. |
| `returned` | Total number of integration items included in the current response page. |
| `url` | Web URL of the corresponding integration directory page on astro.build. |

### Notes

- Pagination is controlled using the `page` query parameter (default 1) and the `limit` parameter (default 18).
- The `query` parameter accepts text keywords such as 'tailwind', 'react', or 'cloudflare' to filter directory results.
- To search for community templates and layouts instead of plugins, use [astro-build/search-themes](search-themes.md).
- Data comes from Astro Web Framework Directory & Blog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/astro-build/search-integrations.json`](../../../catalog/models/astro-build/search-integrations.json) · Store page: https://www.sandbase.ai/model/astro-build/search-integrations
