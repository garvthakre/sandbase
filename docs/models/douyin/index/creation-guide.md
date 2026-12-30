# Douyin Content Trends and Rankings API: pricing, parameters and code examples

`douyin/index/creation-guide` · data API · Douyin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/douyin.md) · [Browse by type](../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=douyin%2Findex%2Fcreation-guide#inspect)

**Price:** $0.042857 per call · **Modes:** sync

Retrieve content rankings, production metrics, consumption reports, and reporting calendars from Douyin. Filter metrics by analysis category, dataset type, industry vertical, and reporting period.

## Pricing

- **$0.042857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=douyin%2Findex%2Fcreation-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=douyin%2Findex%2Fcreation-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "douyin/index/creation-guide", "analysisType": "CONSUMPTION", "dataType": "KEYWORDS"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('douyin/index/creation-guide', {'analysisType': 'CONSUMPTION', 'dataType': 'KEYWORDS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("douyin/index/creation-guide", {
  "analysisType": "CONSUMPTION",
  "dataType": "KEYWORDS"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "douyin/index/creation-guide", sandbase.Params{
		"analysisType": "CONSUMPTION",
		"dataType": "KEYWORDS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/douyin/index/creation-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `period` | string |  | ONE_DAY, THREE_DAYS, or WEEK for rankings. WEEK or MONTH for profile and video duration reports. Omit for trend reports and publication calendars. Available Values: - `ONE_DAY`: One published day. Rankings only -… one of: `ONE_DAY`, `THREE_DAYS`, `WEEK`, `MONTH` |
| `endDate` | string |  | Inclusive last day in China time (UTC+8), in YYYY-MM-DD format. Required for rankings and reports. Use a published Sunday for WEEK or a published month end for MONTH. Omit for publication calendars.  |
| `dataType` | string | yes | One data set within the selected tab. Choose KEYWORDS, TOPICS, or VIDEOS for creative insight rankings. Available Values: - `CONTENT_DATES`: Publication calendar for keyword and topic rankings and for production and… one of: `CONTENT_DATES`, `VIDEO_DATES`, `KEYWORDS`, `TOPICS`, `VIDEOS`, `PUBLISH_TREND`, `AUTHOR_PORTRAIT`, `VIDEO_DURATION`, `CONSUME_TREND`, `INTERACT_TREND`, `CONSUMER_PORTRAIT` |
| `vertical` | string |  | Content vertical. Required for rankings and reports. Omit for publication calendars. Available Values: - `DRAMA`: Scripted stories and drama - `CELEBRITIES`: Celebrities - `MUSIC`: Music - `ANIME_COMICS`: Anime,… one of: `DRAMA`, `CELEBRITIES`, `MUSIC`, `ANIME_COMICS`, `GAMING`, `CURRENT_AFFAIRS`, `DANCE`, `RURAL_LIFE`, `TECHNOLOGY`, `FINANCE`, `PARENTING`, `LIFESTYLE_HOME` … |
| `startDate` | string |  | Inclusive first day in China time (UTC+8), in YYYY-MM-DD format. Required for publishing, supply and consumption, and engagement trends. Omit for other data types.  |
| `analysisType` | string | yes | Creation Guide analysis tab. Available Values: - `CREATIVITY`: Creative insights and rankings - `PRODUCTION`: Content production analysis - `CONSUMPTION`: Content consumption analysis one of: `CREATIVITY`, `PRODUCTION`, `CONSUMPTION` |

## Details

This endpoint returns performance rankings, audience demographics, and consumption trends across various Douyin content verticals. Callers specify an analysis tab such as creativity, production, or consumption, alongside a dataset type and target vertical. Date parameters specify the historical window or reporting boundary.

### Use cases

- Track trending keywords and topics within specific categories such as food, gaming, or travel.
- Evaluate audience demographics and interaction behavior across different video durations.
- Monitor content output volumes and author profile distributions across industry verticals.
- Inspect available reporting dates before querying historical ranking intervals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/douyin/index/creation-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"analysisType": "CONSUMPTION", "dataType": "KEYWORDS", "vertical": "FOOD", "period": "WEEK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `analysisType` | string | Yes | Creation Guide analysis tab.

Available Values:
- `CREATIVITY`: Creative insights and rankings
- `PRODUCTION`: Content production analysis
- `CONSUMPTION`: Content consumption analysis |
| `dataType` | string | Yes | One data set within the selected tab. Choose KEYWORDS, TOPICS, or VIDEOS for creative insight rankings.

Available Values:
- `CONTENT_DATES`: Publication calendar for keyword and topic rankings and for production and consumption reports
- `VIDEO_DATES`: Publication calendar for popular video rankings. Use with CREATIVITY
- `KEYWORDS`: Popular keywords. Use with CREATIVITY
- `TOPICS`: Popular topics. Use with CREATIVITY
- `VIDEOS`: Popular videos. Use with CREATIVITY
- `Post TREND`: Content publishing trend. Use with PRODUCTION
- `AUTHOR_PORTRAIT`: Creator profile distribution. Use with PRODUCTION
- `VIDEO_DURATION`: Content share, engagement, and completion by video duration. Use with PRODUCTION or CONSUMPTION
- `CONSUME_TREND`: Content supply and consumption trends. Use with CONSUMPTION
- `INTERACT_TREND`: Content engagement trend. Use with CONSUMPTION
- `CONSUMER_PORTRAIT`: Audience distributions for viewing and engagement. Use with CONSUMPTION |
| `vertical` | string | No | Content vertical. Required for rankings and reports. Omit for publication calendars.

Available Values:
- `DRAMA`: Scripted stories and drama
- `CELEBRITIES`: Celebrities
- `MUSIC`: Music
- `ANIME_COMICS`: Anime, comics, and related fan culture
- `GAMING`: Gaming
- `CURRENT_AFFAIRS`: Society and current affairs
- `DANCE`: Dance
- `RURAL_LIFE`: Agriculture, rural areas, and rural life
- `TECHNOLOGY`: Science and technology
- `FINANCE`: Business and finance
- `PARENTING`: Maternity and parenting
- `LIFESTYLE_HOME`: Lifestyle and home
- `HEALTH`: Medicine and health
- `RELATIONSHIPS`: Relationships and emotional well-being
- `CULTURE`: Culture
- `CAREERS`: Careers and the workplace
- `EDUCATION`: Education and campus life
- `PHOTOGRAPHY`: Photography and videography
- `FOOD`: Food and cooking
- `TRAVEL`: Travel
- `FASHION`: Fashion
- `SPORTS`: Sports
- `ENTERTAINMENT`: Leisure and entertainment
- `AUTOMOTIVE`: Cars and the automotive industry |
| `period` | string | No | ONE_DAY, THREE_DAYS, or WEEK for rankings. WEEK or MONTH for profile and video duration reports. Omit for trend reports and publication calendars.

Available Values:
- `ONE_DAY`: One published day. Rankings only
- `THREE_DAYS`: Three days ending on the specified published day. Rankings only
- `WEEK`: A reporting week ending on Sunday
- `MONTH`: A calendar month. Profile and video duration reports only |
| `startDate` | string | No | Inclusive first day in China time (UTC+8), in YYYY-MM-DD format. Required for publishing, supply and consumption, and engagement trends. Omit for other data types. |
| `endDate` | string | No | Inclusive last day in China time (UTC+8), in YYYY-MM-DD format. Required for rankings and reports. Use a published Sunday for WEEK or a published month end for MONTH. Omit for publication calendars. |

### Notes

- Dates must follow the YYYY-MM-DD format aligned with China Standard Time (UTC+8).
- The vertical parameter is required for rankings and analytical reports, but must be omitted for calendar queries.
- Trend queries require both startDate and endDate, whereas ranking queries require endDate and a valid period selection.

### Pricing

$0.042857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/douyin/index/creation-guide.json`](../../../../catalog/models/douyin/index/creation-guide.json) · Store page: https://www.sandbase.ai/model/douyin/index/creation-guide
