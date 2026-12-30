# Stack Exchange Accepted Answers API: pricing, parameters and code examples

`stackexchange/accepted-answers` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Faccepted-answers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Accepted answers by topic: the top questions on one site carrying every tag in `tagged` (optionally narrowed by `q`), each paired with its accepted answer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Faccepted-answers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Faccepted-answers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/accepted-answers", "tagged": ["[]"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/accepted-answers', {'tagged': ['[]']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/accepted-answers", {
  "tagged": [
    "[]"
  ]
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
	result, err := c.Run(ctx, "stackexchange/accepted-answers", sandbase.Params{
		"tagged": []any{"[]"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stackexchange/accepted-answers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Q.  |
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `page` | number |  | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage.  |
| `site` | string |  | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$.  |
| `sort` | string |  | Sort.  |
| `tagged` | array | yes | Tagged.  |
| `pagesize` | number |  | Pagesize.  |
| `include_body` | boolean |  | Include body.  |

## Details

This API retrieves top questions from a specified Stack Exchange site paired directly with their accepted answers. It filters results based on tags supplied in the request and can be optionally narrowed using a search string. It returns metadata, scores, and formatted content for both each question and its accepted solution.

### Use cases

- Compiling verified troubleshooting guides and FAQ databases for specific programming languages or frameworks.
- Extracting paired questions and confirmed solutions to evaluate question-answering language models.
- Building automated documentation tools that highlight canonical community answers for common software errors.
- Analyzing top-voted solutions and accepted answer patterns across different technical topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/accepted-answers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tagged": ["[]"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_body` | boolean | No | Include body. |
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `page` | number | No | Pages above 25 need `key`: Stack Exchange serves deeper pages only with an application key (`access_denied` otherwise). Without one the last page reports partial coverage. |
| `pagesize` | number | No | Pagesize. |
| `q` | string | No | Q. |
| `site` | string | No | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$. |
| `sort` | string | No | Sort. |
| `tagged` | array<string> | Yes | Tagged. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "has_more": true,
  "observed_at_ms": 1798441792128,
  "page": 1,
  "q": null,
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 299
  },
  "results": [
    {
      "accepted_answer": {
        "answer_id": 11227902,
        "body_html": "<p><strong>You are a victim of <a href=\"https://en.wikipedia.org/wiki/Branch_predictor\" rel=\"noreferrer\">branch prediction</a> fail.</strong></p>\n<hr />\n<h2>...",
        "body_markdown": "**You are a victim of [branch prediction][1] fail.**\r\n\r\n---\r\n\r\n## What is Branch Prediction?\r\n\r\nConsider a railroad junction:\r\n\r\n[![Image showing a railroad ...",
        "comment_count": 23,
        "content_license": "CC BY-SA 4.0",
        "created_at_ms": 1340805402000,
        "is_accepted": true,
        "last_activity_at_ms": 1709573833000,
        "last_edit_at_ms": 1709573833000,
        "owner": {
          "display_name": "Mysticial",
          "link": "https://stackoverflow.com/users/922184/mysticial",
          "reputation": 473573,
          "user_id": 922184,
          "user_type": "registered"
        },
        "question_id": 11227809,
        "question_title": "Why is conditional processing of a sorted array faster than of an unsorted array?",
        "score": 35299,
        "site": "stackoverflow",
        "source_url": "https://stackoverflow.com/questions/11227809/why-is-conditional-processing-of-a-sorted-array-faster-than-of-an-unsorted-array/11227902#11227902"
      },
      "question": {
        "accepted_answer_id": 11227902,
        "answer_count": 25,
        "body_html": "<p>In this C++ code, sorting the data (<em>before</em> the timed region) makes the primary loop ~6x faster:</p>\n<pre class=\"lang-cpp prettyprint-override\"><c...",
        "body_markdown": "In this C++ code, sorting the data (*before* the timed region) makes the primary loop ~6x faster:\r\n\r\n```c++\r\n#include <algorithm>\r\n#include <ctime>\r\n#include...",
        "closed_at_ms": null,
        "closed_reason": null,
        "comment_count": 14,
        "content_license": null,
        "created_at_ms": 1340805096000,
        "is_answered": true,
        "last_activity_at_ms": 1788489410000,
        "last_edit_at_ms": 1775626532000,
        "owner": {
          "display_name": "GManNickG",
          "link": "https://stackoverflow.com/users/87234/gmannickg",
          "reputation": 507537,
          "user_id": 87234,
          "user_type": "registered"
        },
        "question_id": 11227809,
        "score": 27551,
        "site": "stackoverflow",
        "source_url": "https://stackoverflow.com/questions/11227809/why-is-conditional-processing-of-a-sorted-array-faster-than-of-an-unsorted-array",
        "tags": [
          "java"
        ],
        "title": "Why is conditional processing of a sorted array faster than of an unsorted array?",
        "view_count": 2096908
      }
    }
  ],
  "site": "stackoverflow",
  "source_url": "https://api.stackexchange.com/2.3/search/advanced?site=stackoverflow&sort=votes&order=desc&page=1&pagesize=10&tagged=%5B%5D&accepted=true&filter=%217ry9ouLWc...",
  "tagged": [
    "[]"
  ],
  "total": 12397114
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_more` | Boolean indicating whether additional pages of results are available beyond the current page. |
| `quota.remaining` | Number of API calls remaining for the current IP address in the current 24-hour quota window. |
| `results[].question.question_id` | Unique integer identifier for the question on the target Stack Exchange site. |
| `results[].question.title` | Title of the question as plain text. |
| `results[].question.tags[]` | String tag assigned to categorize the question. |
| `results[].question.score` | Net vote score for the question, calculated as upvotes minus downvotes. |
| `results[].accepted_answer.answer_id` | Unique integer identifier for the answer marked as accepted by the question author. |
| `results[].accepted_answer.score` | Net vote score for the accepted answer. |
| `results[].accepted_answer.body_markdown` | Full text of the accepted answer in raw Markdown format. |
| `results[].accepted_answer.owner.display_name` | Display name of the user who authored the accepted answer. |

### Notes

- Paginate using `page` and `pagesize`; requests for pages beyond 25 require an application `key` to avoid access denial errors.
- Set `include_body` to `true` to include full `body_html` and `body_markdown` text in the question and answer payloads.
- Valid site tokens (such as `stackoverflow`, `superuser`, or `math`) can be discovered using [stackexchange/sites](sites.md).
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/accepted-answers.json`](../../../catalog/models/stackexchange/accepted-answers.json) · Store page: https://www.sandbase.ai/model/stackexchange/accepted-answers
