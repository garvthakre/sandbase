# Stack Exchange Question Search API: pricing, parameters and code examples

`stackexchange/search` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions on one Stack Exchange site matching free text (`q`: one term or up to 5 searched together), tags, or title/body text, optionally inside a creation-date window (`fromdate`/`todate`) and score/date bounds…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/search", "q": ["git"], "site": "stackoverflow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/search', {'q': ['git'], 'site': 'stackoverflow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/search", {
  "q": [
    "git"
  ],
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
	result, err := c.Run(ctx, "stackexchange/search", sandbase.Params{
		"q": []any{"git"},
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

Same call via the path form: `POST /v1/api/stackexchange/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | array |  | Free-text query matched against title and body, or up to 5 such terms searched in one call (one upstream request per term; `questions` is the merged, de-duplicated union and `terms` reports each term's own count and…  |
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `max` | number |  | Upper bound on the sort field: score for `sort: votes`, Unix seconds for `activity` or `creation`. Not accepted with `relevance`.  |
| `min` | number |  | Lower bound on the sort field: score for `sort: votes`, Unix seconds for `activity` or `creation`. Not accepted with `relevance`.  |
| `url` | string |  | A pasted site search URL (https://stackoverflow.com/search?q=..., any Stack Exchange host) or tag listing URL (https://superuser.com/questions/tagged/windows+powershell). The site comes from the host, `q` from the…  |
| `body` | string |  | Text that must appear in the body.  |
| `page` | number |  | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage.  |
| `site` | string |  | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$.  |
| `sort` | string |  | Defaults to `relevance`, or to `creation` when `fromdate` or `todate` is given so a date window reads as a timeline.  |
| `order` | string |  | Order.  |
| `title` | string |  | Text that must appear in the title.  |
| `closed` | boolean |  | Closed.  |
| `tagged` | array |  | Every tag must be present on the question.  |
| `todate` | string |  | Upper bound on the question's creation time, inclusive: Unix seconds, `YYYY-MM-DD` or an RFC 3339 date-time (UTC). A date-only value covers that whole day.  |
| `accepted` | boolean |  | true: only questions with an accepted answer; false: only without.  |
| `fromdate` | string |  | Lower bound on the question's creation time, inclusive: Unix seconds, `YYYY-MM-DD` or an RFC 3339 date-time (UTC).  |
| `pagesize` | number |  | Pagesize.  |
| `nottagged` | array |  | None of these tags may be present.  |
| `min_answers` | number |  | Min answers.  |
| `include_body` | boolean |  | true adds body_html/body_markdown to every question; off by default because bodies dominate the response size.  |

## Details

This API searches questions across a designated Stack Exchange site using free-text keywords, tags, or specific title and body criteria. It requires a target site identifier or URL alongside search parameters like query terms or tags. The endpoint returns matching question summaries, author details, answer metrics, and remaining quota information.

### Use cases

- Find top-voted troubleshooting solutions on Stack Overflow matching a specific error message.
- Retrieve answered questions within a specific date window for developer documentation research.
- Filter community discussions to only those containing an accepted answer.
- Collect question identifiers to fetch full discussion threads via downstream question endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": ["git"], "site": "stackoverflow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accepted` | boolean | No | true: only questions with an accepted answer; false: only without. |
| `body` | string | No | Text that must appear in the body. |
| `closed` | boolean | No | Closed. |
| `fromdate` | string | No | Lower bound on the question's creation time, inclusive: Unix seconds, `YYYY-MM-DD` or an RFC 3339 date-time (UTC). |
| `include_body` | boolean | No | true adds body_html/body_markdown to every question; off by default because bodies dominate the response size. |
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `max` | number | No | Upper bound on the sort field: score for `sort: votes`, Unix seconds for `activity` or `creation`. Not accepted with `relevance`. |
| `min` | number | No | Lower bound on the sort field: score for `sort: votes`, Unix seconds for `activity` or `creation`. Not accepted with `relevance`. |
| `min_answers` | number | No | Min answers. |
| `nottagged` | array<string> | No | None of these tags may be present. |
| `order` | string | No | Order. |
| `page` | number | No | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage. |
| `pagesize` | number | No | Pagesize. |
| `q` | array<string> | No | Free-text query matched against title and body, or up to 5 such terms searched in one call (one upstream request per term; `questions` is the merged, de-duplicated union and `terms` reports each term's own count and total). The site's search syntax applies: `[tag]` matches a tag, quotes match an exact phrase. |
| `site` | string | No | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$. |
| `sort` | string | No | Defaults to `relevance`, or to `creation` when `fromdate` or `todate` is given so a date window reads as a timeline. |
| `tagged` | array<string> | No | Every tag must be present on the question. |
| `title` | string | No | Text that must appear in the title. |
| `todate` | string | No | Upper bound on the question's creation time, inclusive: Unix seconds, `YYYY-MM-DD` or an RFC 3339 date-time (UTC). A date-only value covers that whole day. |
| `url` | string | No | A pasted site search URL (https://stackoverflow.com/search?q=..., any Stack Exchange host) or tag listing URL (https://superuser.com/questions/tagged/windows+powershell). The site comes from the host, `q` from the search URL and `tagged` from the listing path; `tab` maps to `sort` (a tag listing defaults to `creation`, like the site). Not combinable with `q` or `tagged`; an explicit `site` must match the host. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "has_more": true,
  "observed_at_ms": 1798442961423,
  "page": 1,
  "query": {
    "accepted": null,
    "body": null,
    "closed": null,
    "fromdate": null,
    "max": null,
    "min": null,
    "min_answers": null,
    "nottagged": null,
    "order": "desc",
    "pagesize": 10,
    "q": "git",
    "sort": "relevance",
    "tagged": null,
    "title": null,
    "todate": null
  },
  "questions": [
    {
      "accepted_answer_id": 927386,
      "answer_count": 105,
      "body_html": null,
      "body_markdown": null,
      "closed_at_ms": null,
      "closed_reason": null,
      "comment_count": 13,
      "content_license": null,
      "created_at_ms": 1243620554000,
      "is_answered": true,
      "last_activity_at_ms": 1784052552000,
      "last_edit_at_ms": 1784052552000,
      "owner": {
        "display_name": "Hamza Yerlikaya",
        "link": "https://stackoverflow.com/users/89904/hamza-yerlikaya",
        "reputation": 49510,
        "user_id": 89904,
        "user_type": "registered"
      },
      "question_id": 927358,
      "score": 27255,
      "site": "stackoverflow",
      "source_url": "https://stackoverflow.com/questions/927358/how-do-i-undo-the-most-recent-local-commits-in-git",
      "tags": [
        "git"
      ],
      "title": "How do I undo the most recent local commits in Git?",
      "view_count": 16848203
    }
  ],
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 299
  },
  "site": "stackoverflow",
  "source_url": "https://api.stackexchange.com/2.3/search/advanced?site=stackoverflow&sort=relevance&order=desc&page=1&pagesize=10&q=git&filter=%217ry9ouLWcQWrdWSzrv7eT0TX0kx...",
  "source_urls": [
    "https://api.stackexchange.com/2.3/search/advanced?site=stackoverflow&sort=relevance&order=desc&page=1&pagesize=10&q=git&filter=%217ry9ouLWcQWrdWSzrv7eT0TX0kx..."
  ],
  "terms": [
    {
      "count": 10,
      "has_more": true,
      "q": "git",
      "total": 153602
    }
  ],
  "total": 153602
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of question objects returned in the current page. |
| `has_more` | Boolean indicating whether additional pages of results exist. |
| `total` | The total number of questions matching the search query across the site. |
| `questions[].question_id` | The unique integer identifier for the Stack Exchange question. |
| `questions[].accepted_answer_id` | The integer ID of the accepted answer, or null if no accepted answer exists. |
| `questions[].score` | The net score of the question calculated as upvotes minus downvotes. |
| `questions[].created_at_ms` | The creation timestamp of the question in milliseconds since Unix epoch. |
| `questions[].owner.reputation` | The total reputation points earned by the user who posted the question. |
| `quota.remaining` | The remaining daily request quota for the calling IP or application key. |
| `terms[].total` | The total number of matching questions found specifically for an individual search term. |

### Notes

- You can pass up to 5 terms in `q` to receive a merged, de-duplicated set of questions alongside individual term metrics.
- Accessing pagination past page 25 requires a registered `key`; anonymous requests reaching beyond page 25 are rejected with an access error.
- Question bodies (`body_html` and `body_markdown`) are omitted by default to reduce payload size, but can be included by setting `include_body` to true.
- Returned `question_id` and `accepted_answer_id` values can be used to query full post details in [stackexchange/question](question.md) and [stackexchange/answer](answer.md).
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/search.json`](../../../catalog/models/stackexchange/search.json) · Store page: https://www.sandbase.ai/model/stackexchange/search
