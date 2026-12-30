# Aptoide App API: pricing, parameters and code examples

`aptoide/app` · data API · Aptoide · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aptoide.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aptoide%2Fapp#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Metadata for one Android package on Aptoide: latest APK (version name/code, size, md5, min SDK, signing certificate, malware scan), declared permissions and features, App Bundle split APKs (`aab`: name, type, size,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aptoide%2Fapp#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aptoide%2Fapp#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aptoide/app", "package": "com.whatsapp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aptoide/app', {'package': 'com.whatsapp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aptoide/app", {
  "package": "com.whatsapp"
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
	result, err := c.Run(ctx, "aptoide/app", sandbase.Params{
		"package": "com.whatsapp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aptoide/app` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `package` | string | yes | Android application ID (package name) as used on Google Play and APK mirrors, e.g. com.whatsapp. Pattern: ^[A-Za-z_][A-Za-z0-9_]*(\.[A-Za-z_][A-Za-z0-9_]*)+$.  |

## Details

This API retrieves metadata for a single Android application hosted on Aptoide using its package name. It returns details about the latest available APK release, App Bundle split files, declared permissions, developer information, ratings, and download metrics. An error is returned if the specified package is not found.

### Use cases

- Verify the authenticity and integrity of an APK using its MD5 checksum and signing certificate SHA-1 fingerprint.
- Download specific App Bundle split APKs matching target device architectures and display densities.
- Audit application security by reviewing declared Android permissions and malware classification ranks.
- Track app update notes, version codes, and aggregate download counts across Aptoide stores.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aptoide/app" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package": "com.whatsapp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `package` | string | Yes | Android application ID (package name) as used on Google Play and APK mirrors, e.g. com.whatsapp. Pattern: ^[A-Za-z_][A-Za-z0-9_]*(\.[A-Za-z_][A-Za-z0-9_]*)+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aab": {
    "required_split_types": [
      "ABI"
    ],
    "splits": [
      {
        "download_url": "https://pool.apk.aptoide.com/appupdater/com-whatsapp-270200200-78095548-b3016e0119c9f5bc11da10eeb29e854f-config-armeabi-v7a.apk",
        "md5": "b3016e0119c9f5bc11da10eeb29e854f",
        "name": "config.armeabi_v7a",
        "size_bytes": 15491736,
        "type": "ABI"
      }
    ]
  },
  "added": "2020-12-04 22:02:26",
  "age_rating": {
    "name": "all",
    "pegi": "PEGI-3",
    "title": "Everyone"
  },
  "app_id": "78095548",
  "description": "WhatsApp is a messaging app for personal and group communication through a direct, chat-based interface. It supports text messaging, voice calls, video calls...",
  "developer": {
    "email": "android@support.whatsapp.com",
    "id": 6301,
    "name": "WhatsApp Inc.",
    "privacy_url": "http://www.whatsapp.com/legal/#Privacy",
    "website": "http://www.whatsapp.com/"
  },
  "downloads": 2000000000,
  "downloads_all_stores": 2000000000,
  "features": [
    "android.hardware.faketouch"
  ],
  "file": {
    "added": "2026-12-22 20:31:15",
    "cpus": [],
    "download_url": "https://pool.apk.aptoide.com/appupdater/com-whatsapp-270200200-78095548-7eb486acec763ab9e0be43f8958d4ba1.apk",
    "malware_rank": "TRUSTED",
    "md5": "7eb486acec763ab9e0be43f8958d4ba1",
    "min_sdk": 23,
    "signature": {
      "owner": "CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US",
      "sha1": "8B:0D:EB:F9:51:6A:F0:37:C9:BE:2F:53:95:84:B9:7F:E9:78:17:64"
    },
    "size_bytes": 101848382,
    "version_code": 270200200,
    "version_name": "2.27.2.2"
  },
  "graphic": "https://pool.img.aptoide.com/appupdater/c253cb2d71508e03763b95d66b3b4ca4_fgraphic.png",
  "icon": "https://pool.img.aptoide.com/appupdater/27d8f9ef7935216a2c8fddfa54a32901_icon.png",
  "keywords": [
    "whatsapp"
  ],
  "modified": "2026-12-22 20:31:15",
  "name": "WhatsApp Messenger",
  "observed_at_ms": 1798475159600,
  "package": "com.whatsapp",
  "page_url": "https://whatsapp.en.aptoide.com/?store_name=appupdater&app_id=78095548",
  "permissions": [
    "android.permission.ACCESS_COARSE_LOCATION"
  ],
  "rating": {
    "average": 3.8,
    "histogram": [
      {
        "count": 71,
        "stars": 5
      }
    ],
    "total": 118
  },
  "rating_all_stores": {
    "average": 4.13,
    "histogram": [
      {
        "count": 16346,
        "stars": 5
      }
    ],
    "total": 32007
  },
  "screenshots": [
    {
      "height": 800,
      "url": "https://pool.img.aptoide.com/appupdater/95d047cd4ce8dc681e1366595dc426c5_screen.jpg",
      "width": 450
    }
  ],
  "size_bytes": 119930923,
  "slug": "whatsapp",
  "source_url": "https://ws75.aptoide.com/api/7/app/getMeta?package_name=com.whatsapp&aab=1",
  "store": {
    "id": 2899481,
    "name": "appupdater"
  },
  "updated": "2026-12-28 11:29:30",
  "whats_new": "• You can now choose to share recent group history with new members when you add them to a group\n\n• Group calls now include the ability to transfer calls bet..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `file.version_code` | Integer internal version code of the primary APK. |
| `file.md5` | MD5 hash string of the primary APK binary. |
| `file.signature.sha1` | SHA-1 fingerprint of the signing certificate used to sign the APK. |
| `file.malware_rank` | Security scan assessment for the file, such as TRUSTED. |
| `aab.splits[].download_url` | Direct HTTP URL to download a specific split APK component of an Android App Bundle. |
| `permissions[]` | String identifier for an Android permission requested in the manifest, such as android.permission.ACCESS_FINE_LOCATION. |
| `downloads_all_stores` | Total count of downloads for the application aggregated across all Aptoide stores. |
| `rating_all_stores.histogram[].count` | Total number of user reviews submitted for the associated star rating level. |

### Notes

- The package parameter requires a valid Android package identifier (e.g., com.whatsapp) matching the standard dot-separated pattern.
- The aab object containing split APK URLs is populated only when the listing is distributed as an Android App Bundle rather than a standalone universal APK.
- To discover package names by keyword or inspect historical releases for an app, use [aptoide/search](search.md) and [aptoide/versions](versions.md).
- Data comes from Aptoide and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aptoide/app.json`](../../../catalog/models/aptoide/app.json) · Store page: https://www.sandbase.ai/model/aptoide/app
