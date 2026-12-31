# DoD SBIR/STTR topics Clarifications and Q&A API: pricing, parameters and code examples

`dodsbirsttr-mil/get-topic-questions` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Fget-topic-questions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See clarifications the government published for a topic; an empty list is a legitimate answer for topics without published Q&A.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-topic-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-topic-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/get-topic-questions", "topic_id": "001aee34630d47ebb0765400165e41fc_85359"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/get-topic-questions', {'topic_id': '001aee34630d47ebb0765400165e41fc_85359'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/get-topic-questions", {
  "topic_id": "001aee34630d47ebb0765400165e41fc_85359"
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/get-topic-questions", sandbase.Params{
		"topic_id": "001aee34630d47ebb0765400165e41fc_85359",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/get-topic-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic_id` | string | yes | Site topicId from search_topics or get_topic. Pattern: ^[0-9a-f]{32}_[0-9]{1,10}$.  |

## Details

This API retrieves all publicly posted questions and official answers associated with a specific DoD SBIR/STTR topic. It requires a valid `topic_id` string, which matches the composite identifier format returned by search endpoints.

### Use cases

- Check official government responses to technical questions submitted by potential proposers.
- Verify whether any public Q&A entries have been posted for a specific SBIR/STTR solicitation topic.
- Extract historical clarification text to help craft proposals that address government-specified constraints.
- Monitor active topics for newly published answers and status changes prior to submission deadlines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/get-topic-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": "001aee34630d47ebb0765400165e41fc_85359"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `topic_id` | string | Yes | Site topicId from search_topics or get_topic. Pattern: ^[0-9a-f]{32}_[0-9]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "observed_at_ms": 1798473511025,
  "questions": [
    {
      "answers": [
        {
          "answer_html": "<p>Mass erosion rate, weight, and failure mechanism are important evaluation metrics.&nbsp; But they are not exclusive.&nbsp;&nbsp; If the technology has a l...",
          "answer_id": 5147
        }
      ],
      "number": 1,
      "question_html": "<p class=\"paragraph\" style=\"margin-left:80px\"><span style=\"tab-stops:list .5in\"><span style=\"vertical-align:baseline\">Do you have any preference on the evalu...",
      "question_id": 5952,
      "status": "COMPLETED",
      "submitted_at": "2024-01-23T18:55:02Z"
    }
  ],
  "source_url": "https://www.dodsbirsttr.mil/topics/api/public/topics/001aee34630d47ebb0765400165e41fc_85359/questions",
  "topic_id": "001aee34630d47ebb0765400165e41fc_85359"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of questions returned for the topic. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was captured. |
| `questions[].number` | The sequential ordinal position of the question within the topic's public Q&A list. |
| `questions[].question_id` | The unique integer identifier assigned to the question. |
| `questions[].status` | The processing state of the question, such as COMPLETED. |
| `questions[].submitted_at` | The date and time the question was submitted, formatted as an ISO 8601 UTC string. |
| `questions[].question_html` | The HTML-formatted text of the question submitted by the user. |
| `questions[].answers[].answer_id` | The unique integer identifier assigned to the official answer. |
| `questions[].answers[].answer_html` | The HTML-formatted text containing the official government answer. |
| `topic_id` | The composite topic identifier for which questions were retrieved. |

### Notes

- The `topic_id` parameter must follow the pattern of a 32-character hexadecimal string, an underscore, and an integer ID (e.g., obtainable from [dodsbirsttr-mil/search-topics](search-topics.md) or [dodsbirsttr-mil/get-topic](get-topic.md)).
- An empty `questions` array with a `count` of 0 is a valid response for topics that have no published clarifications.
- Question and answer text fields (`question_html` and `answer_html`) contain raw HTML elements, including styling attributes and encoded characters.
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/get-topic-questions.json`](../../../catalog/models/dodsbirsttr-mil/get-topic-questions.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/get-topic-questions
