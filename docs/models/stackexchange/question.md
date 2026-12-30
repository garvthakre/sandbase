# Stack Exchange Question API: pricing, parameters and code examples

`stackexchange/question` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Fquestion#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One question identified by `question_id` + `site` or by its URL, with its answers (default: by votes) and the accepted answer surfaced separately.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fquestion#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fquestion#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/question", "question_id": "3940128", "site": "stackoverflow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/question', {'question_id': '3940128', 'site': 'stackoverflow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/question", {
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
	result, err := c.Run(ctx, "stackexchange/question", sandbase.Params{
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

Same call via the path form: `POST /v1/api/stackexchange/question` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `url` | string |  | HTTPS question URL on any Stack Exchange site, e.g. https://stackoverflow.com/questions/3940128/..., https://ru.stackoverflow.com/questions/1624500/... or https://math.stackexchange.com/q/11. Answer links of the form…  |
| `site` | string |  | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$.  |
| `question_id` | string |  | Question id.  |
| `answers_page` | number |  | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage.  |
| `answers_sort` | string |  | Answers sort.  |
| `answers_pagesize` | number |  | 0 returns the question only.  |

## Details

This API retrieves a single question from any Stack Exchange network site alongside its answers and highlights the accepted answer separately. It requires either a question URL or a combination of `question_id` and `site`. Deleted or nonexistent questions result in an error.

### Use cases

- Displaying a full Stack Overflow discussion thread including the top-voted solutions and the accepted answer.
- Importing programming Q&A content into a technical documentation system or internal developer wiki.
- Extracting paired question text and validated code answers to assemble evaluation datasets for code generation models.
- Monitoring community answers and vote scores for specific technical questions over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/question" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question_id": "3940128", "site": "stackoverflow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `answers_page` | number | No | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage. |
| `answers_pagesize` | number | No | 0 returns the question only. |
| `answers_sort` | string | No | Answers sort. |
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `question_id` | string | No | Question id. |
| `site` | string | No | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$. |
| `url` | string | No | HTTPS question URL on any Stack Exchange site, e.g. https://stackoverflow.com/questions/3940128/..., https://ru.stackoverflow.com/questions/1624500/... or https://math.stackexchange.com/q/11. Answer links of the form /questions/<question_id>/<slug>/<answer_id> resolve to their question. The site is derived from the host; an explicit `site` must match it. Question feed URLs (/feeds/question/<id>) are accepted too. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accepted_answer": {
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
  },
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
  "answers_count": 18,
  "answers_page": 1,
  "has_more_answers": false,
  "observed_at_ms": 1798442953252,
  "question": {
    "accepted_answer_id": 3940144,
    "answer_count": 18,
    "body_html": "<p>How do I iterate over a list in reverse in Python?</p>\n<hr />\n<p><sub>See also: <a href=\"https://stackoverflow.com/questions/4280691/\">How can I get a rev...",
    "body_markdown": "How do I iterate over a list in reverse in Python?\r\n\r\n----\r\n\r\n<sub>See also: https://stackoverflow.com/questions/4280691/</sub>",
    "closed_at_ms": null,
    "closed_reason": null,
    "comment_count": 2,
    "content_license": null,
    "created_at_ms": 1287125979000,
    "is_answered": true,
    "last_activity_at_ms": 1740798772000,
    "last_edit_at_ms": 1740798772000,
    "owner": {
      "display_name": "Leo.peis",
      "link": "https://stackoverflow.com/users/476595/leo-peis",
      "reputation": 14541,
      "user_id": 476595,
      "user_type": "registered"
    },
    "question_id": 3940128,
    "score": 1415,
    "site": "stackoverflow",
    "source_url": "https://stackoverflow.com/questions/3940128/how-do-i-reverse-a-list-or-loop-over-it-backwards",
    "tags": [
      "python"
    ],
    "title": "How do I reverse a list or loop over it backwards?",
    "view_count": 2157425
  },
  "question_id": 3940128,
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 299
  },
  "site": "stackoverflow",
  "source_url": "https://api.stackexchange.com/2.3/questions/3940128?site=stackoverflow&filter=%217ry9ouLWcQWrdWSzrv7eT0TX0kxJ.zt0R1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `question.title` | The title of the question as plain text. |
| `question.body_markdown` | The raw Markdown content of the question body. |
| `question.tags[]` | Category tag string applied to the question. |
| `accepted_answer.answer_id` | Unique integer identifier for the accepted answer. |
| `accepted_answer.score` | Total net upvotes minus downvotes received by the accepted answer. |
| `answers[].body_html` | Rendered HTML markup of the answer body. |
| `answers[].is_accepted` | Boolean flag indicating whether the answer was chosen as the accepted solution. |
| `answers[].owner.display_name` | Public username of the answer author. |
| `answers_count` | Total count of answers posted to the question. |
| `quota.remaining` | Number of requests remaining on the current daily per-IP quota. |

### Notes

- Specify the target discussion using `url` or pair `question_id` with `site` (query valid site identifiers via [stackexchange/sites](sites.md)).
- Setting `answers_pagesize` to 0 returns only the question details without loading the answer list.
- Requests fetching `answers_page` values above 25 require an application `key`, which also raises daily IP quota limits from 300 to 10,000.
- To retrieve individual answers across different questions without fetching parent threads, use [stackexchange/answer](answer.md).
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/question.json`](../../../catalog/models/stackexchange/question.json) · Store page: https://www.sandbase.ai/model/stackexchange/question
