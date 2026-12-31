# Unpaywall DOI Open Access Status API: pricing, parameters and code examples

`unpaywall/get` · data API · Unpaywall · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unpaywall.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unpaywall%2Fget#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when you have a scholarly DOI and need its open-access status (gold, green, hybrid, bronze, closed), direct PDF URL, repository copies, license, or journal OA flags.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unpaywall%2Fget#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unpaywall%2Fget#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unpaywall/get", "doi": "10.1038/nature12373"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unpaywall/get', {'doi': '10.1038/nature12373'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unpaywall/get", {
  "doi": "10.1038/nature12373"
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
	result, err := c.Run(ctx, "unpaywall/get", sandbase.Params{
		"doi": "10.1038/nature12373",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unpaywall/get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string | yes | DOI of the scholarly work. Accepts bare DOIs (10.1038/nature12373), doi: prefixes, or full https://doi.org/ URLs.  |

## Details

This API retrieves open-access availability, full-text PDF links, and publication metadata for a specified scholarly article. It requires a valid digital object identifier (DOI) supplied as a raw string, with a prefix, or as a full URL.

### Use cases

- Resolving direct, legal PDF download links for academic papers using their DOI.
- Checking whether a journal article is open access and categorizing its status (such as green, gold, or hybrid).
- Discovering institutional repository preprints and mirror locations across archives like PubMed Central and arXiv.
- Extracting standardized article metadata including author lists, affiliations, publication year, and journal ISSNs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unpaywall/get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.1038/nature12373"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | Yes | DOI of the scholarly work. Accepts bare DOIs (10.1038/nature12373), doi: prefixes, or full https://doi.org/ URLs. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    {
      "affiliations": [
        "Department of Physics, Harvard University, Cambridge, Massachusetts 02138, USA"
      ],
      "family": null,
      "given": null,
      "isCorresponding": false,
      "name": "G. Kucsko",
      "orcid": null,
      "position": "first"
    }
  ],
  "bestOaLocation": {
    "hostType": "repository",
    "isBest": true,
    "license": null,
    "oaDate": "2013-07-31",
    "pmhId": "oai:pubmedcentral.nih.gov:4221854",
    "repositoryInstitution": "National Institutes of Health",
    "url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
    "urlForLandingPage": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/",
    "urlForPdf": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
    "version": "acceptedVersion"
  },
  "doi": "10.1038/nature12373",
  "doiUrl": "https://doi.org/10.1038/nature12373",
  "firstOaLocation": {
    "hostType": "repository",
    "isBest": true,
    "license": null,
    "oaDate": "2013-07-31",
    "pmhId": "oai:pubmedcentral.nih.gov:4221854",
    "repositoryInstitution": "National Institutes of Health",
    "url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
    "urlForLandingPage": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/",
    "urlForPdf": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
    "version": "acceptedVersion"
  },
  "genre": "journal-article",
  "hasRepositoryCopy": true,
  "isOa": true,
  "isParatext": false,
  "journalIsInDoaj": false,
  "journalIsOa": false,
  "journalIssnL": "0028-0836",
  "journalIssns": [
    "0028-0836"
  ],
  "journalName": "Nature",
  "oaLocations": [
    {
      "hostType": "repository",
      "isBest": true,
      "license": null,
      "oaDate": "2013-07-31",
      "pmhId": "oai:pubmedcentral.nih.gov:4221854",
      "repositoryInstitution": "National Institutes of Health",
      "url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
      "urlForLandingPage": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/",
      "urlForPdf": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
      "version": "acceptedVersion"
    }
  ],
  "oaStatus": "green",
  "pdfUrl": "https://pmc.ncbi.nlm.nih.gov/articles/PMC4221854/pdf/nihms636072.pdf",
  "publishedDate": "2013-07-31",
  "publisher": "Springer Science and Business Media LLC",
  "title": "Nanometre-scale thermometry in a living cell",
  "updated": "2026-12-18T07:46:20Z",
  "year": 2013
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doi` | The unique digital object identifier assigned to the scholarly work. |
| `isOa` | A boolean indicating whether any legal open-access full-text copy of the publication was found. |
| `oaStatus` | The open-access classification of the work, such as green, gold, hybrid, bronze, or closed. |
| `pdfUrl` | The direct URL to download the best available open-access PDF version of the article. |
| `bestOaLocation.urlForLandingPage` | The webpage URL hosting the best available open-access version of the work. |
| `bestOaLocation.version` | The manuscript version at this location, such as submittedVersion, acceptedVersion, or publishedVersion. |
| `oaLocations[].repositoryInstitution` | The name of the institution or service hosting the open-access repository copy. |
| `authors[].affiliations[]` | Institutional affiliation text for the author as reported in the publication. |
| `journalIsInDoaj` | A boolean indicating whether the publishing journal is indexed in the Directory of Open Access Journals. |
| `publishedDate` | The original publication date of the work in YYYY-MM-DD format. |

### Notes

- The 'doi' parameter accepts raw identifiers (e.g., '10.1038/nature12373'), values prefixed with 'doi:', or complete 'https://doi.org/' URLs.
- Fields such as 'bestOaLocation', 'pdfUrl', and individual location properties may return null if no legal open-access copy is available.
- The 'oaLocations' array contains all discovered open-access hosts, while 'bestOaLocation' represents the highest-priority source according to publisher preference and version completeness.
- Data comes from Unpaywall and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unpaywall/get.json`](../../../catalog/models/unpaywall/get.json) · Store page: https://www.sandbase.ai/model/unpaywall/get
