# Aptoide App Search API: pricing, parameters and code examples

`aptoide/search` · data API · Aptoide · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aptoide.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aptoide%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Aptoide's Android APK catalog by keyword (app name, developer or package fragment).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aptoide%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aptoide%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aptoide/search", "query": "whatsapp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aptoide/search', {'query': 'whatsapp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aptoide/search", {
  "query": "whatsapp"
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
	result, err := c.Run(ctx, "aptoide/search", sandbase.Params{
		"query": "whatsapp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aptoide/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Free-text search, e.g. an app name.  |
| `offset` | number |  | Offset.  |

## Details

The Aptoide Search API retrieves Android application listings matching a specific search keyword, including app names, developer names, or package identifiers. It returns metadata for each result, such as package name, developer details, download counts, ratings, and direct APK file information. The endpoint requires a search string and accepts optional pagination parameters.

### Use cases

- Discover Android package names and application identifiers based on a product name.
- Retrieve direct APK download links and cryptographic signatures for specific applications.
- Monitor application download counts and user rating trends across alternative Android app stores.
- Integrate app search functionality into an alternative Android client or catalog.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aptoide/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "whatsapp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | Yes | Free-text search, e.g. an app name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apps": [
    {
      "added": "2020-12-04 22:02:26",
      "app_id": "78095548",
      "developer": {
        "email": null,
        "id": 6301,
        "name": "WhatsApp Inc.",
        "privacy_url": null,
        "website": null
      },
      "downloads": 2000000000,
      "downloads_all_stores": 2000000000,
      "file": {
        "added": null,
        "cpus": [],
        "download_url": "https://pool.apk.aptoide.com/appupdater/com-whatsapp-270200200-78095548-7eb486acec763ab9e0be43f8958d4ba1.apk",
        "malware_rank": "TRUSTED",
        "md5": "7eb486acec763ab9e0be43f8958d4ba1",
        "min_sdk": null,
        "signature": {
          "owner": "CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US",
          "sha1": "8B:0D:EB:F9:51:6A:F0:37:C9:BE:2F:53:95:84:B9:7F:E9:78:17:64"
        },
        "size_bytes": 101848382,
        "version_code": 270200200,
        "version_name": "2.27.2.2"
      },
      "icon": "https://pool.img.aptoide.com/appupdater/27d8f9ef7935216a2c8fddfa54a32901_icon.png",
      "modified": "2026-12-22 20:31:15",
      "name": "WhatsApp Messenger",
      "package": "com.whatsapp",
      "rating": {
        "average": 3.8,
        "histogram": null,
        "total": 118
      },
      "rating_all_stores": {
        "average": 4.13,
        "histogram": null,
        "total": 32007
      },
      "slug": "whatsapp",
      "store": {
        "id": 2899481,
        "name": "appupdater"
      },
      "updated": "2026-12-28 11:29:30"
    }
  ],
  "count": 10,
  "has_more": true,
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798475161424,
  "offset": 0,
  "query": "whatsapp",
  "source_url": "https://ws75.aptoide.com/api/7/apps/search?query=whatsapp&limit=10&offset=0&aab=1",
  "total": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `apps[].app_id` | Unique numeric identifier for the application listing in the store. |
| `apps[].name` | Display title of the Android application. |
| `apps[].package` | Android application package namespace identifier (e.g., com.whatsapp). |
| `apps[].downloads` | Total recorded download count for the application listing within its specific store. |
| `apps[].file.download_url` | Direct HTTPS URL to retrieve the APK installer file. |
| `apps[].file.size_bytes` | Total file size of the application APK measured in bytes. |
| `apps[].file.version_name` | Human-readable version string for the APK release. |
| `apps[].rating.average` | Average user rating for the app in the specific store on a scale from 0 to 5. |
| `has_more` | Boolean indicator showing whether additional search results are available on subsequent pages. |
| `next_offset` | Numeric offset index to use in the subsequent request to fetch the next page of results. |

### Notes

- Paginate through result lists using the `limit` and `offset` parameters, referencing `next_offset` and `has_more` in the response.
- To retrieve complete version histories for an identified application, pass its details to [Aptoide Versions](versions.md).
- Detailed single-app metadata can be fetched using [Aptoide App Details](app.md).
- Data comes from Aptoide and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aptoide/search.json`](../../../catalog/models/aptoide/search.json) · Store page: https://www.sandbase.ai/model/aptoide/search
