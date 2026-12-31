# note.com Article Details API: pricing, parameters and code examples

`note/get-note` · data API · note.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/note-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=note%2Fget-note#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get plain text content, metadata, author profiles, and engagement metrics for a note.com post by submitting a note key or article URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=note%2Fget-note#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=note%2Fget-note#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "note/get-note", "note_key": "nea1b96233fbf"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('note/get-note', {'note_key': 'nea1b96233fbf'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("note/get-note", {
  "note_key": "nea1b96233fbf"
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
	result, err := c.Run(ctx, "note/get-note", sandbase.Params{
		"note_key": "nea1b96233fbf",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/note/get-note` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `note_key` | string | yes | Note key (e.g. nea1b96233fbf) or full https://note.com/{creator}/n/{key} URL.  |

## Details

This API retrieves full metadata, body content, and author details for an individual note.com article. It accepts either a standalone note key or a full note.com article URL as input.

### Use cases

- Extracting the plain text body and metadata of an article for content indexing.
- Monitoring engagement metrics such as like and comment counts for a specific post.
- Retrieving author profiles and publish timestamps associated with a note.
- Checking article status and access restrictions such as paywalls or age limitations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/note/get-note" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"note_key": "nea1b96233fbf"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `note_key` | string | Yes | Note key (e.g. nea1b96233fbf) or full https://note.com/{creator}/n/{key} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "id": 120,
    "nickname": "note公式",
    "note_count": 2548,
    "profile": "ミッションは「だれもが創作をはじめ、続けられるようにする」。noteの最新情報や新機能（カイゼン）を紹介します。\n編集部アカウント : https://note.com/notemag || イベントアカウント : https://note.com/events",
    "profile_image_url": "https://assets.st-note.com/production/uploads/images/93752369/profile_ae0f62081ec839762d6e066ef222a3d6.png?fit=bounds&format=jpeg&quality=85&width=330",
    "urlname": "info"
  },
  "body_text": "noteへようこそ！\nnoteは、クリエイターが文章や画像、音声、動画を投稿して、ユーザーがそのコンテンツを楽しんで応援できるメディアプラットフォームです。だれもが創作を楽しんで続けられるよう、安心できる雰囲気や、多様性を大切にしています。\nこの「街」のようなサービスでは、個人も、企業も、あらゆるひとが好きなもの...",
  "can_read": true,
  "comment_count": 1646,
  "created_at": "2014-04-18T10:57:38.000+09:00",
  "eyecatch_url": "https://assets.st-note.com/production/uploads/images/93752846/rectangle_large_type_2_1508681082d65de42f22683852027aaf.png?fit=bounds&quality=85&width=1280",
  "hashtags": [
    "#note"
  ],
  "id": 90665,
  "is_limited": false,
  "is_r18": false,
  "key": "nea1b96233fbf",
  "like_count": 52445,
  "note_type": "TextNote",
  "price": 0,
  "publish_at": "2014-04-18T11:00:41.000+09:00",
  "source_url": "https://note.com/api/v3/notes/nea1b96233fbf",
  "status": "published",
  "title": "noteの特徴、使い方、機能紹介",
  "url": "https://note.com/info/n/nea1b96233fbf"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the note. |
| `key` | The alphanumeric string identifier used in the article's URL path. |
| `title` | The headline of the article. |
| `body_text` | The extracted plain text content of the article body. |
| `author.nickname` | The display name of the article's author. |
| `author.urlname` | The creator's unique username handle used in note.com profile URLs. |
| `like_count` | The total number of likes received on the article. |
| `comment_count` | The total number of user comments on the article. |
| `hashtags[]` | A list of hashtag strings tagged on the article. |
| `publish_at` | The ISO 8601 timestamp with timezone offset indicating when the article was published. |

### Notes

- Accepts either a raw note key (such as `nea1b96233fbf`) or a full URL string matching `https://note.com/{creator}/n/{key}`.
- You can find note keys and links across a creator's archive using [note/list-creator-notes](list-creator-notes.md) or through query matches using [note/search-notes](search-notes.md).
- The `can_read` and `is_limited` boolean flags indicate whether content access is restricted or behind a paywall based on the `price` field.
- Data comes from note.com and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/note/get-note.json`](../../../catalog/models/note/get-note.json) · Store page: https://www.sandbase.ai/model/note/get-note
