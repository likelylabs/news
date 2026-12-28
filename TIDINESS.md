# TIDINESS.md — keeping the news repo clean

The repo has to stay tidy on its own, because it's written by an automation
several times a day, forever. These are the rules that keep it from turning
into a junk drawer. The automation follows them; the GitHub Action enforces
the structural ones.

## Layout & naming

```
articles/<YYYY-MM-DD>/<id>.json     one article, both languages
ledger.json                         dedup record (what's been covered)
index.json                          MACHINE-GENERATED manifest the app reads
schema/article.schema.json          the contract every article must match
schema/example-article.json         an illustrative sample (not a live story)
```

- **`id` = `<YYYY-MM-DD>-<slug>`.** Date is the publish date (HKT). Slug is
  lowercase, hyphenated, descriptive: `2026-07-27-typhoon-signal-8`.
- **Filename equals the id** (`<id>.json`) and lives in the folder for its
  date. The Action rejects any file that breaks this.
- **`id` is unique and permanent.** Never reuse a slug; never rename a file
  after it's published.

## The ledger is the dedup memory — always read it first

- Before writing anything, read `ledger.json`. Every past story is listed
  under `covered` with a `story_key`.
- `story_key` names the **event**, not the headline wording — so the same
  event written two different ways still collides. If a candidate's key is
  already in the ledger, **skip it.**
- **The automation never edits `ledger.json`.** `tools/prune.py` (run by
  the Action on every push) rebuilds it from the article files — each
  article's `story_key`, `id`, `published_at` and `en.headline` become its
  `{ "key", "id", "first_seen", "headline_en" }` entry — and rewrites it in
  the canonical `{"covered": [...]}` form even if it was damaged.
- Old keys age out automatically (14-day retention) — don't prune by hand.

## index.json is generated — never hand-edit it

`index.json` is rebuilt from the article files by `tools/build_index.py`,
run by the GitHub Action on every push. The automation must **not** create
or edit it. Hand-editing it is the one sure way to desync the app from
reality (tenet #5). If it ever looks wrong, re-run the Action — don't patch
the file.

## Articles are permanent; the ledger maintains itself

Article files are **never deleted**. Anything older than the 72h live
window is served human-readably at `/archive/` (rendered at deploy time by
`tools/build_archive.py` — output never committed). `tools/prune.py` (also
run by the Action) rebuilds the ledger from the articles and trims keys
older than **14 days**. Don't
delete articles manually to "clean up", and never delete a live article to
hide a mistake.

## Article content is immutable except for corrections

Once published, an article's `id` and `published_at` never change. To fix a
factual error: edit the same file, correct the fact, set `updated_at` to now
(`+08:00`), and add a final `Correction: …` paragraph to the body. That's
the only reason to change published prose or facts. The index builder may
also normalize display lengths and tag formatting as described below; those
mechanical repairs do not change identity, timestamps, body, or news flags.

## Metadata repair and validation

The index builder drops optional fields set to `null` (`updated_at`, `tags`,
`breaking`, `story_key`; `null` means the same as leaving them out), normalizes ASCII tag spelling (for example `i&t` → `i-t`),
removes duplicate tags in order, and keeps at most six (retaining `lifestyle`
when present). It also trims overlong headlines and deks to their display
caps, and escapes bare ASCII double quotes inside string values (quoted
speech typed as `"` instead of `\"`), which otherwise make the file invalid
JSON, drops a backslash the writer put before a character JSON cannot escape
(`HK\$790` becomes `HK$790`), and adds the missing quotes around a value the writer opened with
`「` instead of `"` (keeping every character of the text). Every repair is printed in the build log and written back to the source
article so article and index agree.

Repairs are applied only to articles that pass validation. Invalid JSON
(including placeholder or empty files), wrong field types, empty tag strings
or non-ASCII tags, unknown categories, invalid dates, missing content and
filename/id mismatches are **quarantined**: the Action leaves that file
untouched and out of `index.json`, publishes every other article, and still
turns the run red with an annotation naming the file — unless a newer push
fixes every quarantined file within 3 minutes (the automation's usual
placeholder-then-fix pattern), in which case that push's build publishes
them and the run passes with a notice. Nothing is hidden or
deleted; the article goes live on the first build after it is fixed. A file holding only `PLACEHOLDER` text (or nothing) is a stub, not an
article: the build skips it with a yellow warning instead of failing. It is
never published and never deleted, and since it never reaches the ledger,
a later run can still cover the story. `--check` still rejects it. If more
than 10 files are bad at once (more likely a code or schema bug than a
writer slip), the build refuses to publish a partial index and changes
nothing.
Use `python3 tools/build_index.py --check` for strict, read-only preflight;
this mode reports repairable metadata too, so writers fix it before pushing.

## Per-run checklist (what a clean run looks like)

1. Read `ledger.json` (and skim `index.json` for what's live).
2. Find genuinely new stories; assign each a `story_key`; drop any already
   in the ledger.
3. Verify facts (see GROK.md §3). Drop anything shaky.
4. Write ≤5 valid article files to `articles/<date>/`.
5. Leave `ledger.json` alone — the Action adds your articles to it.
6. Run `python3 tools/build_index.py --check` if code execution is available;
   otherwise check the fields against the schema. Fix errors before committing.
7. Commit the article files — **not** index.json or ledger.json — as **one commit,
   pushed once**, at the end of the run.
8. Nothing new? Commit nothing. No empty commits, no "no news today" placeholders.

## One commit, one push, per run

The whole run lands together: every article file in a **single commit**, pushed **once**. Never commit article by
article or push after each file.

Each push triggers the index rebuild, so a run that pushes five times starts
five rebuilds racing each other. The Action retries through the race (see
`.github/workflows/build-index.yml`), but not racing is better than
recovering from one.

## Commit convention

- New articles: `news: <n> article(s) — <short topic list>`
  e.g. `news: 2 articles — typhoon signal 8, hang seng close`
  One such commit per run, covering everything that run published.
- Correction: `fix: correction to <id>`
- The Action's own commits: `chore(index): rebuild index + prune [skip ci]`
  (leave these to the bot).

## Size sanity

- ≤ 5 articles per run.
- Headlines ≤ 90 chars; body ≥ 2 paragraphs (aim 3+ for ad placement).
- Plain text only in bodies — no markdown, no HTML, no URLs.
