# Canadian Patents Database Record Details API: pricing, parameters and code examples

`brevets-patents-ic-gc-ca/get-patent` · data API · Canadian Patents Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-patents-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brevets-patents-ic-gc-ca%2Fget-patent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a CA patent or application number (from search_patents or a CPD URL) and need its bibliographic data, status, abstract, history or document list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brevets-patents-ic-gc-ca%2Fget-patent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brevets-patents-ic-gc-ca%2Fget-patent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brevets-patents-ic-gc-ca/get-patent", "patent_number": "2959893"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brevets-patents-ic-gc-ca/get-patent', {'patent_number': '2959893'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brevets-patents-ic-gc-ca/get-patent", {
  "patent_number": "2959893"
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
	result, err := c.Run(ctx, "brevets-patents-ic-gc-ca/get-patent", sandbase.Params{
		"patent_number": "2959893",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brevets-patents-ic-gc-ca/get-patent` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A CPD patent page URL (`.../opic-cipo/cpd/eng/patent/<number>/summary.html` or the French `.../fra/brevet/<number>/sommaire.html`) instead of `patent_number`.  |
| `language` | string |  | Interface language of the summary page (labels such as status, event descriptions and fee types). Titles and abstracts are always returned in both languages when the record has them.  |
| `include_text` | boolean |  | Also return the full claims and description text (can be tens of kilobytes).  |
| `patent_number` | string |  | CA patent or application number, digits only or prefixed with `CA` (e.g. `2553707`, `CA 3110539`).  |

## Details

This API retrieves the full public record of a Canadian patent or patent application from the Canadian Patents Database (CPD). It returns bibliographic details, current legal status, inventor and applicant data, administrative history, fee logs, and document references. Requests require either a Canadian patent number or a direct CPD summary URL.

### Use cases

- Checking whether a Canadian patent application is active, granted, or deemed abandoned.
- Tracking ownership changes by inspecting current and past owners on record.
- Auditing fee payment dates and statutory maintenance deadlines for patent portfolios.
- Extracting IPC classification codes and priority claim filings for competitive intelligence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brevets-patents-ic-gc-ca/get-patent" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"patent_number": "2959893"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_text` | boolean | No | Also return the full claims and description text (can be tens of kilobytes). |
| `language` | string | No | Interface language of the summary page (labels such as status, event descriptions and fee types). Titles and abstracts are always returned in both languages when the record has them. |
| `patent_number` | string | No | CA patent or application number, digits only or prefixed with `CA` (e.g. `2553707`, `CA 3110539`). |
| `url` | string | No | A CPD patent page URL (`.../opic-cipo/cpd/eng/patent/<number>/summary.html` or the French `.../fra/brevet/<number>/sommaire.html`) instead of `patent_number`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract_en": null,
  "abstract_fr": "A method for playing a word-forming and word-guessing board game (10) between at least a first player and a second player includes (i) each of the players se...",
  "additional_term": "No",
  "agent": "BORDEN LADNER GERVAIS LLP",
  "applicants": [
    {
      "country": "United States of America",
      "name": "THE UPPER DECK COMPANY"
    }
  ],
  "associate_agent": null,
  "current_owners_on_record": [
    "TED J. FECHSER"
  ],
  "dedicated_to_public": "N/A",
  "documents": [
    {
      "date": "2017-03-03",
      "description": "Description",
      "modification_date": "20170303",
      "object_name": "{8C783940-0003-C080-86D7-BB984397E47B}",
      "pages": 26,
      "size_kb": 1480,
      "viewer_url": "https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/patent/2959893/images.html?modificationDate=20170303&page=1&scale=75&rotation=0&frenchDocType=Description&..."
    }
  ],
  "event_history": [
    {
      "date": "2022-09-06",
      "description": "Application Not Reinstated by Deadline"
    }
  ],
  "examination_requested_date": null,
  "fee_history": [
    {
      "anniversary_year": null,
      "due_date": null,
      "fee_type": "Application fee - standard",
      "paid_date": "2017-03-03"
    }
  ],
  "filing_date": "2017-03-03",
  "filing_date_label": "(22) Filed Date",
  "inventors": [
    {
      "country": "United States of America",
      "name": "TED J. FECHSER"
    }
  ],
  "ipc": [
    {
      "code": "A63F 3/00",
      "version": "2006.01"
    }
  ],
  "issued_date": null,
  "kind": "Patent Application",
  "language": "en",
  "language_of_filing": "English",
  "licence_availability": "N/A",
  "observed_at_ms": 1798476718097,
  "open_to_public_inspection_date": "2017-09-04",
  "owners": [
    {
      "country": "United States of America",
      "name": "TED J. FECHSER"
    }
  ],
  "past_owners_on_record": [
    "CLOAK AND LETTER LLC"
  ],
  "patent_number": "2959893",
  "pct": {
    "filing_number": null,
    "international_publication_number": null,
    "is_pct": false,
    "national_entry_date": null
  },
  "pct_publication_date": null,
  "priority_claims": [
    {
      "application_number": "62/303,840",
      "country": "United States of America",
      "date": "2016-03-04"
    }
  ],
  "representative_drawing_url": "https://brevets-patents.ic.gc.ca/opic-cipo/cpd/page/2959893_20170903_page1_scale25_rotate0_objectname%7B8C775640-0009-CA04-B83A-C337794FFBEE%7D.gif",
  "source_url": "https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/patent/2959893/summary.html",
  "status": "Deemed Abandoned and Beyond the Period of Reinstatement",
  "title_en": "WORD-FORMING AND WORD-GUESSING GAME",
  "title_fr": "JEU DE FORMATION DE MOT ET DE DEVINETTE DE MOT"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Current legal state of the patent or application (e.g., 'Deemed Abandoned and Beyond the Period of Reinstatement'). |
| `kind` | Document classification, indicating whether the record is a 'Patent Application' or an issued patent. |
| `current_owners_on_record[]` | List of entities or individuals currently registered as holding title to the patent. |
| `filing_date` | The official date the application was filed in Canada, formatted as YYYY-MM-DD. |
| `ipc[].code` | International Patent Classification (IPC) code assigned to the invention. |
| `priority_claims[].application_number` | Foreign or domestic application number associated with the priority claim. |
| `fee_history[].paid_date` | Date when a specific administrative or maintenance fee was paid, formatted as YYYY-MM-DD. |
| `event_history[].description` | Label describing a recorded administrative event or legal status change. |
| `documents[].viewer_url` | URL to view the specific document filing within the CPD web viewer. |

### Notes

- Accepts a patent number formatted with or without the 'CA' prefix (e.g., '2959893' or 'CA 3110539'), or an equivalent CPD summary URL.
- To discover patent numbers by keyword, applicant, or date ranges, query [brevets-patents-ic-gc-ca/search-patents](search-patents.md).
- Setting 'include_text' to true adds full claims and description text, which increases response payload size substantially.
- Document viewer links are included in the response, but direct PDF file downloads are protected by reCAPTCHA and not provided.
- Data comes from Canadian Patents Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brevets-patents-ic-gc-ca/get-patent.json`](../../../catalog/models/brevets-patents-ic-gc-ca/get-patent.json) · Store page: https://www.sandbase.ai/model/brevets-patents-ic-gc-ca/get-patent
