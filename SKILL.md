---
name: bridge-skill
description: Use when coordinating or validating a ScanSci PDF, Zotero, and OneFind bridge; especially for paper download checks, local Zotero PDF imports, OneFind Zotero refreshes, retrieval tests after new imports, or avoiding Zotero web API-key failures.
---

# Bridge Skill

## Overview

Bridge downloaded papers into a searchable local knowledge workflow: get a permitted PDF, import it into Zotero through the local Connector API, refresh OneFind's Zotero index, then verify retrieval.

## Core Flow

Use this order:

1. Confirm `scansci-pdf` and `onefind` are available.
2. Do not use retired `other-find`, `zoterofind`, or `zotero_*` MCP tools for this workflow.
3. Open Zotero and verify the local Connector API.
4. Download or locate the PDF with permitted access.
5. Import a Zotero parent item and PDF attachment through `http://127.0.0.1:23119`.
6. Verify Zotero parent and child attachment through the local read API.
7. Refresh OneFind's Zotero source, starting with non-forced refresh.
8. Search OneFind for the title, DOI, or Zotero key.

## Availability Checks

Codex:

```bash
codex mcp list
```

Expected active servers:

- `scansci-pdf`
- `onefind`

Fallback command checks:

```bash
scansci-pdf check
"$HOME/Library/Application Support/OneFind/kb_index.sh" --status
```

## Download Check

For a minimal public test, use an open-access DOI and a bounded output folder:

```bash
mkdir -p work/bridge-test/pdfs
scansci-pdf get 10.1371/journal.pone.0000001 --output work/bridge-test/pdfs
find work/bridge-test/pdfs -name '*.pdf' -exec sh -c 'printf "%s " "$1"; head -c 5 "$1"; printf "\n"' sh {} \;
```

Every candidate PDF used for import should print `%PDF-`. If multiple sources produce identical files, import only one copy.

## Zotero Local Import

Zotero must be open before import:

```bash
open -a Zotero
curl -sS http://127.0.0.1:23119/connector/ping
```

Create a parent item with a unique session and stable in-session item id:

```bash
curl -X POST 'http://127.0.0.1:23119/connector/saveItems' \
  -H 'Content-Type: application/json' \
  --data '{
    "sessionID": "bridge-session-id",
    "uri": "https://doi.org/10.xxxx/example",
    "items": [{
      "id": "bridge-parent-id",
      "itemType": "journalArticle",
      "title": "Paper title",
      "DOI": "10.xxxx/example",
      "url": "https://doi.org/10.xxxx/example",
      "date": "2026",
      "publicationTitle": "Journal",
      "creators": [{"creatorType":"author","firstName":"A.","lastName":"Author"}],
      "tags": [{"tag":"bridge_skill_test"}],
      "attachments": []
    }]
  }'
```

Attach the PDF in the same session:

```bash
PDF_PATH="/absolute/path/paper.pdf"
META='{"id":"bridge-attachment-id","url":"file://'"$PDF_PATH"'","contentType":"application/pdf","parentItemID":"bridge-parent-id","title":"Full Text PDF"}'

curl -X POST 'http://127.0.0.1:23119/connector/saveAttachment?sessionID=bridge-session-id' \
  -H 'Content-Type: application/pdf' \
  -H "X-Metadata: $META" \
  --data-binary "@$PDF_PATH"
```

Both Zotero write calls should return HTTP `201`. If a helper reports `Zotero API key not configured`, keep using the local Connector API instead of asking for a Zotero web API key.

Verify the imported item and attachment:

```bash
curl 'http://127.0.0.1:23119/api/users/0/items?tag=bridge_skill_test&include=data&limit=20'
curl 'http://127.0.0.1:23119/api/users/0/items/ITEMKEY/children?include=data'
```

The child attachment should have `itemType=attachment` and `contentType=application/pdf`.

## OneFind Refresh

Use OneFind MCP when available:

```json
{
  "sources": ["zotero"],
  "force": false
}
```

Use forced refresh only when normal refresh does not surface the new paper, after large batches, or when the user asks for full bridge validation:

```json
{
  "sources": ["zotero"],
  "force": true
}
```

Shell fallback:

```bash
"$HOME/Library/Application Support/OneFind/kb_index.sh" --sources zotero
"$HOME/Library/Application Support/OneFind/kb_index.sh" --force --sources zotero
"$HOME/Library/Application Support/OneFind/kb_index.sh" --status
```

Progress phases such as `doc vectors` or `chunk vectors` mean the rebuild is running, not hanging. For routine checks, prefer `balanced` retrieval. Use `deep` only when the user asks for slower, fuller evidence.

## Retrieval Check

Search for a distinctive title, DOI, or Zotero key:

```bash
"$HOME/Library/Application Support/OneFind/kb_search.sh" zotero "10.xxxx/example Paper title" --profile balanced --limit 10
```

With OneFind MCP, use `target=zotero`, `profile=balanced`, and `limit=5` for a quick validation. A successful bridge test returns the expected title, DOI, or Zotero item key from Zotero metadata or full text.

## Validation Checklist

- `scansci-pdf` and `onefind` are available.
- Retired `other-find`, `zoterofind`, and `zotero_*` tools are not used.
- Zotero Connector ping works before import.
- Imported PDF has a `%PDF-` signature.
- Zotero parent item and PDF attachment return HTTP `201`.
- Zotero child attachment has `contentType=application/pdf`.
- OneFind refresh succeeds and reports Zotero ready or refreshable.
- OneFind retrieval returns the expected title, DOI, or Zotero key.
