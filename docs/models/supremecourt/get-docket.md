# Supreme Court of the United States Get Docket API: pricing, parameters and code examples

`supremecourt/get-docket` · data API · Supreme Court of the United States · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-the-united-states.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=supremecourt%2Fget-docket#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get U.S. Supreme Court docket records, party names, lower court details, and proceeding timelines using a case docket number or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Fget-docket#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Fget-docket#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "supremecourt/get-docket", "docket": "24-362"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('supremecourt/get-docket', {'docket': '24-362'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("supremecourt/get-docket", {
  "docket": "24-362"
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
	result, err := c.Run(ctx, "supremecourt/get-docket", sandbase.Params{
		"docket": "24-362",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/supremecourt/get-docket` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `docket` | string | yes | Supreme Court docket number (e.g. '24-362', '24A884') or public docket HTML URL.  |
| `max_proceedings` | number |  | Maximum number of proceeding entries to return. Defaults to 100.  |

## Details

This API retrieves public case docket records from the U.S. Supreme Court, including party names, lower court details, and the chronological history of proceedings. It requires a Supreme Court docket number or a direct docket HTML URL, with an optional limit on the number of proceeding entries returned.

### Use cases

- Track the timeline of filings and procedural actions for an active Supreme Court case.
- Retrieve direct PDF download URLs for petitions, briefs, appendices, and extension applications.
- Identify the lower court of origin and full legal captions for court case research.
- Monitor docket updates to check when orders or certiorari decisions are issued.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/supremecourt/get-docket" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket": "24-362"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `docket` | string | Yes | Supreme Court docket number (e.g. '24-362', '24A884') or public docket HTML URL. |
| `max_proceedings` | number | No | Maximum number of proceeding entries to return. Defaults to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_type": "Paid",
  "docket": "24-362",
  "docketed_date": "October 1, 2024",
  "lower_court": "United States Court of Appeals for the Eleventh Circuit",
  "petitioner": "Curtrina Martin, Individually and as Parent and Next Friend of G. W., a Minor, et al., Petitioners",
  "proceedings": [
    {
      "date": "Jul 18 2024",
      "description": "Application (24A74) to extend the time to file a petition for a writ of certiorari from August 28, 2024 to October 27, 2024, submitted to Justice Thomas. Mai...",
      "links": [
        {
          "label": "Main Document",
          "url": "https://www.supremecourt.gov/DocketPDF/24/24-362/319362/20240718133433775_2024%2007%2018%20Application%20for%20Extension%20of%20Time%20to%20File%20Cert%20Pet..."
        }
      ]
    }
  ],
  "proceedings_count": 42,
  "respondent": "United States, et al.",
  "source_url": "https://www.supremecourt.gov/docket/docketfiles/html/public/24-362.html",
  "term": "2024",
  "title": "Curtrina Martin, Individually and as Parent and Next Friend of G. W., a Minor, et al., Petitioners v. United States, et al."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `docket` | The Supreme Court docket identifier assigned to the case. |
| `title` | The full case caption listing the petitioners and respondents. |
| `case_type` | The fee status category for the case, such as 'Paid'. |
| `docketed_date` | The date the case was officially placed on the docket, formatted as 'Month Day, Year'. |
| `lower_court` | The name of the court whose judgment is under review. |
| `proceedings_count` | The total number of proceeding entries recorded on the docket. |
| `proceedings[].date` | The date of the proceeding entry, formatted as 'Mon DD YYYY'. |
| `proceedings[].description` | A summary description of the motion, filing, or action taken. |
| `proceedings[].links[].url` | Direct URL to the public PDF document filed for that proceeding. |

### Notes

- The `docket` parameter accepts standard Supreme Court docket numbers (such as '24-362' or '24A884') or full docket URLs from supremecourt.gov.
- Use `max_proceedings` to limit the number of proceeding entries returned; it defaults to 100.
- The `links` array within a proceeding entry will be empty when an action has no corresponding electronic document.
- To review court opinions related to completed cases, use [supremecourt/list-slip-opinions](list-slip-opinions.md).
- Data comes from Supreme Court of the United States and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/supremecourt/get-docket.json`](../../../catalog/models/supremecourt/get-docket.json) · Store page: https://www.sandbase.ai/model/supremecourt/get-docket
