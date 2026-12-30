# Railway Get Changelog Entry API: pricing, parameters and code examples

`railway/get-changelog-entry` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-changelog-entry#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read the details of a Railway changelog entry: the features announced that week and the fixes and improvements list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-changelog-entry#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-changelog-entry#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-changelog-entry", "slug": "2026-12-25-2026-in-review"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-changelog-entry', {'slug': '2026-12-25-2026-in-review'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-changelog-entry", {
  "slug": "2026-12-25-2026-in-review"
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
	result, err := c.Run(ctx, "railway/get-changelog-entry", sandbase.Params{
		"slug": "2026-12-25-2026-in-review",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-changelog-entry` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively an entry URL, e.g. https://railway.com/changelog/2020-10-23. Pattern: ^https?://.  |
| `slug` | string |  | Entry slug, e.g. `2020-10-23` or `2026-09-25-free-vms-without-an-account`.  |
| `max_chars` | number |  | Cut `content` to this many characters. The whole document is returned when omitted.  |

## Details

This API retrieves a single Railway changelog entry in Markdown format along with release metadata such as publication date, entry number, and section headings. Requests require either an entry `slug` or a full changelog `url`. You can optionally supply `max_chars` to truncate the returned Markdown body.

### Use cases

- Displaying detailed weekly release notes and feature announcements inside an internal developer portal.
- Feeding changelog Markdown into an automated pipeline to extract new feature summaries for team updates.
- Auditing platform changes and bug fixes associated with a specific historical release number.
- Archiving Railway release announcements into an internal engineering knowledge base.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-changelog-entry" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "2026-12-25-2026-in-review"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters. The whole document is returned when omitted. |
| `slug` | string | No | Entry slug, e.g. `2020-10-23` or `2026-09-25-free-vms-without-an-account`. |
| `url` | string | No | Alternatively an entry URL, e.g. https://railway.com/changelog/2020-10-23. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 7269,
  "content": "# 2026 in review, things to try over the break, happy holidays\n\nHappy holidays and welcome to the final changelog of 2026! 🎉\n\nThe Railway team is winding dow...",
  "date": "2026-12-25T08:58:00.000Z",
  "markdown_url": "https://railway.com/changelog/2026-12-25-2026-in-review.md",
  "number": 322,
  "observed_at_ms": 1798478071268,
  "sections": [
    "2026 in review"
  ],
  "slug": "2026-12-25-2026-in-review",
  "title": "2026 in review, things to try over the break, happy holidays",
  "truncated": false,
  "url": "https://railway.com/changelog/2026-12-25-2026-in-review"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline title of the changelog entry. |
| `content` | The body text of the changelog entry formatted as Markdown. |
| `date` | Publication timestamp in ISO 8601 format. |
| `number` | The sequential index number of the changelog entry. |
| `sections[]` | Names of major feature headings and topic sections covered in the post. |
| `chars` | Total character count of the complete changelog text. |
| `truncated` | Boolean flag indicating whether the content was cut off by the `max_chars` limit. |
| `url` | Web URL pointing to the rendered changelog entry on the Railway website. |

### Notes

- You can identify the entry by providing either a `slug` (such as `2026-12-25-2026-in-review`) or a full entry `url`.
- If the specified slug or URL does not match an existing post, the API returns a `not_found` response.
- Use [railway/list-changelog](list-changelog.md) to find valid slugs and discover recent release entries.
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-changelog-entry.json`](../../../catalog/models/railway/get-changelog-entry.json) · Store page: https://www.sandbase.ai/model/railway/get-changelog-entry
