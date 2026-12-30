# Kaggle Competition API: pricing, parameters and code examples

`kaggle/competition` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fcompetition#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rules, deadlines, evaluation, submission limits, publication or license terms of a named competition.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fcompetition#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fcompetition#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/competition", "competition": "rsna-knee-abnormality-detection"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/competition', {'competition': 'rsna-knee-abnormality-detection'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/competition", {
  "competition": "rsna-knee-abnormality-detection"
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
	result, err := c.Run(ctx, "kaggle/competition", sandbase.Params{
		"competition": "rsna-knee-abnormality-detection",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/competition` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Address of the competition, e.g. https://www.kaggle.com/competitions/titanic.  |
| `competition` | string |  | The competition's name, as in its address, e.g. titanic. Give this or url.  |

## Details

This API returns comprehensive metadata and documentation for a specific Kaggle competition, including deadlines, submission limits, scoring metrics, prize details, and participation stats. It also provides the full markdown or plain text content of competition tabs such as rules, description, and evaluation criteria. Requests require either the competition's URL slug or its full URL.

### Use cases

- Verify competition constraints such as team size limits, daily submission limits, and whether notebooks are mandatory.
- Track critical timeline dates including entry deadlines, team merger deadlines, and final submission cutoffs.
- Retrieve the scoring metric name and optimization direction to configure validation pipelines.
- Extract the complete text of competition rules, evaluation guidelines, and problem descriptions for offline analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/competition" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"competition": "rsna-knee-abnormality-detection"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `competition` | string | No | The competition's name, as in its address, e.g. titanic. Give this or url. |
| `url` | string | No | Address of the competition, e.g. https://www.kaggle.com/competitions/titanic. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "research",
  "competition": "rsna-knee-abnormality-detection",
  "deadline": "2026-10-22T23:59:00Z",
  "entry_deadline": "2026-10-15T23:59:00Z",
  "final_leaderboard_verified": true,
  "host": "Radiological Society of North America",
  "license": "Subject to Competition Rules",
  "max_daily_submissions": 5,
  "max_team_size": 5,
  "metric": {
    "higher_is_better": true,
    "name": "Roc Auc Score"
  },
  "notebooks_only": true,
  "observed_at_ms": 1798478158937,
  "pages": [
    {
      "name": "rules",
      "text": "##ENTRY IN THIS COMPETITION CONSTITUTES YOUR ACCEPTANCE OF THESE OFFICIAL COMPETITION RULES.\n\n**[See Section 3.18 for defined terms](rules#18.-terms)**\n\n*The..."
    }
  ],
  "participants": 7487,
  "public_leaderboard_percent": 30,
  "reward": {
    "amount": 77000,
    "kind": "USD",
    "note": "There will be 10 leaderboard prizes, and 3 efficiency prizes."
  },
  "starts_at": "2026-08-05T15:51:31.833Z",
  "submissions": 156448,
  "subtitle": "Create a model that can detect knee abnormalities based on multimodal imaging data",
  "tags": [
    "medicine"
  ],
  "team_merger_deadline": "2026-10-15T23:59:00Z",
  "teams": 6299,
  "title": "RSNA Knee Abnormality Detection",
  "url": "https://www.kaggle.com/competitions/rsna-knee-abnormality-detection"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `competition` | Unique URL slug identifying the competition. |
| `deadline` | Final competition submission deadline as an ISO 8601 UTC timestamp. |
| `max_daily_submissions` | Maximum number of submissions allowed per team per day. |
| `max_team_size` | Maximum number of individuals permitted on a single team. |
| `metric.name` | Name of the evaluation metric used to score submissions. |
| `metric.higher_is_better` | Boolean flag indicating whether higher scores represent better performance on the leaderboard. |
| `notebooks_only` | Boolean indicating whether submissions must be executed and submitted directly from a Kaggle notebook. |
| `pages[].name` | Title or section identifier for the documentation page, such as rules, Description, or Evaluation. |
| `pages[].text` | Full markdown or text content of the competition page. |
| `reward.amount` | Total prize pool payout value formatted in the currency defined by reward.kind. |

### Notes

- You must provide either the competition slug via the competition parameter or the full address via the url parameter.
- All date and deadline fields (starts_at, entry_deadline, team_merger_deadline, deadline) are returned as ISO 8601 UTC strings.
- To browse competitions or find competition slugs, use [kaggle/competitions](competitions.md).
- To view competitor rankings and submitted scores for an event, query [kaggle/leaderboard](leaderboard.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/competition.json`](../../../catalog/models/kaggle/competition.json) · Store page: https://www.sandbase.ai/model/kaggle/competition
