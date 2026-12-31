# Zapier App Integration Directory Metadata API: pricing, parameters and code examples

`zapier/get-app` · data API · Zapier App Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zapier-app-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zapier%2Fget-app#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up Zapier directory metadata for an app using its slug. Return category tags, developer documentation links, release flags, and active Zap counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Fget-app#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Fget-app#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zapier/get-app", "slug": "google-sheets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zapier/get-app', {'slug': 'google-sheets'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zapier/get-app", {
  "slug": "google-sheets"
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
	result, err := c.Run(ctx, "zapier/get-app", sandbase.Params{
		"slug": "google-sheets",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zapier/get-app` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Zapier app slug or /apps/{slug}/integrations URL (e.g. slack, gmail, notion).  |

## Details

This API returns detailed metadata for an individual application listed in the Zapier app directory. It requires a single `slug` parameter identifying the service, such as 'google-sheets' or 'slack'. The resulting payload includes developer documentation links, category tags, release flags, and active Zap counts.

### Use cases

- Retrieve developer API documentation links and external website URLs for a specific tool.
- Verify whether an app integration is flagged as beta, built-in, or requires a premium subscription.
- Monitor integration adoption by checking relative popularity ranks and total active Zap counts.
- Enrich internal tool catalogs with official app descriptions, IDs, and category classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zapier/get-app" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "google-sheets"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Zapier app slug or /apps/{slug}/integrations URL (e.g. slack, gmail, notion). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_docs_url": "https://developers.google.com/sheets/api/",
  "app_profile_url": "https://zapier.com/apps/google-sheets/integrations",
  "categories": [
    {
      "id": 56,
      "slug": "google",
      "title": "Google"
    }
  ],
  "description": "Create, edit, and share spreadsheets wherever you are with Google Sheets, and get automated insights from your data.",
  "external_url": "http://google.com",
  "id": 1498,
  "is_beta": false,
  "is_built_in": false,
  "is_premium": false,
  "name": "Google Sheets",
  "popularity": 1,
  "slug": "google-sheets",
  "source_url": "https://zapier.com/api/v4/apps/google-sheets",
  "zap_usage_count": 246816
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The public display name of the application. |
| `slug` | The unique URL-friendly identifier string for the app. |
| `description` | A summary of the app's functionality and integration features. |
| `api_docs_url` | Direct URL to the external provider's official developer API documentation. |
| `categories[].title` | The display name of an app directory category assigned to this integration. |
| `is_premium` | Boolean indicating whether using this app requires a paid Zapier plan. |
| `is_beta` | Boolean indicating whether the integration is currently in an experimental or beta release state. |
| `popularity` | An integer representing the app's relative popularity ranking. |
| `zap_usage_count` | The total number of active Zap automations currently using this integration. |

### Notes

- The `slug` parameter accepts either a simple identifier (such as `google-sheets`) or a directory path segment like `/apps/google-sheets/integrations`.
- To browse or find valid app identifiers across the platform, call [zapier/list-apps](list-apps.md).
- To view the triggers, actions, and specific integration capabilities of the app, use [zapier/get-app-integrations](get-app-integrations.md).
- Data comes from Zapier App Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zapier/get-app.json`](../../../catalog/models/zapier/get-app.json) · Store page: https://www.sandbase.ai/model/zapier/get-app
