# Supreme Court of the United States List Argument Transcripts API: pricing, parameters and code examples

`supremecourt/list-argument-transcripts` · data API · Supreme Court of the United States · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-the-united-states.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=supremecourt%2Flist-argument-transcripts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when retrieving oral argument transcript PDFs, argument dates, and docket numbers for a Supreme Court term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Flist-argument-transcripts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Flist-argument-transcripts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "supremecourt/list-argument-transcripts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('supremecourt/list-argument-transcripts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("supremecourt/list-argument-transcripts", {});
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
	result, err := c.Run(ctx, "supremecourt/list-argument-transcripts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/supremecourt/list-argument-transcripts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | string |  | Four-digit October Term year (e.g. '2024', '2025'). Defaults to '2025'.  |
| `limit` | number |  | Maximum number of transcripts to return. Defaults to 50.  |
| `query` | string |  | Optional case-insensitive filter matched against case name or docket number.  |

## Details

This API returns a list of official oral argument transcripts from the Supreme Court of the United States for a specified term year. Each record includes the case name, docket number, argument date, and a direct URL to the transcript PDF. Requests accept an optional four-digit term year, a text query to filter by case name or docket, and a result limit.

### Use cases

- Downloading oral argument transcript PDFs for cases argued during a specific Supreme Court term.
- Looking up the argument date and official transcript for a dispute using its docket number.
- Monitoring newly added Supreme Court transcripts for automated legal research pipelines.
- Archiving historical Supreme Court argument records by term year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/supremecourt/list-argument-transcripts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of transcripts to return. Defaults to 50. |
| `query` | string | No | Optional case-insensitive filter matched against case name or docket number. |
| `year` | string | No | Four-digit October Term year (e.g. '2024', '2025'). Defaults to '2025'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "argument_date": "04/20/26",
      "case_name": "Sripetch v. SEC",
      "docket": "25-466",
      "transcript_url": "https://www.supremecourt.gov/oral_arguments/argument_transcripts/2025/25-466_fd9g.pdf"
    }
  ],
  "source_url": "https://www.supremecourt.gov/oral_arguments/argument_transcript/2025",
  "total_count": 58,
  "year": "2025"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of oral argument transcript records matching the request parameters. |
| `items[].argument_date` | Date the oral argument occurred, formatted as MM/DD/YY. |
| `items[].case_name` | Name of the case as listed on the Supreme Court argument calendar. |
| `items[].docket` | Supreme Court docket number assigned to the case, such as '25-466'. |
| `items[].transcript_url` | Direct HTTPS link to the official argument transcript PDF on supremecourt.gov. |
| `source_url` | Webpage URL on the Supreme Court site where these transcripts are published. |
| `total_count` | Total count of transcript records available for the requested term year. |
| `year` | Four-digit October Term year for the returned records (e.g., '2025'). |

### Notes

- The `year` parameter requires a four-digit October Term string (such as '2024' or '2025') and defaults to '2025' when omitted.
- Results can be filtered using `query`, which performs a case-insensitive match against case names and docket numbers.
- The `limit` parameter caps the number of records returned in `items[]` and defaults to 50.
- To retrieve complete filing histories for a case, pass the `docket` number to [supremecourt/get-docket](get-docket.md).
- Data comes from Supreme Court of the United States and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/supremecourt/list-argument-transcripts.json`](../../../catalog/models/supremecourt/list-argument-transcripts.json) · Store page: https://www.sandbase.ai/model/supremecourt/list-argument-transcripts
