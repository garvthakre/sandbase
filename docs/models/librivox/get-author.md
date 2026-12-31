# LibriVox audiobooks Author Details API: pricing, parameters and code examples

`librivox/get-author` · data API · LibriVox audiobooks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/librivox-audiobooks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=librivox%2Fget-author#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve an author id seen in a book record or a catalogue /author/{id} link, or find author ids by surname before filtering search_audiobooks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fget-author#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fget-author#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "librivox/get-author", "id": "431"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('librivox/get-author', {'id': '431'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("librivox/get-author", {
  "id": "431"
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
	result, err := c.Run(ctx, "librivox/get-author", sandbase.Params{
		"id": "431",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/librivox/get-author` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Author id, numeric string (e.g. 431). Exactly one of id or last_name. Pattern: ^[0-9]{1,9}$.  |
| `last_name` | string |  | Author last name, matched by the feed (e.g. Dumas). Exactly one of id or last_name.  |

## Details

This API retrieves author records from LibriVox, including names, birth and death years, and catalog profile links. It requires exactly one parameter: either a specific numeric author ID or a surname string. Responses return an array of matching author objects along with count metadata.

### Use cases

- Look up biographical details such as birth and death years using an author ID extracted from an audiobook record.
- Search for author IDs by surname before applying filters in book search queries.
- Retrieve the direct LibriVox web profile URL for an author.
- Disambiguate multiple authors who share the same last name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/librivox/get-author" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "431"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Author id, numeric string (e.g. 431). Exactly one of id or last_name. Pattern: ^[0-9]{1,9}$. |
| `last_name` | string | No | Author last name, matched by the feed (e.g. Dumas). Exactly one of id or last_name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    {
      "dob": "1802",
      "dod": "1870",
      "first_name": "Alexandre",
      "id": "431",
      "last_name": "Dumas",
      "url": "https://librivox.org/author/431"
    }
  ],
  "count": 1,
  "observed_at_ms": 1798478130145,
  "source_url": "https://librivox.org/api/feed/authors/?format=json&id=431"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `authors[]` | List of author records matching the query parameter. |
| `authors[].id` | Unique numeric identifier for the author, represented as a string. |
| `authors[].first_name` | Given name or first name of the author. |
| `authors[].last_name` | Surname or family name of the author. |
| `authors[].dob` | Year of birth as a four-digit string. |
| `authors[].dod` | Year of death as a four-digit string. |
| `authors[].url` | Full URL to the author's public catalog page on LibriVox. |
| `count` | Total number of author records returned in the authors list. |
| `observed_at_ms` | Timestamp marking when the data was retrieved, formatted as milliseconds since Unix epoch. |
| `source_url` | The exact LibriVox API endpoint URL that produced the output. |

### Notes

- Requests must include exactly one of 'id' or 'last_name', not both.
- The 'id' parameter must be a numeric string between 1 and 9 digits.
- Searching by 'last_name' matches all authors sharing that surname and can return multiple items in 'authors'.
- Author IDs retrieved from this endpoint can be used to filter queries in [librivox/search-audiobooks](search-audiobooks.md) or verify details from [librivox/get-audiobook](get-audiobook.md).
- Data comes from LibriVox audiobooks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/librivox/get-author.json`](../../../catalog/models/librivox/get-author.json) · Store page: https://www.sandbase.ai/model/librivox/get-author
