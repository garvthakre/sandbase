# Lever job boards Posting API: pricing, parameters and code examples

`lever/posting` · data API · Lever job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lever-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lever%2Fposting#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetch the complete text of a posting whose id came from `postings` or from a jobs.lever.co URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lever%2Fposting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lever%2Fposting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lever/posting", "company": "leverdemo-8", "posting_id": "767f50b5-03bc-488b-8f63-18bf07ccf70a"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lever/posting', {'company': 'leverdemo-8', 'posting_id': '767f50b5-03bc-488b-8f63-18bf07ccf70a'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lever/posting", {
  "company": "leverdemo-8",
  "posting_id": "767f50b5-03bc-488b-8f63-18bf07ccf70a"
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
	result, err := c.Run(ctx, "lever/posting", sandbase.Params{
		"company": "leverdemo-8",
		"posting_id": "767f50b5-03bc-488b-8f63-18bf07ccf70a",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lever/posting` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted posting URL https://jobs.lever.co/<company>/<uuid>[/apply]. Exactly one of url or company+posting_id. Pattern: ^https?://(www\.)?jobs(\.eu)?\.lever\.co/[A-Za-z0-9][A-Za-z0-9._-]*/[0-9a-fA-F-]{36}.  |
| `region` | string |  | Lever data center hosting the board; defaults to `us`, or to the region of the pasted URL's host.  |
| `company` | string |  | Board slug (the <company> in https://jobs.lever.co/<company>). Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$.  |
| `posting_id` | string |  | Posting UUID from `postings` items or the URL path. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |

## Details

This API retrieves detailed data for an individual job posting hosted on Lever, including full HTML and plain text descriptions. Requests require either a direct Lever posting URL or a combination of the company slug and posting UUID, with an optional region parameter.

### Use cases

- Displaying the full formatted description and requirements list for a specific Lever job opening.
- Extracting plain-text job descriptions for natural language processing, indexing, or parsing.
- Synchronizing detailed posting metadata such as workplace type, team, and department into an external job board.
- Resolving a direct jobs.lever.co link into structured data including application URLs and location arrays.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lever/posting" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "leverdemo-8", "posting_id": "767f50b5-03bc-488b-8f63-18bf07ccf70a"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | Board slug (the <company> in https://jobs.lever.co/<company>). Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `posting_id` | string | No | Posting UUID from `postings` items or the URL path. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `region` | string | No | Lever data center hosting the board; defaults to `us`, or to the region of the pasted URL's host. |
| `url` | string | No | A pasted posting URL https://jobs.lever.co/<company>/<uuid>[/apply]. Exactly one of url or company+posting_id. Pattern: ^https?://(www\.)?jobs(\.eu)?\.lever\.co/[A-Za-z0-9][A-Za-z0-9._-]*/[0-9a-fA-F-]{36}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "all_locations": [
    "San Diego, California"
  ],
  "api_url": "https://api.lever.co/v0/postings/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a?mode=json",
  "apply_url": "https://jobs.lever.co/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a/apply",
  "body": {
    "additional_html": "<div><span style=\"font-size: 18px\">THE LEVER STORY</span></div><div>Lever builds modern recruiting software for teams to source, interview, and hire top tale...",
    "additional_text": "THE LEVER STORY\nLever builds modern recruiting software for teams to source, interview, and hire top talent. Our team strives to set a new bar for enterprise...",
    "description_body_html": "<div><b>Customer Experience Specialist</b></div><div>Cottonwood Residential believes your work should be an extension and a reflection of who you are. We enc...",
    "description_body_text": "Customer Experience Specialist\nCottonwood Residential believes your work should be an extension and a reflection of who you are. We encourage our staff to de...",
    "description_html": "<div><span style=\"font-size: 16px;\">________This is an example!________</span></div><div><br></div><div><span style=\"font-size: 16px;\">PLEASE READ: these job...",
    "description_text": "________This is an example!________\n\nPLEASE READ: these jobs are testing jobs of Lever's testing environment - please do not apply for this job.\n\nLever was f...",
    "full_text": "________This is an example!________\n\nPLEASE READ: these jobs are testing jobs of Lever's testing environment - please do not apply for this job.\n\nLever was f...",
    "lists": [
      {
        "content_html": "<li>Ability to deliver great customer service and to be invigorated by constant personal interaction.</li><li>Ability to speak, read and write the English la...",
        "items": [
          "Ability to deliver great customer service and to be invigorated by constant personal interaction."
        ],
        "title": "Requirements:"
      }
    ],
    "opening_html": "<div><span style=\"font-size: 16px;\">________This is an example!________</span></div><div><br></div><div><span style=\"font-size: 16px;\">PLEASE READ: these job...",
    "opening_text": "________This is an example!________\n\nPLEASE READ: these jobs are testing jobs of Lever's testing environment - please do not apply for this job.\n\nLever was f..."
  },
  "commitment": "Part-time",
  "company": "leverdemo-8",
  "country": "US",
  "created_at": "2020-02-19T23:22:06Z",
  "created_at_ms": 1582154526638,
  "department": "Customer Success",
  "hosted_url": "https://jobs.lever.co/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a",
  "id": "767f50b5-03bc-488b-8f63-18bf07ccf70a",
  "level": null,
  "location": "San Diego, California",
  "observed_at_ms": 1798442023486,
  "region": "us",
  "salary": null,
  "salary_description": null,
  "source_url": "https://jobs.lever.co/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a",
  "team": "Customer Success Team",
  "title": "[TEMPLATE] Customer Experience Specialist",
  "workplace_type": "remote"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique UUID identifier of the job posting. |
| `title` | The job title for the position. |
| `commitment` | The employment arrangement type, such as 'Part-time' or 'Full-time'. |
| `workplace_type` | The working model for the role, such as 'remote'. |
| `all_locations[]` | Array of geographic location strings where the position is available. |
| `body.full_text` | The consolidated complete text content of the job listing description. |
| `body.lists[].title` | The heading for a structured list section within the job description, such as requirements. |
| `body.lists[].items[]` | The individual requirement or qualification text items within a list section. |
| `created_at` | The ISO 8601 UTC timestamp indicating when the posting was created. |
| `apply_url` | The direct URL to the candidate application form for the posting. |

### Notes

- Requests must supply either `url` or both `company` and `posting_id`; passing both configurations is not accepted.
- The `region` parameter accepts data center identifiers like `us` and defaults based on the host region if a URL is provided.
- To obtain lists of posting UUIDs across an organization's board, query [lever/postings](postings.md).
- Data comes from Lever job boards and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lever/posting.json`](../../../catalog/models/lever/posting.json) · Store page: https://www.sandbase.ai/model/lever/posting
