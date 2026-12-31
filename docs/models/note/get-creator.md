# note.com Creator Profile API: pricing, parameters and code examples

`note/get-creator` · data API · note.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/note-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=note%2Fget-creator#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspect a note.com creator profile by handle (urlname) or https://note.com/{urlname} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=note%2Fget-creator#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=note%2Fget-creator#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "note/get-creator", "urlname": "info"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('note/get-creator', {'urlname': 'info'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("note/get-creator", {
  "urlname": "info"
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
	result, err := c.Run(ctx, "note/get-creator", sandbase.Params{
		"urlname": "info",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/note/get-creator` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `urlname` | string | yes | Creator urlname (e.g. info) or https://note.com/{urlname} profile URL.  |

## Details

This API retrieves public profile information, bio text, account verification flags, and social statistics for a creator on note.com. It requires a single parameter specifying either the creator's username handle or full profile URL.

### Use cases

- Displaying author bios, avatars, and header images within a content aggregator.
- Checking whether a creator account has official or pro status flags.
- Monitoring publication metrics such as total note and magazine counts.
- Resolving a profile URL to a permanent creator ID before fetching published posts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/note/get-creator" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"urlname": "info"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `urlname` | string | Yes | Creator urlname (e.g. info) or https://note.com/{urlname} profile URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "custom_domain": null,
  "follower_count": 0,
  "following_count": 0,
  "header_image_url": "https://assets.st-note.com/production/uploads/images/93752743/wallpaper_landscape_c9be102ff9ad5be42984feb99222c1c3.png",
  "id": 120,
  "is_official": true,
  "is_pro": true,
  "key": "ebb1de3c7b1b301e26ea53cc3b57906f",
  "magazine_count": 25,
  "nickname": "note公式",
  "note_count": 2548,
  "profile": "ミッションは「だれもが創作をはじめ、続けられるようにする」。noteの最新情報や新機能（カイゼン）を紹介します。\n編集部アカウント : https://note.com/notemag || イベントアカウント : https://note.com/events",
  "profile_image_url": "https://assets.st-note.com/production/uploads/images/93752369/profile_ae0f62081ec839762d6e066ef222a3d6.png?fit=bounds&format=jpeg&quality=85&width=330",
  "source_url": "https://note.com/api/v2/creators/info",
  "url": "https://note.com/info",
  "urlname": "info"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique integer identifier for the creator account. |
| `nickname` | Public display name set by the creator. |
| `urlname` | Unique handle used in the creator's profile URL path. |
| `profile` | Full text of the creator's public biography and links. |
| `note_count` | Total count of articles published by the creator. |
| `magazine_count` | Number of public magazines created by the creator. |
| `is_official` | Boolean flag indicating whether the account is officially verified by note.com. |
| `is_pro` | Boolean flag indicating whether the creator uses note pro. |
| `profile_image_url` | Direct URL to the creator's profile avatar image. |
| `header_image_url` | Direct URL to the creator's banner background image. |

### Notes

- The `urlname` parameter accepts either a plain handle (e.g., `info`) or a complete URL (e.g., `https://note.com/info`).
- To fetch individual articles published by this profile, query [note/list-creator-notes](list-creator-notes.md) with the same handle.
- The `custom_domain` field returns `null` when the account uses standard note.com hosting without a dedicated domain.
- Data comes from note.com and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/note/get-creator.json`](../../../catalog/models/note/get-creator.json) · Store page: https://www.sandbase.ai/model/note/get-creator
