# LibriVox audiobooks Project Details API: pricing, parameters and code examples

`librivox/get-audiobook` · data API · LibriVox audiobooks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/librivox-audiobooks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=librivox%2Fget-audiobook#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_audiobooks (or with a known numeric project id) to get chapters, MP3 links and reader ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fget-audiobook#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fget-audiobook#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "librivox/get-audiobook", "id": "47"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('librivox/get-audiobook', {'id': '47'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("librivox/get-audiobook", {
  "id": "47"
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
	result, err := c.Run(ctx, "librivox/get-audiobook", sandbase.Params{
		"id": "47",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/librivox/get-audiobook` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Audiobook (project) id, numeric string such as 47 or 253. Pattern: ^[0-9]{1,9}$.  |

## Details

This endpoint returns detailed metadata and audio links for a single LibriVox audiobook project. It requires a numeric project ID as input. The response includes catalogue metadata, author and translator details, genres, and a complete list of chapters with direct MP3 URLs, runtimes, and reader IDs.

### Use cases

- Fetch direct MP3 stream URLs and chapter durations to play audiobook sections in an audio player.
- Display detailed book information, descriptions, and narrator credits after finding a book via search.
- Download the entire audiobook as a single compressed archive via the provided zip URL.
- Map reader IDs from individual chapters to query further narrations by the same reader.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/librivox/get-audiobook" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "47"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Audiobook (project) id, numeric string such as 47 or 253. Pattern: ^[0-9]{1,9}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archive_item": "count_monte_cristo_0711_librivox",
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
  "copyright_year": "1844",
  "description": "The Count of Monte Cristo (French: Le Comte de Monte-Cristo) is an adventure novel by Alexandre Dumas, père. It is often considered, along with The Three Mus...",
  "description_html": "<i>The Count of Monte Cristo</i> (French: <i>Le Comte de Monte-Cristo</i>) is an adventure novel by Alexandre Dumas, père. It is often considered, along with...",
  "genres": [
    {
      "id": "20",
      "name": "Literary Fiction"
    }
  ],
  "id": "47",
  "language": "English",
  "num_sections": 128,
  "observed_at_ms": 1798478129927,
  "sections": [
    {
      "file_name": null,
      "id": "121010",
      "language": "English",
      "listen_url": "https://www.archive.org/download/count_monte_cristo_0711_librivox/count_of_monte_cristo_001_dumas_64kb.mp3",
      "playtime_seconds": 1179,
      "readers": [
        {
          "display_name": "Kristin LeMoine",
          "reader_id": "14",
          "url": "https://librivox.org/reader/14"
        }
      ],
      "section_number": 1,
      "title": "Marseilles–The Arrival"
    }
  ],
  "source_url": "https://librivox.org/api/feed/audiobooks/?format=json&id=47&extended=1",
  "title": "Count of Monte Cristo",
  "total_time": "49:43:15",
  "total_time_seconds": 178995,
  "translators": [],
  "url_iarchive": "https://www.archive.org/details/count_monte_cristo_0711_librivox",
  "url_librivox": "https://librivox.org/the-count-of-monte-cristo-by-alexandre-dumas/",
  "url_other": null,
  "url_project": "https://en.wikipedia.org/wiki/Count_of_Monte_Cristo",
  "url_rss": "https://librivox.org/rss/47",
  "url_text_source": "https://www.gutenberg.org/etext/1184",
  "url_zip_file": "https://archive.org/compress/count_monte_cristo_0711_librivox/formats=64KBPS MP3&file=/count_monte_cristo_0711_librivox.zip"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier for the audiobook project as a string. |
| `title` | The full title of the audiobook. |
| `total_time_seconds` | The total runtime across all sections of the audiobook, measured in seconds. |
| `authors[].id` | The unique numeric identifier for the author. |
| `sections[].id` | The unique numeric identifier for an individual chapter or section. |
| `sections[].listen_url` | Direct URL to stream or download the 64 kbps MP3 file for this section from Archive.org. |
| `sections[].playtime_seconds` | The playback duration of the section, in seconds. |
| `sections[].readers[].reader_id` | The unique numeric identifier for the volunteer reader narrating the section. |
| `url_zip_file` | Direct URL to download all MP3 sections in a single zip archive. |

### Notes

- The `id` parameter must be a numeric string containing 1 to 9 digits (e.g., "47").
- Audiobook IDs can be obtained using [librivox/search-audiobooks](search-audiobooks.md) or [librivox/advanced-search](advanced-search.md).
- Sections are returned in numerical order, and reader lists for collaborative projects will vary between sections.
- Data comes from LibriVox audiobooks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/librivox/get-audiobook.json`](../../../catalog/models/librivox/get-audiobook.json) · Store page: https://www.sandbase.ai/model/librivox/get-audiobook
