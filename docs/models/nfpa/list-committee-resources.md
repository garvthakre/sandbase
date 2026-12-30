# NFPA List Committee Resources API: pricing, parameters and code examples

`nfpa/list-committee-resources` · data API · NFPA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfpa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfpa%2Flist-committee-resources#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding NFPA technical committee application workflows, Standards Council award nominations, and committee governance resources.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfpa%2Flist-committee-resources#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfpa%2Flist-committee-resources#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfpa/list-committee-resources"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfpa/list-committee-resources', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfpa/list-committee-resources", {});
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
	result, err := c.Run(ctx, "nfpa/list-committee-resources", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfpa/list-committee-resources` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of committee sections to return (default 20).  |
| `query` | string |  | Optional case-insensitive substring filter on section heading or body text.  |

## Details

This API retrieves technical committee sections, governance guidance, and related resource links from the NFPA Technical Committees webpage. It accepts an optional search query to filter by content and an optional limit parameter to cap the number of returned sections.

### Use cases

- Locate email contact endpoints and web links for NFPA technical committee administrators.
- Check guidelines and application workflows for joining an NFPA technical committee.
- Find nomination criteria and links for Standards Council committee service awards.
- Search committee governance information for specific keywords using text filters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfpa/list-committee-resources" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of committee sections to return (default 20). |
| `query` | string | No | Optional case-insensitive substring filter on section heading or body text. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "heading": "Technical Committees",
      "links": [
        {
          "title": "E-mail NFPA with any questions about Technical Committees",
          "url": "mailto:stds_admin@nfpa.org?subject=Technical%20Committee%20question"
        }
      ],
      "text": "An NFPA Technical Committee (TC) serves as the principal consensus body responsible for the development and revision of an NFPA Standard or Standards emanati..."
    }
  ],
  "returned": 6,
  "total": 6,
  "url": "https://www.nfpa.org/for-professionals/codes-and-standards/standards-development/technical-committees"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of committee information sections parsed from the NFPA technical committees page. |
| `items[].heading` | The title or section header for the committee resource block. |
| `items[].links` | Array of hyperlinks and mailto links associated with the section. |
| `items[].links[].title` | The anchor text or descriptive label for the link. |
| `items[].links[].url` | The target URL or mailto address of the resource link. |
| `items[].text` | Plain text summary or body copy describing the committee topic. |
| `returned` | The number of section items returned in the current response. |
| `total` | The total number of sections available matching the request. |
| `url` | The source webpage URL on nfpa.org from which the data was retrieved. |

### Notes

- The `limit` parameter sets the maximum number of items returned, defaulting to 20 if omitted.
- The `query` parameter performs a case-insensitive substring match against both `heading` and `text` fields.
- The `items[].links` array may be empty if a section contains no hyperlinks.
- To inspect full page content or specific standards referenced in these sections, use [nfpa/get-page](get-page.md) or [nfpa/get-standard](get-standard.md).
- Data comes from NFPA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfpa/list-committee-resources.json`](../../../catalog/models/nfpa/list-committee-resources.json) · Store page: https://www.sandbase.ai/model/nfpa/list-committee-resources
