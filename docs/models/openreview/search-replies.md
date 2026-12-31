# OpenReview Review And Discussion Search API: pricing, parameters and code examples

`openreview/search-replies` · data API · OpenReview · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openreview.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openreview%2Fsearch-replies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find public reviews or discussion that mention a topic, or read how a venue's reviewers rated papers on a subject.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Fsearch-replies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Fsearch-replies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openreview/search-replies", "query": "\"prior art\""}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openreview/search-replies', {'query': '"prior art"'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openreview/search-replies", {
  "query": "\"prior art\""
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
	result, err := c.Run(ctx, "openreview/search-replies", sandbase.Params{
		"query": "\"prior art\"",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openreview/search-replies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page, 1-100 (default 25).  |
| `query` | string | yes | Search terms matched against the reply content (full-text). Unquoted terms are matched individually (a note matching any one term is a hit, so broad multi-term queries fill the 10000-hit cap with noise); wrap the whole…  |
| `venue` | string |  | Venue group id to scope the search to, e.g. `ICLR.cc/2025/Conference`. The index matches the id as a case-sensitive prefix: a parent id such as `NeurIPS.cc/2026` covers every track and workshop of that year,…  |
| `offset` | number |  | Zero-based offset of the first result; pass the previous page's `next_offset` to continue.  |

## Details

This API performs full-text search across public OpenReview reply notes, including reviews, meta-reviews, decisions, and comments. It requires a search query string and accepts optional pagination parameters and a venue group identifier to scope results.

### Use cases

- Find peer reviews that discuss specific methodologies, baselines, or datasets.
- Examine reviewer feedback and ratings for submissions across a specific conference year.
- Identify common reviewer criticisms, such as issues concerning prior art, within a research subfield.
- Analyze meta-reviews and final decisions to track recurring reasons for paper rejections or acceptances.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openreview/search-replies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "\"prior art\""}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per page, 1-100 (default 25). |
| `offset` | number | No | Zero-based offset of the first result; pass the previous page's `next_offset` to continue. |
| `query` | string | Yes | Search terms matched against the reply content (full-text). Unquoted terms are matched individually (a note matching any one term is a hit, so broad multi-term queries fill the 10000-hit cap with noise); wrap the whole query in double quotes (`"prior art"`) for an exact phrase match. Quotes around only part of the query and operators such as `+` are ignored. Must contain a non-whitespace character. |
| `venue` | string | No | Venue group id to scope the search to, e.g. `ICLR.cc/2025/Conference`. The index matches the id as a case-sensitive prefix: a parent id such as `NeurIPS.cc/2026` covers every track and workshop of that year, `NeurIPS.cc/2026/Conference` only the main track. A venue that has not released its reviews publicly (a NeurIPS main track before the conference, get_venue `public_submissions` unset) yields an empty page, with an `empty_venue_scope` warning. Omit or pass `all` for every venue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "limit": 25,
  "next_offset": 25,
  "observed_at_ms": 1798441386863,
  "offset": 0,
  "query": "\"prior art\"",
  "replies": [
    {
      "comment": null,
      "confidence": "3: You are fairly confident in your assessment. It is possible that you did not understand some parts of the submission or that you are unfamiliar with some ...",
      "content": {
        "code_of_conduct": "Yes",
        "confidence": "3: You are fairly confident in your assessment. It is possible that you did not understand some parts of the submission or that you are unfamiliar with some ...",
        "contribution": "3 good",
        "flag_for_ethics_review": [
          "No ethics review needed."
        ],
        "limitations": "1) An important limitation of this method is that it is sensitive to the scale of the face of the driving video. For example, around the 1:47 of the suppleme...",
        "presentation": "4 excellent",
        "questions": "N/A",
        "rating": "6: Weak Accept: Technically solid, moderate-to-high impact paper, with no major concerns with respect to evaluation, resources, reproducibility, ethical cons...",
        "soundness": "3 good",
        "strengths": "1) Qualitative results show that the proposed method is clearly model finer facial movement much better than prior art, especially around the eye. FNeVR is v...",
        "summary": "This paper proposes a method for face animation via learning to refine a coarse motion field. The refinement is performed in a recurrent manner using the pre...",
        "weaknesses": "1) Across all the results, I notice a strong identity shift during animation. While this is common (and seemingly worse) in prior art as well, it is importan..."
      },
      "contribution": "3 good",
      "created_at_ms": 1688420942962,
      "domain": "NeurIPS.cc/2023/Conference",
      "forum": "m9uHv1Pxq7",
      "forum_url": "https://openreview.net/forum?id=m9uHv1Pxq7&noteId=UcTOm4AtSa",
      "id": "UcTOm4AtSa",
      "invitation": "NeurIPS.cc/2023/Conference/Submission1156/-/Official_Review",
      "kind": "Official_Review",
      "modified_at_ms": 1702410772204,
      "number": 2,
      "paper_title": "Learning Motion Refinement for Unsupervised Face Animation",
      "paper_venue": "NeurIPS 2023 poster",
      "paper_venue_id": "NeurIPS.cc/2023/Conference",
      "presentation": "4 excellent",
      "questions": "N/A",
      "rating": "6: Weak Accept: Technically solid, moderate-to-high impact paper, with no major concerns with respect to evaluation, resources, reproducibility, ethical cons...",
      "readers": [
        "everyone"
      ],
      "reply_to": "m9uHv1Pxq7",
      "signatures": [
        "NeurIPS.cc/2023/Conference/Submission1156/Reviewer_SbHP"
      ],
      "soundness": "3 good",
      "strengths": "1) Qualitative results show that the proposed method is clearly model finer facial movement much better than prior art, especially around the eye. FNeVR is v...",
      "summary": "This paper proposes a method for face animation via learning to refine a coarse motion field. The refinement is performed in a recurrent manner using the pre...",
      "title": null,
      "weaknesses": "1) Across all the results, I notice a strong identity shift during animation. While this is common (and seemingly worse) in prior art as well, it is importan..."
    }
  ],
  "source_url": "https://api2.openreview.net/notes/search?term=%22prior+art%22&type=terms&content=all&group=all&source=reply&limit=25&offset=0",
  "total": 1339,
  "total_capped": false,
  "venue": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of reply notes matching the search criteria. |
| `next_offset` | The zero-based offset index to provide in subsequent requests to retrieve the next page of results. |
| `replies[].id` | The unique identifier of the specific reply note. |
| `replies[].forum` | The unique paper or submission ID that this reply belongs to. |
| `replies[].kind` | The category of the reply, such as Official_Review, Official_Comment, Meta_Review, or Decision. |
| `replies[].rating` | The score or evaluation string submitted by the reviewer, or null if not applicable to the reply kind. |
| `replies[].content` | An object containing the full structured form responses, such as strengths, weaknesses, summary, and questions. |
| `replies[].paper_title` | The title of the submission thread that this reply note is attached to. |
| `replies[].created_at_ms` | The creation timestamp of the reply note in milliseconds since the Unix epoch. |

### Notes

- Unquoted search terms match notes containing any single term; wrap the entire query in double quotes for an exact phrase match.
- Replies cannot be filtered to a single paper ID through this endpoint; search broadly and group results client-side using the `forum` field, or use [openreview/search-submissions](search-submissions.md) to locate submissions first.
- Results depend on individual venue disclosure policies; searching a venue before its reviews are released publicly returns an empty response.
- To target specific venues or sub-tracks, check venue group IDs with [openreview/get-venue](get-venue.md) or [openreview/list-venues](list-venues.md).
- Data comes from OpenReview and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openreview/search-replies.json`](../../../catalog/models/openreview/search-replies.json) · Store page: https://www.sandbase.ai/model/openreview/search-replies
