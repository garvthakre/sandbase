# TenderNed Get Notice Questions API: pricing, parameters and code examples

`tenderned-nl/get-notice-questions` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Fget-notice-questions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After get_notice for notices with an open or completed question round.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-notice-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-notice-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/get-notice-questions", "publication_id": "443070"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/get-notice-questions', {'publication_id': '443070'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/get-notice-questions", {
  "publication_id": "443070"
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
	result, err := c.Run(ctx, "tenderned-nl/get-notice-questions", sandbase.Params{
		"publication_id": "443070",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/get-notice-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.tenderned.nl/aankondigingen/overzicht/{publicatieId} URL (tabs, query strings and fragments are ignored).  |
| `publication_id` | string |  | TenderNed `publicatieId` of one notice version, e.g. `443070` (from a search_notices row or the public URL). Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves published clarification questions and answers (nota van inlichtingen) for a specific TenderNed procurement notice. It accepts either a numeric publication ID or the public notice overview URL as input. The response includes individual Q&A pairs, associated lot details, publication timestamps, and a link to the official Q&A document in PDF format.

### Use cases

- Tracking requirement changes and tender specification adjustments published during open question rounds.
- Extracting questions and official buyer responses for specific tender lots to evaluate bidding feasibility.
- Downloading the complete official Q&A clarification PDF for archival or offline compliance reviews.
- Alerting bid teams when new information notices (nota van inlichtingen) are released for monitored tenders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/get-notice-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication_id": "443070"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `publication_id` | string | No | TenderNed `publicatieId` of one notice version, e.g. `443070` (from a search_notices row or the public URL). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted https://www.tenderned.nl/aankondigingen/overzicht/{publicatieId} URL (tabs, query strings and fragments are ignored). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "country": "NL",
  "language": "nl",
  "observed_at_ms": 1798476631756,
  "pdf_url": "https://www.tenderned.nl/papi/tenderned-rs-tns/v2/publicaties/443070/vragen-antwoorden/content",
  "publication_id": "443070",
  "questions": [
    {
      "answer": "Bedankt voor uw oplettendheid. De eis is aangepast tot €100.000. \n\nBijlagen D.1 en D.2 zijn aangepast, de oude versie zijn verwijderd en de nieuwe versies (-...",
      "information_notice": "Nota van inlichtingen 2026-09-03-2",
      "lots": [
        {
          "number": 1,
          "title": "Uitwerking centrumplannen Teylingen",
          "withdrawn": false
        }
      ],
      "number": 1,
      "question": "In paragraaf 3.3.3 van uw aanbestedingsleidraad staat bij beide kerncompetentie eisen een omzet eis van ontwerpwerkzaamheden van minimaal EUR 500.000 opgenom...",
      "released_at": "2026-09-03T14:56:51.278208",
      "subject": "Kerncompetentie omzet eisen"
    }
  ],
  "source_url": "https://www.tenderned.nl/aankondigingen/overzicht/443070/vraag-en-antwoord",
  "time_zone": "Europe/Amsterdam"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | The TenderNed publication identifier for the notice version as a numeric string. |
| `count` | The total number of published questions returned in the list. |
| `pdf_url` | Direct URL to download the complete questions and answers document as a PDF. |
| `questions[].number` | Sequential index of the question within the tender's clarification list. |
| `questions[].subject` | Headline or topic title assigned to the specific clarification question. |
| `questions[].question` | The full text of the question submitted by an interested party. |
| `questions[].answer` | The contracting authority's official response to the submitted question. |
| `questions[].information_notice` | The title or round identifier of the information notice (nota van inlichtingen) containing this entry. |
| `questions[].released_at` | ISO 8601 timestamp representing when the answer was published. |
| `questions[].lots[].number` | Numeric identifier of the specific tender lot associated with the question. |

### Notes

- You must provide either `publication_id` (1 to 12 digits) or a valid TenderNed `url`; query strings and URL fragments are ignored.
- Notices without an active or finished question round return an empty `questions` array, while an invalid ID returns a not_found error.
- Use [tenderned-nl/get-notice](get-notice.md) or [tenderned-nl/search-notices](search-notices.md) to find valid `publication_id` values before requesting Q&A details.
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/get-notice-questions.json`](../../../catalog/models/tenderned-nl/get-notice-questions.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/get-notice-questions
