# Maintaining the directory

How a change gets from a pull request to the live site, for whoever holds the merge button.

## The automatic review

`.github/workflows/review.yml` reviews each pull request from a contributor. It merges on
its own only when all of these hold; otherwise it comments and @mentions a maintainer:

- the pull request changes exactly one file, `systems/<slug>.yaml`: a new system, or an
  update from that page's confirmed maker (rubric, schema, scripts and workflows never
  merge on their own)
- Claude, reading each linked source (fetched beforehand, with no web or shell of its
  own), finds every grade supported, no wording to fix, nothing that needs a person, and
  nothing that looks like spam
- the check passes

It runs on `pull_request_target`, so it uses main's scripts and only reads the pull
request's files; the job that reads them can comment but not merge, and a second job
merges, then closes the issues the pull request closes ("Closes #N" doesn't when a
workflow's token merges). `AUTO_MERGE` at the top of the workflow turns merging off (it still
comments); it's been on since 2026-10-10. It needs the `CLAUDE_CODE_OAUTH_TOKEN` secret (from `claude setup-token`). To
review one pull request by hand, run the workflow from the Actions tab with its number;
"dry run" puts the review in the run's summary instead of on the pull request.

It relies on three repo settings: `check` is a required status on `main` (the merge waits
for it); Settings → Actions → "Fork pull request workflows from outside collaborators" is
at its least strict, or a first-timer's check waits for a click and nothing merges; and
the `SITE_DEPLOY_HOOK` secret, because a merge it makes doesn't start other workflows, so
it asks the site to rebuild itself.
The `confirmed` mark is still yours: when the review says the author looks like the
maker, add it in your own pull request (step 5 below).

## The intake

`.github/workflows/intake.yml` answers each new issue from someone outside the project
(a maintainer's own issues are left alone). When it asks for a system that isn't listed
yet and links to it, Claude drafts the page and it opens as a pull request:

- `intake-prep.mjs` fetches the issue's links and clones the GitHub repo it links most,
  at its latest release (or its default branch), with symlinks and `.git` removed. A link
  to a system already listed sends the issue to a maintainer as a correction.
- Claude reads them (no web or shell of its own) with the rubric and every listed page,
  and returns the page, or says the issue needs a person.
- `intake-finish.mjs` takes `confirmed` out, sets `checked` to today and runs main's
  check. A page that fails gets one more try with the check's words, then goes to a
  maintainer.
- A second job, which never runs Claude, opens the pull request on `add-<slug>`, starts
  the check and the review on it (a pull request opened with the workflow's token starts
  no workflows by itself), and comments on the issue. Every comment @mentions a
  maintainer.

The review treats it as a new system, so it can merge on its own. When the review asks
only for wording or a lower grade, nobody else is going to push to the bot's branch, so
the review starts the intake again on that pull request: the drafter reads its page and
the review's notes (`scripts/intake-revise.md`), the revised page is pushed to the same
branch, and the check and the review run again. It does this at most twice
(`MAX_REVISIONS` in review.yml); a review that still asks for changes, or one that raises
anything else (a concern, an unread source, a skipped grade), goes to a maintainer. A revision
doesn't count toward the day's drafts (`MAX_DRAFTS_PER_DAY`): each drafted page is revised at
most twice, so the drafts' limit already bounds them. If the drafter raises a
concern, the review isn't started. The pull request is the bot's, so add `confirmed` for
the issue's author yourself, when they're the maker. To run it on an older issue, run the
workflow from the Actions tab with its number; "dry run" puts the draft in the run's
summary, and turning "review" off opens the pull request without the automatic review.

It needs "Allow GitHub Actions to create and approve pull requests" on (Settings →
Actions → General → Workflow permissions), and the same `CLAUDE_CODE_OAUTH_TOKEN`.

## Spending limits

The review and the intake run Claude on `CLAUDE_CODE_OAUTH_TOKEN`, so both are capped
(the numbers are at the top of each workflow):

- **Per run:** `--max-budget-usd` stops a review at $1.50 and a draft at $4 (each try).
  A run stopped this way says it didn't finish and leaves it to a maintainer.
- **Per day:** before Claude starts, `scripts/budget.mjs` counts the last 24 hours: at
  most 20 reviews, and 6 on one pull request; at most 6 drafts, and 2 issues from one
  person. Past a limit, the pull request or issue gets a comment @mentioning a
  maintainer instead. If the count itself fails, nothing is spent.

A maintainer's dispatched runs count toward the limits too. To allow more, raise the
number in the workflow.

## Reviewing a pull request by hand

1. **Let the check run.** Read the diff first: the check runs main's copy of the
   checker, but it's still their change.
2. **Read the check's summary.** "For the reviewer" lists what the pull request touches:
   a new system, more than one system, or the rubric, schema or checker.
3. **Compare each changed grade with its source**, by the bar in `mechanisms.yaml`. Open
   the link. Does it show what the note says? Is the depth what the bar allows? Grade one
   mechanism the same way for every system.
4. **Read the prose** for plain, factual wording: no marketing, no claims about other
   systems.
5. **Decide whether it's from the makers.** The author owns the listed repo, is a public
   member of its organisation, or is a regular contributor to it. If so, add `confirmed` in
   your own pull request right after merging theirs (the check fails a contributor's pull
   request that sets it, even when a maintainer pushed the change):

   ```yaml
   confirmed:
     by: their-github-handle
     on: 2026-10-01
   ```

6. **Merge.** The "Rebuild counterparts.ai" workflow asks the site to rebuild; the page is
   live a minute or two later.

If a grade is higher than its source supports, say so on the pull request and ask for a
better source or a lower grade. Disagreements stay on the pull request, in the open.

## How the site uses this repo

counterparts.ai reads `systems/*.yaml` and `mechanisms.yaml` from `main` each time it
builds. A merge here triggers a build through a deploy hook (the `SITE_DEPLOY_HOOK`
secret). If a build can't read this repo, it fails and the last good version stays live.

## Changing the format

A new field means three edits: `schema/system.schema.json` and `template.yaml` here, and
the site's own types, which decide what a page shows. A field the site doesn't know is
ignored, so add it to the site first.
