# books_claude

Turns photos of book covers into a catalog. `book_covers.py` reads cover photos
from a Google Drive folder, finds every book in each photo, looks each one up on the
web, and appends a row to `books_shirky.csv`.

The original request is in [NOTES/prompt.md](NOTES/prompt.md).

## Output

`books_shirky.csv` has one row per book, with these columns:

| Column | Contents |
|---|---|
| `title` | Full title, with subtitle |
| `author` | Authors separated by `; `, editors marked `(ed.)` |
| `isbn` | ISBN-13 of the print edition that best matches the cover; blank if it has none |
| `amazon_link` | Amazon product page (`/dp/…`), or a search link if no page was found |
| `kindle_edition` | `Y` or `N` |
| `chapter_list` | Chapter titles in order, joined with ` \| ` |
| `overview` | A few sentences on the book's subject and argument |

The current file has 76 books. `work/review.csv` has one row per book giving the source
photo, where the ISBN and chapters came from, and anything uncertain: guessed
editions, partial chapter lists, Kindle editions not sold in every country. Check it
before trusting a row.

## How it works

Each stage is cached under `work/`, so an interrupted run picks up where it stopped.

1. **Download**: lists the Drive folder and downloads new photos to `work/images/`,
   through Claude Code's Google Drive connector.
2. **OCR**: Claude reads every book visible in a photo (a photo can show many spines
   or covers), including the binding and any other text on the cover. Cached in `work/ocr/`.
3. **Lookup**: Claude searches the web for the edition, ISBN, table of contents and
   overview, then makes a second pass if the chapter list looks incomplete. It is
   told to list only chapter titles it actually read on a page, never from memory.
   Cached in `work/lookup/`.
4. **Amazon**: fetches the product page for the ISBN (one request every 4 seconds) and
   reads its format list to decide whether a Kindle edition exists. Amazon search
   pages block scripts, so they're not used.
5. **Append**: books already in the CSV, matched by title and author, are skipped.

Claude runs as headless `claude -p` calls on your own Claude login, so no API keys
are needed. The OCR and lookup calls get only web search and fetch, not Drive or
other connectors.

## Running it

Needs Python 3.10+ and a logged-in [Claude Code](https://claude.com/claude-code) CLI
with the Google Drive connector enabled on claude.ai. There are no pip dependencies.

```sh
./book_covers.py                  # process every new photo in the Drive folder
./book_covers.py --photos 1       # only the next unprocessed photo
./book_covers.py --images DIR     # use local photos instead of Drive
./book_covers.py --ocr-only       # list the books seen, without looking them up
./book_covers.py --recheck-amazon # retry rows whose kindle_edition is blank
```

Other options: `--folder` (Drive folder ID or URL), `--csv`, `--work`, `--jobs`
(parallel Claude calls, default 4) and `--model` (default `claude-opus-5-5`).

If Claude reports a plan usage limit, the run stops right away without caching the
failed step. Run it again after the reset.

## Other files

- `work/recheck_chapters.py`: one-off second search for missing or partial chapter
  lists; results in `work/chapter_recheck/` and `work/chapter_recheck*.log`.
- `work/kindle_recheck*.json` and `.log`: results of rechecking Kindle `N` and blank rows.
- `work/run*.log`: logs of the main runs.

## Known gaps

- Two books have no chapter list (*Now I Know Who My Comrades Are* and
  *You Don't Know Me, but…*). Nine more are flagged in `work/review.csv` as possibly partial.
- Editions are inferred from the cover text, so the ISBN may be for a different
  printing than the copy photographed; `work/review.csv` notes the cases.
- Two books are marked Kindle `Y` although Amazon doesn't sell the Kindle edition in
  every country: *The Origins of Virtue* and *Against Method*.
