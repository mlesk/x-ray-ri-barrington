# Civic X-ray: Barrington, Rhode Island

What is planned in Barrington, who decides it, how they vote and where the money goes, from the public record. The page is `index.html`: one file that needs nothing else.

Written with AI from public records. Not made or checked by the Town of Barrington. Every fact links to its document; open it before you rely on a detail. What is missing is listed on the page's Overview.

## What is here

| Path | What it holds |
| --- | --- |
| `index.html` | The site |
| `data/records/` | The facts behind it, one file per document, each with its source |
| `data/sources.json` | Every document used, with its address |
| `data/town.json` | The headline, findings, known gaps and map |
| `data/editions/` | A snapshot of each edition, used for the "New since" list |

The town's documents are not stored here. Minutes name residents who only spoke at a meeting, so please link to them and don't add them.

## Put it online

Under Settings, Pages, choose "Deploy from a branch", then `main` and `/ (root)`.

## Make the next edition

This was made with the `civic-xray` skill from the `civic-x-ray` repository. With the skill installed, ask Claude for the next edition of this X-ray. By hand, with `X` for `python3 <skill folder>/scripts/xray.py`:

```
X fetch data --missing    # download the documents again, kept out of git
X status data             # the latest document read for each board
X export data .           # check, rebuild index.html
```

`fetch` downloads up to 200 documents at a time, so run it again until it says `0 left`. About 20 documents are scans with no text in them, mostly the 2000 to 2011 town meeting reports. Run those through text recognition (OCR) and save the result as `data/text/<document id>.txt`. Until then `export` stops and lists them.

Map data: OpenStreetMap contributors and Overture Maps Foundation.
