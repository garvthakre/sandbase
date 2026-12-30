# Justice Laws Website (Canada) Get Provision API: pricing, parameters and code examples

`laws-lois-justice-gc-ca/get-provision` · data API · Justice Laws Website (Canada) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justice-laws-website-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=laws-lois-justice-gc-ca%2Fget-provision#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Quote or check what a federal provision says ('Criminal Code s.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fget-provision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fget-provision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "laws-lois-justice-gc-ca/get-provision", "code": "C-46", "section": "718"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('laws-lois-justice-gc-ca/get-provision', {'code': 'C-46', 'section': '718'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("laws-lois-justice-gc-ca/get-provision", {
  "code": "C-46",
  "section": "718"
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
	result, err := c.Run(ctx, "laws-lois-justice-gc-ca/get-provision", sandbase.Params{
		"code": "C-46",
		"section": "718",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/laws-lois-justice-gc-ca/get-provision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Justice Laws code of the act or regulation, as in its URL or citation: acts 'A-1', 'C-46', 'I-3.3'; regulations 'SOR/86-946' (or 'SOR-86-946'), 'SI/2024-61', 'C.R.C., c. 870'. SOR, SI and C.R.C. codes are regulations;…  |
| `as_of` | string |  | Point-in-time date, YYYY-MM-DD: returns the version of the section in force that day by walking the site's previous-version pages. Omit for the current text. Needs the site: while it answers a bot challenge, as_of…  |
| `section` | string | yes | Section number as printed: '4', '2.1', '83.01'; 's. 4' and 'section 4' are accepted.  |

## Details

This API returns the full text and metadata for a specific section of a Canadian federal act or regulation. It requires the legislation's alphanumeric identifier code and the target section number, with an optional date parameter to retrieve point-in-time historical versions.

### Use cases

- Retrieve the current operative text of a specific federal section, such as Criminal Code s. 718.
- Check historical wording of a provision as it was in force on a specific past date.
- Display legislative metadata, including marginal notes and amendment history citations, in a legal research interface.
- Retrieve direct URLs to the official Justice Laws HTML section page and source XML file.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/laws-lois-justice-gc-ca/get-provision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "C-46", "section": "718"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `as_of` | string | No | Point-in-time date, YYYY-MM-DD: returns the version of the section in force that day by walking the site's previous-version pages. Omit for the current text. Needs the site: while it answers a bot challenge, as_of fails as upstream_blocked because the mirror has no point-in-time text. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `code` | string | Yes | Justice Laws code of the act or regulation, as in its URL or citation: acts 'A-1', 'C-46', 'I-3.3'; regulations 'SOR/86-946' (or 'SOR-86-946'), 'SI/2024-61', 'C.R.C., c. 870'. SOR, SI and C.R.C. codes are regulations; anything else is an act. |
| `section` | string | Yes | Section number as printed: '4', '2.1', '83.01'; 's. 4' and 'section 4' are accepted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "as_of": null,
  "citation": "R.S.C., 1985, c. C-46",
  "code": "C-46",
  "current_to": "2026-07-21",
  "current_url": "https://laws-lois.justice.gc.ca/eng/acts/C-46/section-718.html",
  "document_url": "https://laws-lois.justice.gc.ca/eng/acts/C-46/index.html",
  "history": [
    "R.S., 1985, c. C-46, s. 718"
  ],
  "is_current": true,
  "kind": "act",
  "last_amended": "2026-07-18",
  "marginal_notes": [
    "Purpose"
  ],
  "next_version_url": null,
  "observed_at_ms": 1798442727966,
  "previous_version_url": null,
  "section": "718",
  "source": {
    "commit": "92d590bb7e3933e1189bddd3cf08f30f01555409",
    "commit_date": "2026-12-22T19:06:20Z",
    "kind": "official_mirror",
    "license": "Open Government Licence - Canada",
    "name": "Justice Canada laws-lois-xml (official XML mirror)",
    "url": "https://raw.githubusercontent.com/justicecanada/laws-lois-xml/92d590bb7e3933e1189bddd3cf08f30f01555409/eng/acts/C-46.xml"
  },
  "source_url": "https://raw.githubusercontent.com/justicecanada/laws-lois-xml/92d590bb7e3933e1189bddd3cf08f30f01555409/eng/acts/C-46.xml",
  "text": "Purpose\n718 The fundamental purpose of sentencing is to protect society and to contribute, along with crime prevention initiatives, to respect for the law an...",
  "title": "Criminal Code",
  "version_from": null,
  "version_to": null,
  "xml_url": "https://laws-lois.justice.gc.ca/eng/XML/C-46.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The official Justice Laws identifier for the act or regulation, such as 'C-46'. |
| `section` | The section number requested as a string, such as '718'. |
| `text` | The extracted plain text of the section, including marginal notes, subsection numbers, and paragraph contents. |
| `citation` | The formal statute or regulation citation, such as 'R.S.C., 1985, c. C-46'. |
| `is_current` | A boolean indicating whether the returned text represents the current version in force. |
| `history[]` | A chronological list of statute citations representing legislative amendments affecting this section. |
| `marginal_notes[]` | A list of marginal note headings associated with the provision. |
| `current_to` | The cutoff date in YYYY-MM-DD format up to which the legislation reflects all consolidated amendments. |
| `source.kind` | The type of data source providing the response content, such as 'official_mirror'. |
| `current_url` | The canonical URL for the section's HTML page on the Justice Laws website. |

### Notes

- Legislation codes and section references can be discovered using [laws-lois-justice-gc-ca/search-legislation](search-legislation.md) or [laws-lois-justice-gc-ca/list-legislation](list-legislation.md).
- The optional `as_of` parameter requires an ISO 8601 date string formatted as `YYYY-MM-DD` to navigate past revisions.
- Point-in-time historical lookups via `as_of` require live site traversal and will return an error if point-in-time parsing is unavailable, falling back to current text from the official mirror.
- Data comes from Justice Laws Website (Canada) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/laws-lois-justice-gc-ca/get-provision.json`](../../../catalog/models/laws-lois-justice-gc-ca/get-provision.json) · Store page: https://www.sandbase.ai/model/laws-lois-justice-gc-ca/get-provision
