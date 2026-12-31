# NoDesk Job Details API: pricing, parameters and code examples

`nodesk/get-job` · data API · NoDesk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nodesk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nodesk%2Fget-job#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the full posting and the official apply link for a job found through search_jobs, latest_jobs, get_company or a pasted nodesk.co/remote-jobs/{slug}/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nodesk/get-job", "slug": "travis-ci-qa-engineer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nodesk/get-job', {'slug': 'travis-ci-qa-engineer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nodesk/get-job", {
  "slug": "travis-ci-qa-engineer"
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
	result, err := c.Run(ctx, "nodesk/get-job", sandbase.Params{
		"slug": "travis-ci-qa-engineer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nodesk/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Posting URL https://nodesk.co/remote-jobs/{slug}/. Exactly one of slug or url.  |
| `slug` | string |  | Job slug, e.g. pulumi-senior-principal-product-manager-iac-cloud. Exactly one of slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

The NoDesk Get Job API retrieves detailed information for a single job posting, including full HTML and text descriptions, company details, employment terms, and application links. It requires either the job's unique slug or its full NoDesk URL as input.

### Use cases

- Display the full job description and requirements on a remote job aggregator.
- Check whether an existing job listing is still open or has expired before showing it to users.
- Direct applicants to the official external application portal via the verified application URL.
- Fetch hiring company profile details and official website URLs for a specific vacancy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nodesk/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "travis-ci-qa-engineer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Job slug, e.g. pulumi-senior-principal-product-manager-iac-cloud. Exactly one of slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | Posting URL https://nodesk.co/remote-jobs/{slug}/. Exactly one of slug or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applicant_location_requirement": "Anywhere",
  "apply_url": null,
  "category": "Engineering",
  "company": {
    "logo_url": "https://nodesk.co/remote-companies/assets/logos/travis-ci.19105bae2993ff13ea3d38f4293348918caf389904c52304347e863fb4d2424e.png",
    "name": "Travis CI",
    "profile_url": "https://nodesk.co/remote-companies/travis-ci/",
    "slug": "travis-ci",
    "social_urls": [
      "https://x.com/travisci"
    ],
    "tagline": "Continuous integration and delivery service for your GitHub projects",
    "website": "https://www.travis-ci.com/"
  },
  "date_posted": "2019-07-02",
  "description_html": "\n\n\n\n<p>\n  Travis CI is hiring a remote QA Engineer. This is a full-time position that is 100% remote with no geographical restrictions. Work remotely from an...",
  "description_text": "Travis CI is hiring a remote QA Engineer. This is a full-time position that is 100% remote with no geographical restrictions. Work remotely from anywhere.\nTr...",
  "employment_types": [
    "FULL_TIME"
  ],
  "job_location_type": "TELECOMMUTE",
  "location": "Remote-First",
  "observed_at_ms": 1798442831578,
  "region": "Remote-First",
  "salary": null,
  "salary_display": null,
  "slug": "travis-ci-qa-engineer",
  "source_url": "https://nodesk.co/remote-jobs/travis-ci-qa-engineer/",
  "status": "expired",
  "tags": [
    "Engineer"
  ],
  "title": "QA Engineer",
  "valid_through": "2019-07-02"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official job title for the position. |
| `status` | The current availability status of the job posting, such as 'expired' or open. |
| `apply_url` | The external URL where candidates apply, which is null when the posting has expired. |
| `company.name` | The display name of the hiring organization. |
| `company.website` | The primary website URL of the hiring company. |
| `description_text` | The complete job posting text stripped of HTML tags. |
| `employment_types[]` | Standard employment arrangement categories, such as FULL_TIME. |
| `date_posted` | The original publication date formatted as YYYY-MM-DD. |
| `tags[]` | Keywords and skill categories associated with the role. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the listing data was last observed. |

### Notes

- You must provide exactly one parameter: either `slug` (formatted as lowercase alphanumeric words separated by hyphens) or the complete `url`.
- Expired postings remain accessible with a status of 'expired', but their `apply_url` field is set to null.
- Job slugs and URLs can be discovered using [nodesk/search-jobs](search-jobs.md) or [nodesk/latest-jobs](latest-jobs.md).
- Data comes from NoDesk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nodesk/get-job.json`](../../../catalog/models/nodesk/get-job.json) · Store page: https://www.sandbase.ai/model/nodesk/get-job
