# CATA-PlugNPlay

Public progress page for the CATA Post-Secondary Curriculum Committee's **Plug and Play** project: ready-to-use Canvas course shells for the 28 agriculture C-ID courses.

- **Live page:** https://faraosolutionsllc.github.io/CATA-PlugNPlay/
- **Project folder (view only):** https://drive.google.com/drive/folders/1MPdTYqJgdbp0SgXQLgEIBtye_3HT7uE4

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and a small script. No build step. |
| `data/progress.json` | The only file that changes when progress is updated. |
| `README.md` | This file. |

## Updating progress

1. Edit status, lead and email in the private Plug and Play Tracker.
2. Press **Export progress.json for GitHub**. Private notes are never exported.
3. On GitHub, open `data/`, choose **Add file > Upload files**, drop in `progress.json`, and commit to `main`.
4. The page republishes in a minute or two.

## Data format

Each entry in `items`:

| Field | Values |
| --- | --- |
| `code`, `title` | Course code and title |
| `area` | `DOC`, `AB`, `AS`, `PS`, `EH`, `MA` |
| `kind` | `course` or `document` |
| `status` | `Not started`, `Collecting materials`, `Building shell`, `In review`, `Complete` |
| `lead`, `email` | May be empty. An empty lead shows "Open, volunteers welcome". |
| `folder` | Drive link (`https://` only) |

## Before publishing a name or email

Everything in `progress.json` is public. Only list a lead's email if that person has agreed to it, and never add private notes, phone numbers or home addresses.

## Preview locally

```
python3 -m http.server
```

Then open http://localhost:8000. Opening `index.html` directly won't load the data.
