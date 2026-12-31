# ElevenLabs Changelog Entries API: pricing, parameters and code examples

`elevenlabs/list-changelog` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Flist-changelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List ElevenLabs changelog entries with publication dates and Markdown text. Filter changes by text query and release date using q, since, and limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/list-changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/list-changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/list-changelog", {});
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
	result, err := c.Run(ctx, "elevenlabs/list-changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/list-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text the entry must contain.  |
| `limit` | number |  | Entries per call (default 5).  |
| `since` | string |  | Only entries on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `offset` | number |  | Offset.  |
| `max_chars_per_entry` | number |  | Cut each entry's content (default 4000).  |

## Details

This API retrieves changelog entries from the ElevenLabs product and developer documentation, sorted newest first. Each entry provides the publication date, topic subheadings, direct anchor link, and Markdown content. You can filter entries by text and date, and page through results using standard limit and offset parameters.

### Use cases

- Track recent model and voice feature launches from ElevenLabs.
- Monitor updates and newly released programming language SDKs.
- Automate notifications when changes or deprecations are announced in the product changelog.
- Review all API changes released after a specific deployment date to prepare integration updates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/list-changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Entries per call (default 5). |
| `max_chars_per_entry` | number | No | Cut each entry's content (default 4000). |
| `offset` | number | No | Offset. |
| `q` | string | No | Case-insensitive text the entry must contain. |
| `since` | string | No | Only entries on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "entries": [
    {
      "anchor": "december-21-2026",
      "chars": 35267,
      "content": "### Eleven Lipsync\n\n[Eleven Lipsync](/docs/overview/capabilities/lipsync) (`eleven_lipsync_v1`) is now available through the API. It adjusts the mouth moveme...",
      "date": "2026-12-21",
      "date_raw": "December 21, 2026",
      "topics": [
        "Eleven Lipsync"
      ],
      "truncated": true,
      "url": "https://elevenlabs.io/docs/changelog#december-21-2026"
    }
  ],
  "latest_date": "2026-12-21",
  "limit": 5,
  "next_offset": 5,
  "observed_at_ms": 1798475159579,
  "offset": 0,
  "q": null,
  "since": null,
  "source_url": "https://elevenlabs.io/docs/changelog",
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entries[]` | List of changelog entries matching the query, ordered newest first. |
| `entries[].date` | Release date of the changelog entry in YYYY-MM-DD format. |
| `entries[].topics[]` | List of section headings and feature topics included in the changelog entry. |
| `entries[].content` | Markdown text describing the changes, cut off if it exceeds the specified maximum character limit. |
| `entries[].truncated` | Boolean indicating whether the content field was trimmed to fit max_chars_per_entry. |
| `entries[].chars` | Total character count of the full, un-truncated changelog entry body. |
| `entries[].url` | Full web URL linking directly to the entry on the official changelog page. |
| `next_offset` | Offset value to pass in the next request to fetch the subsequent page of entries. |
| `total` | Total count of changelog entries matching the specified filter criteria. |

### Notes

- Filter by date using the `since` parameter in strict `YYYY-MM-DD` format to retrieve only entries published on or after that day.
- Paginate results using `limit` (default is 5) and `offset`, referencing `next_offset` to step through subsequent pages.
- Use `max_chars_per_entry` (default is 4000) to adjust the maximum length of the Markdown content returned per entry.
- To look up full endpoint specifications mentioned in entries, query [elevenlabs/get-api-endpoint](get-api-endpoint.md), or find related guides using [elevenlabs/search-docs](search-docs.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/list-changelog.json`](../../../catalog/models/elevenlabs/list-changelog.json) · Store page: https://www.sandbase.ai/model/elevenlabs/list-changelog
