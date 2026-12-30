# OpenReview Search Submissions API: pricing, parameters and code examples

`openreview/search-submissions` · data API · OpenReview · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openreview.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openreview%2Fsearch-submissions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find papers by topic, title, author or keyword, or find the forum id and venue id behind a paper.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Fsearch-submissions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Fsearch-submissions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openreview/search-submissions", "query": "diffusion models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openreview/search-submissions', {'query': 'diffusion models'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openreview/search-submissions", {
  "query": "diffusion models"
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
	result, err := c.Run(ctx, "openreview/search-submissions", sandbase.Params{
		"query": "diffusion models",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openreview/search-submissions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `api` | string |  | Which OpenReview index to search; the two are disjoint. `v2` (api2.openreview.net; default): venues run on API 2, i.e. NeurIPS 2023, ICLR 2024 and every later edition, TMLR and the `OpenReview.net/Public_Article` dblp…  |
| `field` | string |  | Which content fields the terms are matched against (default `all`).  |
| `limit` | number |  | Results per page, 1-100 (default 25).  |
| `query` | string | yes | Search terms (full-text, e.g. `diffusion models`, `Yoshua Bengio` with field `authors`). Unquoted terms are matched individually (a note matching any one term is a hit, so broad multi-term queries fill the 10000-hit…  |
| `venue` | string |  | Venue group id to scope the search to, e.g. `ICLR.cc/2025/Conference` or `TMLR` (the `id` from list_venues / get_venue). The index matches the id as a case-sensitive prefix: a parent id such as `NeurIPS.cc/2026` covers…  |
| `offset` | number |  | Zero-based offset of the first result; pass the previous page's `next_offset` to continue.  |

## Details

This API performs full-text search across public OpenReview paper submissions, returning matching documents alongside metadata such as titles, abstracts, authors, venue identifiers, links, and publication timestamps. Searches can be scoped to specific fields or venues across either the current v2 index or the legacy v1 index. A non-whitespace query string is required, while limits, offsets, and venue filters are optional.

### Use cases

- Find accepted, rejected, or preprint papers related to specific machine learning topics.
- Retrieve paper metadata, author profiles, and forum IDs matching an author's name.
- Locate the OpenReview forum ID and direct PDF links for a specific paper title.
- Track submissions scoped to a specific conference track or workshop using venue prefix matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openreview/search-submissions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "diffusion models"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `api` | string | No | Which OpenReview index to search; the two are disjoint. `v2` (api2.openreview.net; default): venues run on API 2, i.e. NeurIPS 2023, ICLR 2024 and every later edition, TMLR and the `OpenReview.net/Public_Article` dblp preprint records. `v1` (api.openreview.net; rate-limited to 5 requests per minute per IP): ICLR 2017-2023, NeurIPS 2021-2022 and their workshops, older dblp records. A paper from ICLR 2023 (e.g. ReAct) is found only with `v1`; an empty page carries an `other_index` warning naming the index to retry. |
| `field` | string | No | Which content fields the terms are matched against (default `all`). |
| `limit` | number | No | Results per page, 1-100 (default 25). |
| `offset` | number | No | Zero-based offset of the first result; pass the previous page's `next_offset` to continue. |
| `query` | string | Yes | Search terms (full-text, e.g. `diffusion models`, `Yoshua Bengio` with field `authors`). Unquoted terms are matched individually (a note matching any one term is a hit, so broad multi-term queries fill the 10000-hit cap with noise); wrap the whole query in double quotes (`"prior art"`) for an exact phrase match. Quotes around only part of the query and operators such as `+` are ignored. Must contain a non-whitespace character. |
| `venue` | string | No | Venue group id to scope the search to, e.g. `ICLR.cc/2025/Conference` or `TMLR` (the `id` from list_venues / get_venue). The index matches the id as a case-sensitive prefix: a parent id such as `NeurIPS.cc/2026` covers every track and workshop of that year, `NeurIPS.cc/2026/Conference` only the main track. A venue that has not released its submissions publicly (a NeurIPS main track before the conference, get_venue `public_submissions` unset) yields an empty page, with an `empty_venue_scope` warning. Omit or pass `all` for every venue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api": "v2",
  "count": 25,
  "field": "all",
  "limit": 25,
  "next_offset": 25,
  "observed_at_ms": 1798441387910,
  "offset": 0,
  "query": "diffusion models",
  "source_url": "https://api2.openreview.net/notes/search?term=diffusion+models&type=terms&content=all&group=all&source=forum&limit=25&offset=0",
  "submissions": [
    {
      "abstract": "Diffusion models have significantly advanced the field of image synthesis, making the protection of their intellectual property (IP) a critical concern. Exis...",
      "api_version": 2,
      "author_ids": [
        "~Pengzhen_Chen2"
      ],
      "authors": [
        "Pengzhen Chen"
      ],
      "bibtex": null,
      "created_at_ms": 1763215560514,
      "domain": "OpenReview.net/Archive",
      "forum": "6K1wTmV7E8",
      "forum_url": "https://openreview.net/forum?id=6K1wTmV7E8",
      "html_url": "https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_PlugMark_A_Plug-in_Zero-Watermarking_Framework_for_Diffusion_Models_ICCV_2025_paper.pdf",
      "id": "6K1wTmV7E8",
      "invitations": [
        "OpenReview.net/Archive/-/Direct_Upload"
      ],
      "keywords": null,
      "license": "CC BY 4.0",
      "modified_at_ms": 1763215560514,
      "number": 41409,
      "pdf_url": null,
      "published_at_ms": 1761300000000,
      "title": "PlugMark: A Plug-in Zero-Watermarking Framework for Diffusion Models",
      "tldr": null,
      "venue": "watermarking， diffusion models",
      "venue_id": "OpenReview.net/Archive"
    }
  ],
  "total": 10000,
  "total_capped": true,
  "venue": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `api` | The OpenReview API index version searched, either 'v1' or 'v2'. |
| `count` | The number of submission records returned in the current page. |
| `next_offset` | The zero-based offset to supply in the subsequent request to fetch the next page of results. |
| `total` | The total number of matching submissions found, capped at 10000 on the v2 index. |
| `total_capped` | A boolean indicating whether the total count reached the index's maximum reporting limit. |
| `submissions[].id` | The unique OpenReview identifier for the submission note. |
| `submissions[].title` | The full title of the submitted paper. |
| `submissions[].authors` | A list of author display names credited on the submission. |
| `submissions[].venue_id` | The venue or archive group identifier associated with the submission state, such as an accepted conference track or preprint archive. |
| `submissions[].published_at_ms` | The publication date and time represented as a Unix timestamp in milliseconds. |

### Notes

- Unquoted search terms match individually across fields, while wrapping the entire query in double quotes performs an exact phrase match.
- The v1 and v2 indices are disjoint: use `api: 'v1'` for ICLR 2017–2023 or NeurIPS 2021–2022, and the default `api: 'v2'` for NeurIPS 2023, ICLR 2024, and later venues.
- Venue scoping performs a prefix match on venue IDs found via [openreview/list-venues](list-venues.md) or verified with [openreview/get-venue](get-venue.md).
- Results with a `venue_id` matching `OpenReview.net/Archive` or `dblp.org/...` indicate preprint records rather than active conference submissions.
- Data comes from OpenReview and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openreview/search-submissions.json`](../../../catalog/models/openreview/search-submissions.json) · Store page: https://www.sandbase.ai/model/openreview/search-submissions
