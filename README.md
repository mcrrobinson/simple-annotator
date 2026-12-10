# simple-annotator

The first iteration of Elegan (earlier working title: "Redesigned Enigma").

It will locate the CSV and SQL files in specified directories and allow you to notate them.

![Jun-06-2025 14-57-35](https://github.com/user-attachments/assets/6c5ba321-7561-48fe-997b-1f9e14e9a0af)

In practice it is a small FastAPI app with a plain JavaScript front end: it
lists the files in a directory, shows the start of a chosen file, and lets you
say how the file should be read (which delimiter, which rows to drop) by
trying it out in the browser.

## How it works

1. The index page lists every file in the `files` directory.
2. Opening a file loads its first 10,000 characters as raw text.
3. Enter a one-character delimiter, leave "CSV File" selected and press
   Update. The text is split into a table; rows whose column count differs
   from the first row are left out (with a warning in the browser console).
4. Click a row to select it, Ctrl+click to toggle rows, Shift+click to select
   a range. Right-click a selected row and choose Delete to remove the
   selection from the table.

| Route | Description |
| --- | --- |
| `GET /` | File list page |
| `GET /{file}/` | Annotation page for one file |
| `GET /api/files` | JSON list of file names in the files directory |
| `GET /api/{file}/content/{buffer}` | 10,000 characters of the file starting at offset `buffer` |
| `POST /api/{file}/metadata/` | Accepts `delimiter`, `ignored_rows`, `column_types`; currently only prints them |

## Requirements

- Python 3 (written against 3.10)
- The packages in `requirements.txt`, plus `jinja2` (needed by the FastAPI
  templates but missing from the file)

## Running

```sh
pip install -r requirements.txt jinja2
python main.py
```

Then open http://127.0.0.1:8000. The server runs with auto-reload and creates
the `files` directory if it does not exist. Put the files you want to look at
in there; `files/template.csv` (100,000 rows of generated names and IP
addresses) is included as sample data.

The directories are set in `env.py`:

| Name | Default | Meaning |
| --- | --- | --- |
| `FILE_DIR` | `./files` | Where the files to annotate are read from |
| `TEMPLATES_DIR` | `./templates` | HTML templates |
| `STATIC_DIR` | `./static` | CSS and JavaScript |

## Project layout

| Path | Purpose |
| --- | --- |
| `main.py` | FastAPI app and routes |
| `env.py` | Directory settings |
| `templates/index.html`, `templates/file.html` | File list and annotation pages |
| `static/js/` | Requests to the API, session storage wrapper, small helpers |
| `generate_template.py` | Regenerates the sample CSV (needs the `names` package; writes `template.csv` to the current directory) |
| `test.py` | Scratch experiment for spotting rows with an inconsistent column count |

## Status and limitations

This is an early prototype.

- Nothing is saved. Deleting rows only changes the page, and the front end
  never sends the metadata to the API (the delimiter and file type are kept in
  the browser's session storage).
- Only the first 10,000 characters of a file are shown; there is no paging in
  the UI even though the content route takes an offset.
- The "SQL File" option does nothing yet, and column types cannot be set.
- No authentication or input checking; it binds to `127.0.0.1` and is meant
  for local use only.
