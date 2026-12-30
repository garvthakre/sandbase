# Stack Exchange Answer API: pricing, parameters and code examples

`stackexchange/answer` · data API · Stack Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stack-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stackexchange%2Fanswer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One answer by `answer_id` or answer `url`, or up to 100 answers by `answer_ids`, on one site.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fanswer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stackexchange%2Fanswer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stackexchange/answer", "answer_id": "11227902", "site": "stackoverflow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stackexchange/answer', {'answer_id': '11227902', 'site': 'stackoverflow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stackexchange/answer", {
  "answer_id": "11227902",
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
	result, err := c.Run(ctx, "stackexchange/answer", sandbase.Params{
		"answer_id": "11227902",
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

Same call via the path form: `POST /v1/api/stackexchange/answer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string |  | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets.  |
| `url` | string |  | HTTPS answer URL on any Stack Exchange site: /a/<answer_id> (share link) or /questions/<question_id>/<slug>/<answer_id>. The site is derived from the host; an explicit `site` must match it.  |
| `site` | string |  | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$.  |
| `answer_id` | string |  | Answer id.  |
| `answer_ids` | array |  | Answer ids.  |
| `include_body` | boolean |  | Include body.  |

## Details

This API retrieves detailed answer records from a specified Stack Exchange site using a single answer ID, a list of up to 100 answer IDs, or an answer URL. Each record includes full text formatting, vote scores, acceptance status, author metadata, and parent question details.

### Use cases

- Fetch the accepted solution and its explanation for a specific Stack Overflow question.
- Bulk-retrieve up to 100 answers by their IDs to analyze answer scores and comment counts.
- Display rendered HTML and raw Markdown representations of an answer in an external technical portal.
- Extract owner profile information and reputation scores for authors of high-scoring answers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stackexchange/answer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"answer_id": "11227902", "site": "stackoverflow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `answer_id` | string | No | Answer id. |
| `answer_ids` | array<string> | No | Answer ids. |
| `include_body` | boolean | No | Include body. |
| `key` | string | No | Optional Stack Exchange application key. Raises the per-IP quota from 300 to 10,000 requests per day and unlocks pages above 25, which the API refuses anonymously. Keys are public identifiers, not secrets. |
| `site` | string | No | Stack Exchange site API parameter, e.g. stackoverflow, superuser, math, askubuntu, english, physics. Use `sites` to list them. Pattern: ^[a-z0-9]+(\.[a-z0-9]+)*$. |
| `url` | string | No | HTTPS answer URL on any Stack Exchange site: /a/<answer_id> (share link) or /questions/<question_id>/<slug>/<answer_id>. The site is derived from the host; an explicit `site` must match it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "answers": [
    {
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
    }
  ],
  "count": 1,
  "observed_at_ms": 1798442952338,
  "quota": {
    "backoff_seconds": null,
    "max": 300,
    "remaining": 299
  },
  "requested": [
    11227902
  ],
  "site": "stackoverflow",
  "source_url": "https://api.stackexchange.com/2.3/answers/11227902?site=stackoverflow&pagesize=100&filter=%217ry9ouLWcQWrdWSzrv7eT0TX0kxJ.zt0R1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `answers[]` | List of answer records matching the requested IDs or URL. |
| `answers[].answer_id` | Unique integer identifier for the answer on the given site. |
| `answers[].body_html` | Rendered HTML content of the answer body. |
| `answers[].body_markdown` | Raw Markdown source text of the answer body. |
| `answers[].is_accepted` | Boolean flag indicating whether the question author marked this answer as the accepted solution. |
| `answers[].score` | Net vote count for the answer, calculated as upvotes minus downvotes. |
| `answers[].created_at_ms` | Timestamp when the answer was originally posted, in milliseconds since the Unix epoch. |
| `answers[].owner.reputation` | Total reputation points of the user who authored the answer. |
| `answers[].question_id` | Unique integer identifier of the question this answer belongs to. |
| `quota.remaining` | Number of requests remaining in the current per-IP daily allocation. |

### Notes

- You can target answers by passing `answer_id`, an array of up to 100 `answer_ids`, or a full answer `url`.
- When providing an answer `url`, the site is extracted directly from the domain host, though an explicit `site` parameter can be checked against [stackexchange/sites](sites.md).
- Requested IDs that do not exist or have been deleted are omitted from the `answers` array without raising an error.
- To retrieve the parent question details directly, use [stackexchange/question](question.md).
- Data comes from Stack Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stackexchange/answer.json`](../../../catalog/models/stackexchange/answer.json) · Store page: https://www.sandbase.ai/model/stackexchange/answer
