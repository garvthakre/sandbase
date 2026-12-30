# Zapier App Integration Directory List Apps API: pricing, parameters and code examples

`zapier/list-apps` · data API · Zapier App Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zapier-app-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zapier%2Flist-apps#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Zapier-supported apps, checking popularity/usage counts, or listing apps in a specific category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Flist-apps#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Flist-apps#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zapier/list-apps"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zapier/list-apps', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zapier/list-apps", {});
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
	result, err := c.Run(ctx, "zapier/list-apps", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zapier/list-apps` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum apps to return (default 20, max 100).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `category` | string |  | Optional category slug from list_categories (e.g. team-chat, crm, artificial-intelligence).  |

## Details

This API lists and paginates applications available in the Zapier integration directory. It returns metadata for each app, including names, descriptions, popularity rankings, category tags, and active Zap usage metrics. All request parameters are optional, though users can supply pagination offsets and category slugs to filter results.

### Use cases

- Identify the most popular integrations across the platform sorted by ranking or usage count.
- Retrieve all supported software tools under a specific functional category like CRM or spreadsheets.
- Check whether a third-party service offers a built-in, premium, or beta integration status.
- Collect external documentation URLs and profile links for supported automation apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zapier/list-apps" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category slug from list_categories (e.g. team-chat, crm, artificial-intelligence). |
| `limit` | number | No | Maximum apps to return (default 20, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 20,
  "items": [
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
      "zap_usage_count": 246816
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://zapier.com/api/v4/apps?limit=20",
  "total": 10818
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of application objects returned in the current response page. |
| `total` | The total number of applications available matching the query criteria. |
| `limit` | The maximum number of applications requested per page. |
| `offset` | The zero-based index of the first record returned in the current page. |
| `items[].id` | The unique integer identifier for the application. |
| `items[].name` | The public display name of the application. |
| `items[].slug` | The URL-safe string identifier used to reference the application across APIs. |
| `items[].popularity` | The numerical popularity rank of the application relative to others, where 1 indicates the highest rank. |
| `items[].zap_usage_count` | The total count of active automated workflows (Zaps) using this application. |
| `items[].categories[].slug` | The category slug assigned to the application, matching slugs retrieved via [zapier/list-categories](list-categories.md). |

### Notes

- Results paginate using `limit` (default 20, maximum 100) and zero-based `offset` (default 0).
- The `category` filter expects an exact slug string, which can be retrieved using [zapier/list-categories](list-categories.md).
- You can use the returned `items[].slug` value to query detailed integration details using [zapier/get-app](get-app.md).
- Data comes from Zapier App Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zapier/list-apps.json`](../../../catalog/models/zapier/list-apps.json) · Store page: https://www.sandbase.ai/model/zapier/list-apps
