# IEEE Xplore Publication Details API: pricing, parameters and code examples

`ieeexplore-ieee/get-publication` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Fget-publication#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A publication_number from a search record or get_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-publication#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-publication#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/get-publication", "publication_number": "8026122"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/get-publication', {'publication_number': '8026122'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/get-publication", {
  "publication_number": "8026122"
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
	result, err := c.Run(ctx, "ieeexplore-ieee/get-publication", sandbase.Params{
		"publication_number": "8026122",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ieeexplore-ieee/get-publication` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `publication_number` | string | yes | punumber / pubid of the journal or conference proceedings. Pattern: ^[0-9]{1,15}$.  |

## Details

This API retrieves detailed metadata for an IEEE Xplore publication—such as a journal, magazine, or conference proceedings—using its numeric publication identifier. It returns information including titles, publication dates, DOIs, ISSNs, current issue details, content types, and bibliographic metrics.

### Use cases

- Looking up conference details and dates for an event identified in search results.
- Extracting current issue identifiers to fetch article tables of contents.
- Verifying publication metadata like ISSNs, publishers, and DOIs for cataloging.
- Checking journal impact factors, CiteScores, and open access status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/get-publication" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication_number": "8026122"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `publication_number` | string | Yes | punumber / pubid of the journal or conference proceedings. Pattern: ^[0-9]{1,15}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aims_and_scope_html": null,
  "article_influence_score": null,
  "cite_score": null,
  "conference_date": "11-15 July 2017",
  "content_type": "Conferences",
  "cover_image_url": "https://ieeexplore.ieee.org/xploreAssets/images/coverimages/8026122/8026122_coverimage.gif",
  "current_issue": {
    "date": "July, 2017",
    "issue": null,
    "issue_number": "8036736",
    "volume": null
  },
  "doi": "10.1109/EMBC39604.2017",
  "doi_url": "https://doi.org/10.1109/EMBC39604.2017",
  "eigenfactor_score": null,
  "impact_factor": null,
  "is_open_access": false,
  "issns": [
    {
      "format": "Print ISSN",
      "value": "1557-170X"
    }
  ],
  "observed_at_ms": 1798437387445,
  "parent_publication_number": "1000269",
  "parent_title": "Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)",
  "publication_number": "8026122",
  "publication_year": "2017",
  "publisher": "IEEE",
  "sponsoring_organizations": [],
  "subject_categories": [],
  "title": "2017 39th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)",
  "url": "https://ieeexplore.ieee.org/xpl/conhome/8026122/proceeding"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_number` | The unique numeric identifier of the publication in IEEE Xplore. |
| `title` | The full title of the conference proceedings, journal, or magazine. |
| `content_type` | The publication type category, such as 'Conferences' or journals. |
| `conference_date` | The human-readable date range during which the conference was held. |
| `doi` | The Digital Object Identifier assigned to the overall publication or proceedings. |
| `issns[].value` | The standard ISSN code assigned to the publication format. |
| `issns[].format` | The medium for the associated ISSN, such as 'Print ISSN' or 'Electronic ISSN'. |
| `current_issue.issue_number` | The issue identifier needed to query the table of contents using [ieeexplore-ieee/list-issue-articles](list-issue-articles.md). |
| `parent_publication_number` | The publication identifier of the overarching conference series or parent publication. |

### Notes

- The `publication_number` parameter must be a numeric string of up to 15 digits, matching the regex pattern `^[0-9]{1,15}$`.
- Journal-specific metrics like `impact_factor`, `cite_score`, and `eigenfactor_score` will be `null` for conference proceedings.
- You can find publication IDs in the output of [ieeexplore-ieee/get-article](get-article.md) or [ieeexplore-ieee/search-articles](search-articles.md).
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/get-publication.json`](../../../catalog/models/ieeexplore-ieee/get-publication.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/get-publication
