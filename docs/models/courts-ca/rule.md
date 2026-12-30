# California Courts Rule API: pricing, parameters and code examples

`courts-ca/rule` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Frule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you know the rule number and need the current text of a California Rule of Court (not a statute: the Code of Civil Procedure lives on leginfo.legislature.ca.gov, which this program does not cover).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Frule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Frule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/rule", "rule_number": "3.1345"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/rule', {'rule_number': '3.1345'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/rule", {
  "rule_number": "3.1345"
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
	result, err := c.Run(ctx, "courts-ca/rule", sandbase.Params{
		"rule_number": "3.1345",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/rule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rule_number` | string | yes | Rule number such as `3.1345` or `8.204`. Also accepts `Rule 3.1345`, the page slug `rule3_1345` and a pasted rule URL (https://courts.ca.gov/cms/rules/index/three/rule3_1345 or the legacy…  |

## Details

This API retrieves the full text and metadata of a single California Rule of Court using its rule number. It returns the rule's title, complete text, structured subdivisions, ordered content blocks, amendment history, and links to adjacent rules. Requests require a rule identifier, which can be provided as a rule number, slug, or full canonical URL.

### Use cases

- Displaying up-to-date California procedural court rules within legal research or case management software.
- Verifying motion formatting and discovery requirements directly against the governing Rule of Court.
- Parsing rule subdivisions and numbered paragraphs individually for structured document generation.
- Navigating sequentially through a court title using previous and next rule metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/rule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rule_number": "3.1345"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rule_number` | string | Yes | Rule number such as `3.1345` or `8.204`. Also accepts `Rule 3.1345`, the page slug `rule3_1345` and a pasted rule URL (https://courts.ca.gov/cms/rules/index/three/rule3_1345 or the legacy www.courts.ca.gov/cms/rules/index.cfm?title=three&linkid=rule3_1345). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blocks": [
    {
      "kind": "subdivheading",
      "text": "(a) Separate statement required"
    }
  ],
  "edition": "2026",
  "heading": "Rule 3.1345. Format of discovery motions",
  "history": "Rule 3.1345 amended effective January 1, 2020; adopted as rule 335 effective January 1, 1984; previously amended effective July 1, 1987, January 1, 1992, Jan...",
  "next_rule": {
    "heading": "Rule 3.1346. Service of motion papers on nonparty deponent",
    "rule_number": "3.1346",
    "url": "https://courts.ca.gov/cms/rules/index/three/rule3_1346"
  },
  "observed_at_ms": 1798473694101,
  "previous_rule": {
    "heading": "Rule 3.1342. Motion to dismiss for delay in prosecution",
    "rule_number": "3.1342",
    "url": "https://courts.ca.gov/cms/rules/index/three/rule3_1342"
  },
  "rule_number": "3.1345",
  "subdivisions": [
    {
      "heading": "Separate statement required",
      "history": "(Subd (a) amended effective January 1, 2007; previously amended effective July 1, 1987, January 1, 1992, January 1, 1997, and July 1, 2001.)",
      "label": "(a)",
      "text": "Any motion involving the content of a discovery request or the responses to such a request must be accompanied by a separate statement. The motions that requ..."
    }
  ],
  "text": "(a) Separate statement required\nAny motion involving the content of a discovery request or the responses to such a request must be accompanied by a separate ...",
  "title": "three",
  "title_heading": "Title Three. Civil Rules",
  "url": "https://courts.ca.gov/cms/rules/index/three/rule3_1345"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rule_number` | The normalized identifier for the rule, such as 3.1345. |
| `heading` | The full heading of the rule, including its number and subject matter. |
| `text` | The complete text of the rule formatted as a single string. |
| `history` | The record of adoption dates, amendments, and prior rule number mappings. |
| `blocks[].kind` | The block type identifier, such as subdivheading, subdivtext, or paragraphlist. |
| `blocks[].text` | The textual content contained within the specific block. |
| `subdivisions[].label` | The subdivision identifier label, such as (a) or (b). |
| `subdivisions[].heading` | The title or section heading for the individual subdivision. |
| `next_rule.rule_number` | The rule number of the immediate next rule in the title sequence. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the rule record was checked. |

### Notes

- The rule_number parameter accepts decimal numbers like 3.1345, prefixed strings like Rule 3.1345, slugs like rule3_1345, and complete court rule URLs.
- Coverage spans Titles One through Ten (rules 1.x to 10.x); statutory laws like the California Code of Civil Procedure are not covered.
- Unmatched or non-existent rule numbers return a not_found error.
- To look up rule numbers within a specific title prior to retrieval, query [courts-ca/rules-index](rules-index.md).
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/rule.json`](../../../catalog/models/courts-ca/rule.json) · Store page: https://www.sandbase.ai/model/courts-ca/rule
