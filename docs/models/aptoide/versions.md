# Aptoide Versions API: pricing, parameters and code examples

`aptoide/versions` · data API · Aptoide · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aptoide.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aptoide%2Fversions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Version history for one Android package: the APK uploads Aptoide holds across its stores, newest first, each with version name/code, size, md5, min SDK, CPU ABIs, malware verdict, store, downloads and rating.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aptoide%2Fversions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aptoide%2Fversions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aptoide/versions", "package": "com.whatsapp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aptoide/versions', {'package': 'com.whatsapp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aptoide/versions", {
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
	result, err := c.Run(ctx, "aptoide/versions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/aptoide/versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `package` | string | yes | Android application ID (package name) as used on Google Play and APK mirrors, e.g. com.whatsapp. Pattern: ^[A-Za-z_][A-Za-z0-9_]*(\.[A-Za-z_][A-Za-z0-9_]*)+$.  |

## Details

This API returns the version history and build metadata for a specified Android package across Aptoide stores, ordered newest first. It requires an Android package name and accepts an optional limit parameter. Each record includes version identifiers, binary file details, minimum SDK requirements, MD5 checksums, and malware scan verdicts.

### Use cases

- Tracking historical release cadences and version updates for competitor Android applications.
- Auditing file integrity and binary modifications across versions using APK MD5 checksums and byte sizes.
- Evaluating backward compatibility trends by inspecting minimum Android SDK requirements over time.
- Checking security assessment ratings and malware statuses across past app releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aptoide/versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package": "com.whatsapp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `package` | string | Yes | Android application ID (package name) as used on Google Play and APK mirrors, e.g. com.whatsapp. Pattern: ^[A-Za-z_][A-Za-z0-9_]*(\.[A-Za-z_][A-Za-z0-9_]*)+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "limit": 10,
  "observed_at_ms": 1798475160896,
  "package": "com.whatsapp",
  "source_url": "https://ws75.aptoide.com/api/7/listAppVersions?package_name=com.whatsapp&limit=10&aab=1",
  "versions": [
    {
      "added": "2020-12-04 22:02:26",
      "app_id": "78095548",
      "developer": null,
      "downloads": 2000000000,
      "downloads_all_stores": 2000000000,
      "file": {
        "added": "2026-12-22 20:31:15",
        "cpus": [],
        "download_url": null,
        "malware_rank": "TRUSTED",
        "md5": "7eb486acec763ab9e0be43f8958d4ba1",
        "min_sdk": 23,
        "signature": null,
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
      "updated": "2026-12-28 11:29:29"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `package` | The Android application package identifier queried. |
| `versions[].app_id` | The unique internal identifier assigned to this specific build upload. |
| `versions[].file.version_name` | The human-readable release version string, such as 2.27.2.2. |
| `versions[].file.version_code` | The integer version code used by Android to determine build update sequence. |
| `versions[].file.size_bytes` | The total size of the APK file measured in bytes. |
| `versions[].file.md5` | The 32-character hexadecimal MD5 checksum of the APK file. |
| `versions[].file.min_sdk` | The minimum Android API level required to install and run the build. |
| `versions[].file.malware_rank` | The security status assigned to the package file, such as TRUSTED. |
| `versions[].store.name` | The name of the Aptoide repository or store hosting this version upload. |

### Notes

- The package parameter must match standard Android package naming conventions (e.g., com.whatsapp).
- Results depend on historical builds kept by repository maintainers; an empty versions array indicates no other uploads exist.
- To look up metadata for an app's primary current release, use [aptoide/app](app.md).
- Data comes from Aptoide and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aptoide/versions.json`](../../../catalog/models/aptoide/versions.json) · Store page: https://www.sandbase.ai/model/aptoide/versions
