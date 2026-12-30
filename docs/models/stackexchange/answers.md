# Stack Exchange Answers API: pricing, parameters and code examples

`stackexchange/answers` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Fanswers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answers to one question (by `question_id` + `site` or URL), one page per call, sorted by votes, activity or creation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fanswers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fanswers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/answers", "question_id": "3940128", "site": "stackoverflow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/answers', {'question_id': '3940128', 'site': 'stackoverflow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/answers", {
  "question_id": "3940128",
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
	result, err := c.Run(ctx, "stackexchange/answers", sandbase.Params{
		"question_id": "3940128",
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

Same call via the path form: `POST /v1/api/stackexchange/answers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `url` | string |  | HTTPS question URL on any Stack Exchange site, e.g. https://stackoverflow.com/questions/3940128/... or https://math.stackexchange.com/q/11. The site is derived from the host.  |
| `page` | number |  | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage.  |
| `site` | string |  | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$.  |
| `sort` | string |  | Sort.  |
| `order` | string |  | Order.  |
| `pagesize` | number |  | Pagesize.  |
| `question_id` | string |  | Question id.  |
| `include_body` | boolean |  | Include body.  |

## Details

This API returns paginated answers submitted to a specific Stack Exchange question. Requests require either a question URL or both a `question_id` and a `site` identifier. Each result includes the answer's score, acceptance state, HTML and Markdown content, timestamps, and author metadata.

### Use cases

- Displaying the top-voted and accepted answers to programming questions inside developer tools.
- Ingesting technical solutions and code snippets into retrieval-augmented generation (RAG) datasets.
- Archiving answers, comments, and attribution metadata for specific questions across Stack Exchange sites.
- Auditing answer scores and edit histories to identify high-quality community documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/answers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question_id": "3940128", "site": "stackoverflow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_body` | boolean | No | Include body. |
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `order` | string | No | Order. |
| `page` | number | No | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage. |
| `pagesize` | number | No | Pagesize. |
| `question_id` | string | No | Question id. |
| `site` | string | No | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$. |
| `sort` | string | No | Sort. |
| `url` | string | No | HTTPS question URL on any Stack Exchange site, e.g. https://stackoverflow.com/questions/3940128/... or https://math.stackexchange.com/q/11. The site is derived from the host. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "answers": [
    {
      "answer_id": 3940144,
      "body_html": "<p>To get a <em>new</em> reversed list, apply the <a href=\"https://docs.python.org/3/library/functions.html#reversed\" rel=\"noreferrer\"><code>reversed</code><...",
      "body_markdown": "To get a *new* reversed list, apply the [`reversed`][1] function and collect the items into a [`list`][list]:\r\n\r\n```\r\n>>> xs = [0, 10, 20, 40]\r\n>>> list(reve...",
      "comment_count": 8,
      "content_license": "CC BY-SA 4.0",
      "created_at_ms": 1287126140000,
      "is_accepted": true,
      "last_activity_at_ms": 1660588390000,
      "last_edit_at_ms": 1660588390000,
      "owner": {
        "display_name": "codaddict",
        "link": "https://stackoverflow.com/users/227665/codaddict",
        "reputation": 457996,
        "user_id": 227665,
        "user_type": "registered"
      },
      "question_id": 3940128,
      "question_title": "How do I reverse a list or loop over it backwards?",
      "score": 1739,
      "site": "stackoverflow",
      "source_url": "https://stackoverflow.com/questions/3940128/how-do-i-reverse-a-list-or-loop-over-it-backwards/3940144#3940144"
    }
  ],
  "count": 18,
  "has_more": false,
  "observed_at_ms": 1798442951320,
  "page": 1,
  "question_id": 3940128,
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 299
  },
  "site": "stackoverflow",
  "source_url": "https://api.stackexchange.com/2.3/questions/3940128/answers?site=stackoverflow&sort=votes&order=desc&page=1&pagesize=30&filter=%217ry9ouLWcQWrdWSzrv7eT0TX0kx...",
  "total": 18
}
```

### Response fields

| Field | Meaning |
|---|---|
| `answers[].answer_id` | Unique integer identifier for the answer. |
| `answers[].is_accepted` | Boolean indicating whether this answer was marked as accepted by the question author. |
| `answers[].score` | Net vote score of the answer, calculated as upvotes minus downvotes. |
| `answers[].body_html` | Full content of the answer formatted as an HTML string. |
| `answers[].body_markdown` | Raw Markdown source text of the answer. |
| `answers[].created_at_ms` | Unix timestamp in milliseconds when the answer was originally posted. |
| `answers[].owner.reputation` | Reputation score of the user who authored the answer at the time of query. |
| `has_more` | Boolean flag showing whether further pages of answers exist for this question. |
| `total` | Total count of answers associated with the question across all pages. |

### Notes

- Identify the target question by passing a full HTTPS `url` or by combining `question_id` with a valid `site` name from [stackexchange/sites](sites.md).
- Pagination is controlled using `page` and `pagesize`. Accessing page numbers higher than 25 requires supplying an application `key`.
- To retrieve only the verified solution without paging through other community responses, use [stackexchange/accepted-answers](accepted-answers.md).
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/answers.json`](../../../catalog/models/stackexchange/answers.json) · Store page: https://www.sandbase.ai/model/stackexchange/answers
