
Action items
============

Start here — after v0.0.55
--------------------------

**Issue #104 is DONE, all of it, and closes with v0.0.55.** v0.0.54 shipped
the harvest half (`reviewers`/`reviewer_names` on every request, DR-0025).
This release ships both the reviewer-column UI half (DR-0026) and the
follow-up cycle answering the issue's three remaining comments (DR-0027).

*Reviewer column (DR-0026):* `cold_api.yaml` gains `review_queue_by_reviewer`,
a paired `by_reviewer` (all-records), and `get_all_reviewer_usernames` for
autocomplete; `rdm_review_queue.ts` gains a `Reviewer` column (table + CSV)
and matching search-dropdown options, backed by a new `reviewer_usernames`
harvest field (a JSON array alongside the existing `reviewer_names` string).
That field required a second full re-harvest to backfill, already run in
production. Two real bugs were found and fixed building
`get_all_reviewer_usernames` — both in how SQLite's `json_each` interacts
with `datasetd`'s response encoding, neither in the query logic — see `cold`
observations 424–425 before writing any future `cold_api.yaml` query that
sources from `json_each`. Manual testing before release also caught two
gaps: `run_authors_review_queue_csv.bash` and its all-records sibling
`run_authors_records_csv.bash` are separate report scripts reading
`rdm_requests.ds` directly via `dsquery`, each needing `reviewer_names`
added by hand; and `deno task build` does not rebuild `htdocs/modules/*.js`
(that's `deno task htdocs`) — see `docs/release_process.md`'s Traps section
and observation 426.

*Search & sort UX (DR-0027):* title/publisher search is answered by
wrapping every results table in `<sortable-table>` — a Web Component built
and tested in an earlier cycle, never wired into any page until now —
rather than adding dedicated search queries. Fed by a new
`review_queue_browse` query, scoped to the review queue only, not "All
Records" (111K+ rows, too large a payload to load client-side for a title
filter). The live queue is split into its own page: `rdm_review_queue.html`
keeps its name and becomes review-queue-scope only (plus the browse-all
entry); a new `rdm_records.html` takes over the old "All Records" search
group. No default multi-column sort was added — click-to-sort is enough
given the SQL's own ordering. **No pagination anywhere `<sortable-table>`
is used, an explicit decision, not an oversight** — RSDOIEL protested on
engineering grounds and was overruled: Tom Morrell and the librarians who
use this tool were consulted and chose to accept loading everything up
front. Do not add pagination speculatively without a new issue asking for
it; see DR-0027. Manual testing also caught the `deno.lock` oscillation
problem (fixed — see below) and prompted several dashboard polish items:
the redundant "browse all" link removed now that it's a dropdown option
too, the review-queue link relabeled "Search RDM Queue" and moved ahead of
"Search RDM Records," and the Tools section split into two `<ul>` groups.

**`deno.lock` no longer oscillates.** All 16 `htdocs` bundle tasks now pass
`--lock=htdocs.lock`, a separate lock file, instead of rewriting the main
`deno.lock` down to just their own graph on every run. Verified against
every individual bundle task and the full `deno task htdocs` sweep.

**Issue #112 (A11y: wrong `<title>` on every htdocs page) fixed in v0.0.55.**
`build.ts` hard-coded `page_title: "COLD Public API"` for all seven
generated pages, discarding each page's own front-matter `title:` — a WCAG
2.4.2 Page Titled defect. Now reads `attrs.title`. Found while triaging open
issues for this release, not part of #104.

**Issue #113 (`codemeta.json` still listing CMTools as a requirement)
already fixed, closed via v0.0.55's release comment.** Commit `a815d41`
(2026-09-24, predates this cycle) had already moved it to
`softwareSuggestions`; the issue was just never closed. No code change
needed — found while triaging open issues for this release.

**Issue #105 shipped in v0.0.53 and is deployed.** The technical reports
report is live in production, registered and verified end to end through the
reports UI. Key record is **DR-0022** — never filter `is_latest`.

**Issue #109 shipped in v0.0.52 and is deployed.** Production has run the
harvest pair against `rdm_requests.ds` since that release.

### Not done, and it is the first thing

- [ ] **Nothing watches whether a harvest succeeded.** Both RDM cron lines end
      `>/dev/null 2>&1`, and on 2026-09-18 that hid an **8-day total outage**:
      the caltechauthors-v13 cutover changed the load balancer's SSH host keys,
      every 15-minute harvest died at `REMOTE HOST IDENTIFICATION HAS CHANGED`,
      and the review queue UI plus every RDM-derived report served 2026-09-10
      data for eight days. Fixed, but only because someone happened to look at
      a timestamp. `rdm_requests_lastmod.txt` holds a UTC timestamp written
      only on success, so "older than an hour during working hours" is a
      cheap alarm. The same shape applies to the CaltechTHESIS pair on the
      same crontab. Now tracked as **issue #111**, scoped wider than a cron
      check: a general alerting facility surfaced in COLD itself, displayed in
      the UI and possibly emailed. See `cold` observations 370 and 371.
- [x] ~~Deploy v0.0.53~~ — released and deployed 2026-09-18, technical reports
      report live in production.

### Proposed: missing person identifier report (filed 2026-10-21)

- [ ] **A report to find person entries missing a clpid or ORCID**, for record
      cleanup and normalization of identifiers by person. Inputs: name (a
      regular expression), clpid, ORCID, plus a creators/contributors/both
      option. Returns `rdmid`, `title`, `name`, `clpid`, `orcid` (and a `role`
      column) for entries where any supplied value matches. Prompted by the
      manual three-search comparison for Greene, Thomas P on Search RDM Records.
      **Nothing is agreed.** Feature request:
      `agents/projects/cold/feature_requests/missing-person-identifier-report.md`.
      Start by checking one harvested `rdm_requests` record for a `contributors`
      key — if it is absent, the report needs a harvest change first. Then
      decide the data source (harvest vs live API), the regular expression
      dialect (SQLite has no `REGEXP`), and form vs generated CSV report. The
      design brief comes next, on your go-ahead.

### Issue #105 follow-ups

- [x] ~~Settle the definition with Phil~~ — shipped on DR-0011's reading, the
      union of the four custom series fields with the technical report resource
      type, which measures 19,431. Phil's literal "or groups field" wording
      would be 51,450 rows and was **not** adopted; if he wants that, it is a
      change request, not a bug. See observation 300.
- [x] ~~Tony has still never confirmed which groups his variant covers~~ —
      moot. **Issue #110 was cancelled on 2026-09-21**, the day it was
      designed: the technical reports report already answers the need, read
      into a spreadsheet and pivoted by group. No code was written and the one
      `cold_api.yaml` change was reverted. See **DR-0024** (which supersedes
      DR-0023) and `cold` observation 381; the feature request, design brief
      and implementation plan are kept under `agents/projects/cold/` as the
      record of what was designed.
- [ ] **`generate_country_collaboration_rpt.ts:147` conflates a failed query
      with an empty one** (`return results ?? []`), the defect the technical
      reports report deliberately avoids. Filed upstream as `dataset` and
      `ts_dataset` TODO items; the local fix is independent of those.

### Found while designing #110 — outlived it, each wants its own record

- [ ] **The middleware never enforces an input's `required` flag.**
      `Inputs.required` is declared in `cold_reports.ts` and read from
      `cold_reports.yaml`, but nothing checks it before the command runs, so
      the runner's shell guard is load-bearing rather than belt-and-braces.
      That contradicts DR-0002's "every layer re-validates". Affects all four
      existing mediated reports.
- [ ] **`generate_collaborator_rpt` and `publications_by_person_identifiers`
      ship in no release tarball.** Both are built into `bin/` by
      `deno task build` but appear in none of the six `release_*` tasks in
      `deno.json` (verified 2026-09-21). Registering a report in `build` is
      not the same as shipping it. Note also that the `Makefile`'s `PROGRAMS`
      variable is declared and never referenced anywhere in the file.
- [ ] **The report queue table shows only `report_name`**, so two runs of the
      same parameterized report for different inputs are indistinguishable in
      the list — only the link filename tells them apart. Gets worse with a
      fifth mediated report people will run repeatedly.

### Carried over

- [ ] **No measured baseline for the pre-restructure full harvest.** 26m27s may
      or may not be a regression; timing `38ba5b9`'s version once settles it
      (DR-0019).
- [x] ~~`deno.lock` oscillates between three sizes~~ — **fixed 2026-09-25.**
      All 16 `deno bundle --config tsconfig.json` tasks in `deno.json` now
      also pass `--lock=htdocs.lock`, so they read/write a separate lock
      file instead of rewriting the main `deno.lock` down to just their own
      (all locally-only, no external-dependency) graph. Verified: running
      every bundle task individually and via `deno task htdocs` (all 16 at
      once) leaves the main `deno.lock` with zero diff. `htdocs.lock` itself
      never actually materializes under normal operation, since none of the
      16 browser-side entry points currently import anything external
      (jsr:/npm:) — harmless; it'll appear the day one of them does. No more
      "check `git diff deno.lock` before committing a release" step needed
      in `docs/release_process.md`'s Traps section, though that note stays
      as history of why the discipline existed.
- [ ] 82 unused local variables reported by `deno lint`, and 50 of 62 root
      modules are absent from the `check` task — most are covered transitively,
      but an entrypoint nothing imports is invisible, which is how `bundle.ts`
      stayed broken.

### Duplicate record report — new, requested 2026-09-16

- [ ] **Add a duplicate record report for CaltechAUTHORS**, so the RDM-side
      de-duplication campaign has a progress measure. Asked for after
      diagnosing feeds issue #146, where deleted-but-still-harvested duplicates
      were surfacing on people pages
      (`feeds.library.caltech.edu/people/Katz-J-N`). Full diagnosis:
      `agents/projects/feeds_v1.6/design/duplicate-citations-from-deleted-rdm-records.md`.

      **Do not key this on DOI.** Measured against the 2026-09-16 production
      snapshot: among 110,324 live latest-version records there are **zero**
      duplicate `pids.doi` values — RDM enforces DOI uniqueness, so DOI can
      never find a duplicate pair. Worse, a DOI-based report run against
      *feeds* data is actively misleading: `rdm2eprint` flattens
      `metadata.related_identifiers` into the record's own `doi` field, so
      nine distinct Gradinaru-V conference abstracts all carry the containing
      supplement's DOI `10.1016/j.ymthe.2020.04.019` and read as a 9-way
      duplicate. Title plus a shared creator is the workable signal.

      Measured baseline to track against, from
      `rdm_records_metadata` joined to `rdm_versions_state` on
      `latest_id`, `deletion_status = 'P'`, title normalised to
      `[^a-z0-9]+ -> ' '` and restricted to titles over three words (which
      drops "Editorial", "Preface", "Introduction"):

      | measure | groups | surplus records |
      |---|---|---|
      | shared normalised title | 2,485 | 2,668 |
      | shared title **and** shared first creator | 2,140 | 2,273 |

      A falling surplus count is the progress signal. For reference, 50
      records currently carry `deletion_status <> 'P'`, up from 11 on
      2026-07-24 — the campaign so far.

- [ ] Decide the report's source. The RDM Postgres snapshot is already
      restored nightly on `datawork.library.caltech.edu`, which makes this one
      query rather than ~110k API calls; but COLD's existing reports go through
      `caltechauthors_api.ts`. Snapshot access is a new dependency shape for
      COLD and wants a decision, not a default.
- [ ] Expect false positives and design for triage rather than a bare count:
      errata, multi-part papers with a shared stem title, and conference
      abstracts reusing a title all collide. The report should be a worklist
      Tom and Tommy can act on — record ids, titles, creators, resource types,
      created dates, and whether either member already has a DOI — not a
      single number.

bug
---

- CaltechAUTHORS API pagination (see `caltechauthors_api_pagination.md`, now in `agents/projects/cold/design/`) -- RESOLVED 2026-08-24, confirmed fixed on a local dev run of the original problem report, released as v0.0.51
  - [x] `run_publications_by_person_identifiers` silently truncates at 1000 records (Goddard-W-A-III has 1542 matching records; ~542 missing from report output)
  - [x] Add shared `caltechauthors_api.ts` with `fetchAllRecords()` (pagination via `links.next` + generalized 429 retry/backoff)
  - [x] Update `publications_by_person_identifiers.ts` to use `fetchAllRecords()`
  - [x] Update `generate_collaborator_rpt.ts` to use `fetchAllRecords()`
  - [x] Update `generate_collaborator_affiliations_rpt.ts` to use `fetchAllRecords()`
  - [x] Update `generate_country_collaboration_rpt.ts`'s `fetchRecordsForBatch` to use `fetchAllRecords()` per batch

next
----

- [ ] Move to datasetd's strict status codes in the next release (dataset v2.5.2 and ts_dataset v2.5.2 are released;
  dataset DR-0001, ts_dataset DR-0001, workspace DR-0020). Nothing changes until both settings are turned on:
  COLD imports `../ts_dataset/mod.ts` and already runs ts_dataset 2.5.2 with `strictStatus` off.
  - [ ] Audit the call sites first (about 40 `ds.read/create/update/delete/query`). With strict on, `read()` of a
    missing key is `undefined`, not `{}`; code that reads `{}` as "no such object" must change. A repeated
    `create()` is a `DatasetError` (conflict), not a silent overwrite; an `update()` or `delete()` of a missing key is
    a `DatasetError` (not_found), not `true`. Failures throw instead of returning `false`, `[]` or `undefined`.
  - [ ] The vocabulary generators (`group_vocabulary.ts`, `people_vocabulary.ts`, `thesis_option_vocabulary.ts`,
    `journal_vocabulary.ts`) check for `undefined` and then print an empty vocabulary and exit 0. With strict they
    fail loudly, which is what is wanted: check each caller's handling and the exit code (DR-0014: not_found 1,
    unavailable 69, invalid 65 or 2). Also `generate_country_collaboration_rpt.ts` (`results ?? []`),
    `cold_reports.ts`, `journals.ts`, `subjects.ts`, `groups.ts`, `funders.ts` and `utils.ts`.
    `generate_technical_reports_rpt.ts` already tells the cases apart, on purpose.
  - [ ] Set `strict_status: true` in `cold_api.yaml` (the datasetd settings; `cold_reports.yaml` is not one) and pass
    `{ strictStatus: true }` wherever a `Dataset` is built. Call `await ds.checkStrict()` once at start up: a strict
    client against a datasetd that is not strict reads a missing key as `{}` and misleads.
  - [ ] Test against a datasetd 2.5.2 with strict on, in `deno task test` and by hand on the dev host.

- No binary releases of cold, starting with v0.2.1 (RSDOIEL, 2026-11-12)
  - Why: v0.2.0's five zips came to 2.3 GB (418 to 494 MB each: every Deno binary embeds the runtime, and a zip holds 14 of them) and the upload took over fifteen minutes. A deployment is a clone plus `deno task build` on the host (`docs/deployment.md`), so the zips are not what a deployment uses.
  - A release from v0.2.1 is the tag, the release notes from `codemeta.json`, and the source. Nothing below is done yet; decide each as the release process is reworked.
  - [ ] `Makefile`: `release` drops the `dist/*` platform targets; `release-check` keeps the version, hash, installer and man-page checks and loses the zip checks (`RELEASE_PLATFORMS`, `RELEASE_PROGRAMS`); decide whether `distribute_docs` and `man` stay
  - [ ] `deno.json`: the six `release_*` tasks go, and so does the test in `people_sync_test.ts` that checks them (it guards the macOS x86_64 task that shipped `bin/cold_api_tests` from v0.1.0)
  - [ ] `release.bash`: it requires `dist/*.zip`, writes their checksums and uploads them; a source-only release is `gh release create` with the notes, or a tag alone (decide which)
  - [ ] Remove `installer.sh` and `installer.ps1` for v0.2.1 (RSDOIEL, 2026-11-12: they install a release zip, so they have no purpose without one). That takes with it the two `installer.*` rules and their `build` prerequisites in the `Makefile`, `codemeta-bash-installer.tmpl` and `codemeta-ps1-installer.tmpl`, the two installer checks in `release-check`, and `installer.sh installer.ps1` in `release.bash`'s `PREP_FILES`
  - [ ] `INSTALL.md`: drop the "experimental installer.sh" paragraph and both one-liners (`curl .../installer.sh | sh`, `irm .../installer.ps1 | iex`) and describe the one way to install: clone, `deno task setup` (new deployment), `deno task build`, then the steps in `docs/deployment.md`
  - [ ] `README.md`: remove the **Download** link (`releases/latest`) and any other mention of installing from the zip files; point at `INSTALL.md` instead. A grep for zip, installer, download and binary finds only `INSTALL.md` lines 21 to 32 and this README line; also read the README's release-notes sections
  - [ ] `codemeta.json` `downloadUrl` points at `releases/latest`: point it at the repository (the source is what a release is now)
  - [ ] `docs/release_process.md` and `docs/deployment.md` (it says to build from a clone; say that is the only way)
  - [ ] Deployments still need the binaries: `deno task build` on each host stays, and `bin/people_sync` must be rebuilt after a pull (`run_people_sync.bash` prefers it)
  - irdmtools is not affected: its Go zips are a few MB and stay
- Drop the undocumented `all=1` query param on CaltechAUTHORS API calls -- RESOLVED 2026-08-25, see `decisions/0007-drop-the-undocumented-all-1-query-parameter-from.md` (DR-0007). Confirmed against the live API rather than inferred: `all=1` returns identical totals and identical record ids to both the baseline and an invented parameter, while `allversions=1` does change the result -- so it is unrecognized and silently ignored. Each site now has a regression test asserting the parameter's absence, since removing a no-op has no observable runtime effect to confirm.
  - [x] `publications_by_person_identifiers.ts` (`buildRecordsQueryUrl`)
  - [x] `generate_collaborator_rpt.ts` (`buildRecordsQueryUrl`)
  - [x] `generate_collaborator_affiliations_rpt.ts` (`buildRecordsQueryUrl`)
  - [x] `generate_country_collaboration_rpt.ts` -- URL construction extracted from `fetchRecordsForBatch` into a new exported `buildBatchQueryUrl()` so it could be tested at all; new `generate_country_collaboration_rpt_test.ts` gives it its first coverage (4 tests)
- Issue #106
  - [x] Issue #106 fixes committed, test fixes and then release
  - [x] Update production cold to include bug fixes and issue #106 improvements in v0.0.50 release
- Search CaltechTHESIS form
  - [x] On Thesis search fix ORCID to search all orcid fields not just authors's orcid
  - [x] Only Item status should have pre-checked boxes (Live Archive, Under Review)
- Re-assign clpid for CaltechPEOPLE form
  - [x] Add an "internal notes" box to the form.
    - The internal notes field's content should be populated by the existing record's internal notes (so we don't loose the cummulative notes)
- In the Search RDM Records tool
  - [ ] Add a "reviewer" column to the exported CSV generated from the Download button
- `people.csv` / `groups.csv` downloads are stale (found 2026-10-28, feeds_v1.6)
  - **Symptom:** `htdocs/rpt/people.csv` on apps was last written
    2026-08-11 (owned by root, written by the `cold_reports` runner), so
    https://feeds.library.caltech.edu/people/people.csv carried 9,184 rows
    while `people.ds` held 9,232. `htdocs/rpt/groups.csv` does not exist.
  - **Cause:** two writers, one reader. Cron (`rpt_people_csv.bash`,
    `rpt_groups_csv.bash`, 6x/day, as rsdoiel) rebuilds
    `/Sites/cold/people.csv` and `/Sites/cold/groups.csv`, which nothing
    serves. The runner's `run_people_csv` report is the one that writes
    `htdocs/rpt/people.csv`, and it only runs when something asks for it.
    Why it stopped refreshing around 2026-08-11 is NOT yet known.
  - **Stopgap (done in feeds_v1.6):** `fetch_people_and_groups.bash` now
    copies the cron-built files from `/Sites/cold/`.
  - [ ] Find out why `rpt/people.csv` stopped refreshing (check what
        changed in cold around 2026-08-11) and why `rpt/groups.csv` is gone
  - [ ] Pick ONE writer for each file. Prefer the runner (cold_reports) on
        a schedule, with the cron script retired, so the public download
        and feeds read the same artifact; or have cron publish into
        `htdocs/rpt/`
  - [ ] Add a freshness alert (`check_alerts.bash` / cold#111 facility) when
        `htdocs/rpt/people.csv` is older than a day
  - [ ] Make `fetch_people_and_groups.bash` fail loudly: it logs "failed to
        copy" and carries on, which hid this for months. Also consider a
        sanity check that max `updated` is recent
  - [ ] Once fixed, point feeds back at the single official path

Someday, maybe
--------------

- [ ] Funders Report
- [ ] UI Widgets to manage objects in list
  - [ ] Person and Organization widget
  - [ ] Group widget
  - [ ] Funder widget
  - [ ] Vocabulary widgets
- [ ] Implement a CL-v2.js with support for feeds, cold and RDM dataset sources

## GitHub

- [ ] issue #118 delete [email protected] from the email field
      Just look at existing records, it is safe to delete this since it doesn't validate anyway.

      This has already been fixed for new records, we just need to do data cleanup.
- [ ] issue #119 alt_name bugs
      Here's a report from Kathy,

      ```

      Godwin, Holly – alt_name is Godwin-Patrick

      Asimaki, Domniki – alt_name is Assimaki-Dominic


      I discovered that if I wrote the alt_name as “Godwin, Patrick” and saved the record, the record came back with two boxes in the alt_name field, with Godwin in the left box, and Patrick in the second one. Ditto for the Asimaki one.

      But if I make it “Godwin-Patrick” or Godwin_Patrick, it’s fine and doesn’t make an extra box. Ditto for Asimaki.  I decide to use the hyphenate version rather than the underscored one for ease of entry. Let me know if it makes a difference.

       ```
- [ ] issue #120 Need to check the directory look up browser side pull to make sure it is working
      Kathy reports a problem with importing name information via the browser side directory integration.

      ```

      I’m updating Alessandro Maggi’s record in COLD, and I could not import metadata from the Caltech directory to fil in blank fields. I don’t know if this is a one-off, or if something got switched off when you did the COLD updates.

      ```
- [ ] issue #121 We should have reports on broken links
      Broken resolver links
      Broken DOIs
      Broken URLs
- [ ] issue #123 People: one isni value is truncated and has trailing spaces
      One CaltechPEOPLE record has an `isni` value that is not a valid ISNI: it holds eight digits (`3626 6637`) followed by two trailing spaces. A valid ISNI is 16 characters (15 digits and a check digit, which can be `X`), usually written in four groups of four.

          **How it was found.** The people sync matcher for #122 validates identifiers before it matches or writes anything (DR-0030, outcome `warning`). It reports this value as `malformed_identifier` and never sends it to RDM. RDM's own validator (`idutils` 1.5.1 on the CaltechAUTHORS test instance) also rejects it. It is the only rejection among the 207 ISNIs in `people.jsonl` of 2026-11-10; all 970 ORCIDs pass.

          **Finding the record.** In `people.jsonl`, the person whose `isni` is `3626 6637` once trimmed (or any `isni` that does not match `^\d{4} ?\d{4} ?\d{4} ?\d{3}[\dX]$` after trimming).

          **What to do.** Someone who can check the person's real ISNI should correct it, or clear the field if it is not known. Until then the sync just keeps reporting the warning; nothing is wrongly written.

          **Possible follow-up (separate decision).** The people editor could trim whitespace and check the shape of `orcid` and `isni` on save, so a truncated value cannot be stored again.

      Refs #122.
