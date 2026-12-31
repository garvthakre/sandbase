# OpenEdition Journal Directory API: pricing, parameters and code examples

`openedition/list-journals` · data API · OpenEdition · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openedition.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openedition%2Flist-journals#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To browse or search OpenEdition's directory of open-access journals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Flist-journals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Flist-journals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openedition/list-journals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openedition/list-journals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openedition/list-journals", {});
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
	result, err := c.Run(ctx, "openedition/list-journals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openedition/list-journals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Optional case-insensitive keyword filter on journal title or URL.  |

## Details

This API returns a list of open-access academic journals indexed in the OpenEdition Journals directory. Requests can optionally include a text query to filter journals by title or URL, and a numeric limit to restrict the number of returned records.

### Use cases

- Search for open-access journals covering specific subjects or research areas by keyword.
- Retrieve direct publication URLs and catalogue links to build a directory of OpenEdition journals.
- Check whether a specific journal is indexed in the OpenEdition catalogue.
- Collect journal root URLs to prepare targets for bibliographic harvesting or article extraction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openedition/list-journals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `query` | string | No | Optional case-insensitive keyword filter on journal title or URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "catalogue_url": "https://www.openedition.org/journals/51859",
      "journal_url": "https://journals.openedition.org/bellica",
      "title": "Bellica. Guerre, histoire et sociétés"
    }
  ],
  "total_matched": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of journal entries included in the current response. |
| `total_matched` | The total number of journals in the catalogue matching the search criteria. |
| `items[]` | A list containing the journal records matching the request. |
| `items[].catalogue_url` | The URL of the journal's record in the OpenEdition central catalogue. |
| `items[].journal_url` | The homepage URL of the journal website. |
| `items[].title` | The full title of the journal. |

### Notes

- The `query` parameter performs a case-insensitive search across both the journal title and its website URL.
- Use `limit` to specify the maximum number of journal records to return in `items`.
- To search for individual papers published across these journals instead of entire publications, use [openedition/search-publications](search-publications.md).
- Data comes from OpenEdition and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openedition/list-journals.json`](../../../catalog/models/openedition/list-journals.json) · Store page: https://www.sandbase.ai/model/openedition/list-journals
