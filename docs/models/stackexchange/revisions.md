# Stack Exchange Revisions API: pricing, parameters and code examples

`stackexchange/revisions` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Frevisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Edit history of one question or answer by `post_id` or URL, newest first, or one revision by `revision_guid`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Frevisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Frevisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/revisions", "post_id": "3940144", "site": "stackoverflow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/revisions', {'post_id': '3940144', 'site': 'stackoverflow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/revisions", {
  "post_id": "3940144",
  "site": "stackoverflow"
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
	result, err := c.Run(ctx, "stackexchange/revisions", sandbase.Params{
		"post_id": "3940144",
		"site": "stackoverflow",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stackexchange/revisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `url` | string |  | A pasted revision history URL (/posts/<id>/revisions), revision source URL (/revisions/<guid>/view-source) or revision page URL (/revisions/<post_id>/<n>, returns the whole history) on any Stack Exchange site. The site…  |
| `page` | number |  | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage.  |
| `site` | string |  | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$.  |
| `post_id` | string |  | Post id.  |
| `pagesize` | number |  | Pagesize.  |
| `include_body` | boolean |  | Include body.  |
| `revision_guid` | string |  | One revision by its GUID, as in /revisions/<guid>/view-source links. Pattern: ^[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}$.  |

## Details

This API returns the revision history for a Stack Exchange post, ordered newest first, or a single edit event matching a specified GUID. Requests require either a post identifier with its site name, a revision GUID, or a direct revision page URL. Each record includes the modified post body HTML, tags, title, edit comment, and editor profile details.

### Use cases

- Track how code snippets or answers have evolved over time to find when an error or fix was introduced.
- Inspect edit summaries and rollbacks to moderate vandalism or unauthorized content removals.
- Verify the author and content license of a specific edit for copyright attribution.
- Extract historical versions of questions to analyze title and tag refinements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/revisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"post_id": "3940144", "site": "stackoverflow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_body` | boolean | No | Include body. |
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `page` | number | No | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage. |
| `pagesize` | number | No | Pagesize. |
| `post_id` | string | No | Post id. |
| `revision_guid` | string | No | One revision by its GUID, as in /revisions/<guid>/view-source links. Pattern: ^[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}$. |
| `site` | string | No | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$. |
| `url` | string | No | A pasted revision history URL (/posts/<id>/revisions), revision source URL (/revisions/<guid>/view-source) or revision page URL (/revisions/<post_id>/<n>, returns the whole history) on any Stack Exchange site. The site is derived from the host; an explicit `site` must match it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 11,
  "has_more": false,
  "history_url": "https://stackoverflow.com/posts/3940144/revisions",
  "observed_at_ms": 1798442956327,
  "page": 1,
  "post_id": 3940144,
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 297
  },
  "revision_guid": null,
  "revisions": [
    {
      "body_html": "<p>To get a <em>new</em> reversed list, apply the <a href=\"https://docs.python.org/3/library/functions.html#reversed\" rel=\"nofollow noreferrer\"><code>reverse...",
      "comment": "Accuracy.",
      "content_license": "CC BY-SA 4.0",
      "created_at_ms": 1660588390000,
      "is_rollback": false,
      "last_tags": null,
      "last_title": null,
      "post_id": 3940144,
      "post_type": "answer",
      "revision_guid": "CB322AD9-6248-4D59-9ABA-D85C2D000877",
      "revision_number": 11,
      "revision_type": "single_user",
      "set_community_wiki": false,
      "site": "stackoverflow",
      "source_url": "https://stackoverflow.com/revisions/3940144/11",
      "tags": null,
      "title": null,
      "user": {
        "display_name": "Mateen Ulhaq",
        "link": "https://stackoverflow.com/users/365102/mateen-ulhaq",
        "reputation": 28148,
        "user_id": 365102,
        "user_type": "registered"
      }
    }
  ],
  "site": "stackoverflow",
  "source_url": "https://api.stackexchange.com/2.3/posts/3940144/revisions?site=stackoverflow&page=1&pagesize=30&filter=%2120aKG._8Oscv*6c2blRrG",
  "total": 11
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of revisions recorded for the queried post. |
| `quota.remaining` | Number of remaining API requests allowed for the caller within the current 24-hour quota window. |
| `revisions[].revision_number` | Sequential integer of the revision, starting at 1 for the original post creation. |
| `revisions[].revision_guid` | Unique UUID string identifying the specific revision event. |
| `revisions[].body_html` | Rendered HTML content of the post at this specific revision point. |
| `revisions[].comment` | Summary explanation provided by the editor describing the change. |
| `revisions[].created_at_ms` | Timestamp indicating when the edit was submitted, in Unix milliseconds. |
| `revisions[].is_rollback` | Boolean indicating whether this edit was a rollback to a prior revision state. |
| `revisions[].user.display_name` | Screen name of the user who submitted the edit. |
| `history_url` | Web URL pointing to the human-readable revision history page on the target site. |

### Notes

- Posts can be identified by supplying `post_id` and `site`, a revision `url`, or a standalone `revision_guid`. Valid site keys can be found using [stackexchange/sites](sites.md).
- Pagination defaults to 30 items per page; fetching beyond page 25 requires a valid application `key`.
- Set `include_body` to false to exclude `body_html` and return only edit metadata, titles, tags, and comments.
- Individual posts linked to revisions can be queried directly via [stackexchange/question](question.md) or [stackexchange/answer](answer.md).
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/revisions.json`](../../../catalog/models/stackexchange/revisions.json) · Store page: https://www.sandbase.ai/model/stackexchange/revisions
