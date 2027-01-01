# ThinkDataStructures Project Board

Numbered tasks for tracking work. Each task has a permanent number; add new tasks at the end. Update status as work progresses.

### Current focus (2027-01-01)

- **Task 1:** Releases — 1.2.0 released 2027-01-01.
- **Task 2:** Code and text fixes from the GitHub issues.

---

## Task 1: Releases (PDF on GitHub and greenteapress.com)

**Status:** Ongoing (added 2026-10-10)

### Released

- **v1.0.0** (tag only) — `1fb58bf`, the source of the PDF built 2017-06-16 (committed an hour after the build).
- **v1.2.0** (2027-01-01, latest): Chapter 14 recommends a local Redis server (RedisToGo shut down), readers set a user agent for Wikipedia, and small corrections (Task 2). 191 pages. Same file on greenteapress.com. The same changes are in the HTML version on greenteapress.com (edited by hand, 2027-01-01). One Chapter 1 sentence still said JDK 7; fixed in the source, for the next release.
- **v1.1.0** (2026-10-10) — `88c1d12`: the 85 printed `thinkdast.com/KEY` links (that domain lapsed and belongs to someone else) are now `greenteapress.com/dast/KEY` with the same keys, so readers of older copies can swap the domain; includes the 2017 1.0.1 edits that were never built; adds `latexonly.tex`/`localdef.sty`. 191 pages (1.0.0: 187; chapter 6 grew a few lines and pushed chapter 7 to the next odd page). Same file on greenteapress.com.
- Redirects: `greenteapress.com/dast/KEY` (76 keys, all tested) plus an older copy at `greenteapress.com/thinkdast/KEY`. Dead targets fixed 2026-10-10: `explorer` → Wayback copy; `myarraylist` → `solutions/src/com/allendowney/thinkdast/MyArrayList.java`; `redissign` → redistogo.com.

### How to release a new version

The pattern (GreenTeaPress `PROJECT_BOARD.md`, Task 7): the GitHub release asset is the canonical, versioned PDF; an identical copy lives on greenteapress.com (the WordPress page links that copy, which opens in the browser); the two must be the same file.

1. **Bump the version** (`\newcommand{\theversion}` in `book/book.tex`) and commit the source changes.
2. **Build** in a clean copy (not in a working tree with stray files): copy `book/`, then `pdflatex book; makeindex book.idx; pdflatex book; pdflatex book`; rename `book.pdf` to `thinkdast.pdf`. `book/latexonly.tex` and `book/localdef.sty` (from the Think Java 2 template) were added in 1.1.0 — before that the book could not be built from this repo
3. **Check the build:** no `^!` errors or "Rerun" warnings in the log; same page count unless content changed; compare the text with the previous PDF and read every difference:
   `diff <(pdftotext OLD.pdf - | tr -s ' \n' ' ') <(pdftotext NEW.pdf - | tr -s ' \n' ' ')` (or line-by-line `pdftotext` + `diff`); render any page that looks suspicious (`pdftoppm -f N -l N -r 60 -png`).
   Links: the book prints `\url{https://greenteapress.com/dast/KEY}`. To add or change one, edit `~/GreenTeaPress/greenteapress/dast/.htaccess` (one `Redirect 302 /dast/KEY TARGET` per key) and deploy it with `scripts/deploy_gtp.sh dast`; check `curl -sI https://greenteapress.com/dast/KEY`. Keys are permanent.
4. **Commit and push** the source (and anything the repo keeps in git); note the full SHA: `git rev-parse HEAD`.
5. **greenteapress.com:** `cp thinkdast.pdf ~/GreenTeaPress/greenteapress/thinkdast/`; in `~/GreenTeaPress`: commit, `scripts/deploy_gtp.sh -n thinkdast/thinkdast.pdf`, then without `-n`; check `curl -s https://greenteapress.com/thinkdast/thinkdast.pdf | cmp - greenteapress/thinkdast/thinkdast.pdf`.
6. **GitHub release:** `gh release create vX.Y.Z ~/GreenTeaPress/greenteapress/thinkdast/thinkdast.pdf -R AllenDowney/ThinkDataStructures --target FULL_SHA --title "Think Data Structures, version X.Y.Z" --notes-file NOTES.md --latest` (`--target` needs the **full** SHA). Verify: `curl -sL https://github.com/AllenDowney/ThinkDataStructures/releases/latest/download/thinkdast.pdf | cmp - ~/GreenTeaPress/greenteapress/thinkdast/thinkdast.pdf`.
7. Record the release here and in GreenTeaPress Task 7. Download counts for release assets are archived weekly by `~/GreenTeaPress/scripts/github_traffic.py`; GTP downloads appear in the weekly log report.

---

## Task 2: Code and text fixes from the GitHub issues

**Status:** In progress (started 2027-01-01)

**Context:** Readers' issues and PRs since 2017; priorities are in GreenTeaPress `plans/github_triage.md`.

- [x] `code/build.xml`: package names (PR #31); Java 8 instead of 7, which JDK 20 and later reject; every target now builds first; removed four targets for classes that don't exist
- [x] Wikipedia returns 403 to programs that don't identify themselves, so the programs that download pages had stopped working. `WikiFetcher.USER_AGENT` is a placeholder where readers put their own contact information (Allen, 2027-01-01)
- [x] `MyArrayList.java` in `code` left out the wrong `add` method; it now matches Exercise 2 (`set`, `indexOf`, `add(index, element)`, `remove`)
- [x] `ListSorter.java` in `code` had the solutions to Exercise 14 and the sections after it
- [x] `code/src/resources`: the saved Wikipedia pages the tests read
- [x] `values()` in the map classes keeps duplicates (PR #8, extended to `MyTreeMap` and `solutions`)
- [x] `JedisMaker` connects to a local server by default, and `redis_url.txt` can omit the password. `.gitignore` now covers `redis_url.txt`, as the book says it does
- [x] Chapter 14 recommends a local Redis server, with Redis Cloud as the alternative (Allen, 2027-01-01). Short links `redis` and `rediscloud` are new; `redistogo` and `redissign` go to the Redis install page
- [x] All tests in `solutions` pass with JDK 21 and a local Redis server
- [x] Released 1.2.0 with the text changes, and closed #38
- [ ] Not tried: connecting to Redis Cloud with Jedis 2.8.0
- [ ] Still open: #17 (wording of `get`), #18 (red-black trees), #40 (Maven), #11 and #13 (production notes from 2017), #28 and #29 (PRs to decline), #44 (empty)
