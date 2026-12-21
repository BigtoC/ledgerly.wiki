# OpenWiki publishing pipeline

This wiki is generated, not hand-written. `.github/workflows/openwiki-update.yml`
runs weekly, asks a model to update the OpenWiki source tree, pushes that tree to
the `openwiki-source` branch of the repository's GitHub wiki, and then renders the
tree into flat wiki pages on the wiki's `master` branch. The repository itself
only receives one thing from the pipeline: a pull request against its managed
agent-instruction block.

Three commit paths are involved, and nothing else in the repository is touched:

```mermaid
flowchart LR
    MAIN["main in this repository: the code being documented"] --> WF["openwiki-update.yml on schedule or workflow_dispatch"]
    WF -->|"checks out branch openwiki-source at gitignored openwiki/"| SRC["wiki repo branch openwiki-source: quickstart.md, INSTRUCTIONS.md, section folders, .last-update.json, .page-manifest.json"]
    WF -->|"openwiki code --update, then git push HEAD:openwiki-source"| SRC
    SRC --> CONV["openwiki_to_github_wiki.mjs"]
    CONV -->|"flat page names, rewritten links, repo links pinned per page"| MASTER["wiki repo branch master: Home.md, Architecture-Overview.md, _Sidebar.md, _Footer.md"]
    WF -->|"pull request on branch openwiki/update"| AGENTS["AGENTS.md, plus CLAUDE.md when OpenWiki rewrites it"]
```

The three commit paths one run can write: the updated source tree to the wiki's
`openwiki-source` branch, the rendered pages to the wiki's `master` branch, and
the managed agent-instruction block to a pull request in this repository.

The two wiki branches are a raw tree and a rendered wiki: `openwiki-source` holds
the nested OpenWiki pages with their OKF frontmatter, `master` is the flat branch
GitHub serves as the wiki.

## Where the source lives

`openwiki/` is gitignored (`/openwiki/` at the end of
[`.gitignore`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.gitignore)), because it is a checkout of the wiki
repository's `openwiki-source` branch, not part of this repository. A contributor
works with it as:

```bash
git clone -b openwiki-source https://github.com/BigtoC/ledgerly.wiki.git openwiki
git -C openwiki pull
```

Two files there matter to the machinery:

- `openwiki/INSTRUCTIONS.md` is OpenWiki's brief for this repository: a code wiki,
  and do not read or document `web/` (the Flutter web scaffold; Ledgerly ships on
  Android and iOS only). It is never published to the wiki.
- `openwiki/.last-update.json` records the last run: `command`, `gitHead`,
  `model`, `language` and a `status` of `complete`, `interrupted` or failed.
  `openwiki/.page-manifest.json` records, per page, the `gitHead` that page
  documents, plus its `sourceFingerprint` and `pageVersion`.

There is deliberately no `.openwikiignore`: per
[`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/AGENTS.md), in OpenWiki 0.10.0 any rule there also hides every
commit message from the update planner.

## The `update` job

### Trigger, guard and serialisation

The workflow has one job, `update`. It runs on a `schedule:` of
`"0 22 * * 0"` (Sundays 22:00 UTC) and on `workflow_dispatch`, holds
`contents: write` and `pull-requests: write`, and is gated on
`github.ref == 'refs/heads/main'` — a run from another branch would publish that
branch's unmerged docs. `concurrency: group: openwiki` with
`cancel-in-progress: false` serialises runs without cancelling one in flight.

The repository checkout uses `fetch-depth: 0`. Full history is required so
`openwiki code --update` can diff `HEAD` against the commit it last documented; a
shallow clone hides that commit and the update runs against an empty change
summary.

### The no-new-commits skip

A step with id `due` reads the checked-out source branch and decides whether the
model runs at all:

```bash
last=$(jq -r 'select(.status == "complete") | .gitHead' openwiki/.last-update.json)
if [ "$last" = "$(git rev-parse HEAD)" ]; then
  echo "run=false" >> "$GITHUB_OUTPUT"
else
  echo "run=true" >> "$GITHUB_OUTPUT"
fi
```

Two consequences of the `jq` filter are easy to miss:

- Only a `complete` record counts. A record whose status is `interrupted` or
  failed (the state the current clone is in, with `gitHead`
  `a32e7f4376150b5a9668d1866fba6e28afdd78b8`) yields an empty string, which never
  equals a SHA, so the next run resumes.
- The check is what avoids the churn: OpenWiki skips model work on its own only
  when `HEAD` is the commit it last documented, and even then it rewrites
  `.last-update.json`. Skipping here also skips the `npm install`. A skip emits a
  `::notice title=OpenWiki::No commits since <sha7>; skipping the update.`

### The model run and its settings

With `run=true` the job sets up Node 22, installs
`openwiki@0.10.0 mermaid@11.16.0 jsdom@29.1.1` globally (`mermaid` and `jsdom` are
optional, and add high-fidelity validation of the diagram fences), and runs:

```bash
: "${OPENWIKI_MODEL_ID:?Set the OPENWIKI_MODEL_ID repository variable}"
if [ -n "$OPENWIKI_LANGSMITH_ENDPOINT" ]; then export LANGSMITH_ENDPOINT="$OPENWIKI_LANGSMITH_ENDPOINT"; fi
openwiki code --update --print
```

The `: "${OPENWIKI_MODEL_ID:?...}"` expansion is a hard gate: when the variable is
unset the step fails loudly instead of letting OpenWiki fall back to its own
default model. The step is `continue-on-error: true`, so this failure does not stop
the pipeline (see *Failure handling*). The `export` line is the one setting the
step does not pass as an `env:` entry: `LANGSMITH_ENDPOINT` is exported only when
`OPENWIKI_LANGSMITH_ENDPOINT` is non-empty, because the LangSmith SDK treats an
empty `LANGSMITH_ENDPOINT` as the API URL — leaving it unset means the US
endpoint.

| Setting | Kind | Passed to the CLI as |
| --- | --- | --- |
| **Model and endpoint** | | |
| `OPENWIKI_MODEL_ID` | repository variable | `OPENWIKI_MODEL_ID` |
| `OPENWIKI_OPENAI_COMPATIBLE_BASE_URL` | repository variable | `OPENAI_COMPATIBLE_BASE_URL` |
| `OPENWIKI_OPENAI_COMPATIBLE_API_KEY` | repository secret | `OPENAI_COMPATIBLE_API_KEY` |
| **LangSmith tracing** | | |
| `OPENWIKI_LANGSMITH_API_KEY` | repository secret, optional | `LANGSMITH_API_KEY`, and its presence sets `LANGSMITH_TRACING` |
| `OPENWIKI_LANGSMITH_ENDPOINT` | repository variable, optional | `LANGSMITH_ENDPOINT`, exported only when non-empty |
| `LANGSMITH_PROJECT` | hard-coded literal | `ledgerly-openwiki` |

`OPENWIKI_PROVIDER` is hard-coded to `openai-compatible` in the workflow's `env:`
block; it is not a configurable setting.

Tracing is opt-in through the secret: `LANGSMITH_TRACING` is the expression
`secrets.OPENWIKI_LANGSMITH_API_KEY != ''`, so tracing is enabled only when the key
secret exists, because tracing without a key fails every upload with a `401`. With
neither LangSmith setting configured the run is simply untraced and nothing else
changes; the project name is not configurable and is always `ledgerly-openwiki`.

### Pushing the source branch

The `push` step runs in `openwiki/`, deletes `.run.json` (in-flight resume state
that must not be committed), stages everything, and pushes to
`openwiki-source` as `github-actions[bot]`. It commits nothing when the index is
clean, and otherwise uses the message
`docs: update OpenWiki for <GITHUB_SHA7> (<openwiki step outcome>)` — the outcome
is recorded in the message so a reader can tell whether the model run that
produced the tree succeeded or failed. A failed model run still pushes the
pages it completed, so the next run resumes from them.

### Publishing the pages

The publish step fetches the wiki's `master` at depth 1 into the `openwiki/`
clone, adds a detached worktree at `$RUNNER_TEMP/wiki-pages`, and runs the
converter from the repository root:

```bash
git -C openwiki fetch -q --depth=1 origin master
git -C openwiki worktree add -q --detach "$RUNNER_TEMP/wiki-pages" FETCH_HEAD
node .github/scripts/openwiki_to_github_wiki.mjs "$RUNNER_TEMP/wiki-pages"
```

It then commits `docs: publish OpenWiki pages for <GITHUB_SHA7>` and pushes
`HEAD:master` (or reports `::notice title=OpenWiki::Wiki pages are unchanged.`).

The step's condition is `!cancelled() && steps.push.outcome != 'failure'`, not
`run == true`. That means:

- it still runs when the update was skipped, so a manual dispatch publishes a
  source branch that someone pushed from a local `openwiki --update`;
- it does **not** run after a rejected source push, which would otherwise publish
  pages that exist on no `openwiki-source` commit.

### The agent-instruction pull request

OpenWiki rewrites its managed block in `AGENTS.md` — the
`<!-- OPENWIKI:START -->` … `<!-- OPENWIKI:END -->` region of
[`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/AGENTS.md) — on every run. A step with id `paths` builds the
list of paths to stage, `AGENTS.md` plus `CLAUDE.md` only when the file exists
(`git add` fails on a missing path and would then stage nothing), and
`peter-evans/create-pull-request` opens or updates a pull request on branch
`openwiki/update` titled `docs: update OpenWiki agent instructions`. Only paths
that actually changed are committed, so a run that rewrote nothing opens no pull
request. The PR body states that the wiki itself is already published and links to
it. `CLAUDE.md` is a one-line `@AGENTS.md` import, so this repository's PR usually
carries `AGENTS.md` alone.

Outside that managed block, [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/AGENTS.md) also documents this
workflow for contributors in its *CI workflows* section: the schedule and
`workflow_dispatch`, the `openwiki-source` branch and the clone/pull commands for
`openwiki/`, the skip rule, the model and endpoint variables together with the
optional LangSmith tracing (project `ledgerly-openwiki`, enabled only when the
`OPENWIKI_LANGSMITH_API_KEY` secret exists, with `OPENWIKI_LANGSMITH_ENDPOINT` for
a non-US region), the always-republish rule for the rendered pages, and the fact
that a pull request is opened only when the managed block changes.

Because `check.yml` ignores `**/*.md`, this pull request triggers no Flutter gate —
see [CI, release and documentation site](CI-and-Release).

### Failure handling

The step order and its gates, with `continue-on-error` on the model run:

```mermaid
flowchart TD
    A["schedule Sunday 22:00 UTC or workflow_dispatch"] --> B{"ref is refs/heads/main"}
    B -->|"no"| B1["job does not run"]
    B -->|"yes"| C{"status complete gitHead in .last-update.json equals HEAD"}
    C -->|"yes"| C1["run=false: notice only, no install, no model run"]
    C -->|"no"| D["run=true: install openwiki 0.10.0 with mermaid and jsdom"]
    D --> E["openwiki code --update --print, continue-on-error"]
    E --> F["push openwiki/ to openwiki-source, skip commit when clean"]
    F -->|"push failed"| G["publish skipped"]
    C1 --> H
    F -->|"pushed, or nothing staged"| H["converter rewrites the master worktree and pushes it"]
    H --> I{"run is true"}
    G --> I
    I -->|"yes"| J["open pull request on openwiki/update for AGENTS.md"]
    I -->|"no"| K
    J --> K{"openwiki step outcome is failure"}
    K -->|"yes"| L["last step exits 1"]
```

Step gates and failure propagation: the model run is the only
`continue-on-error` step, and its failure is re-raised by the last step.

What each failure costs:

| Failure | Effect |
| --- | --- |
| `OPENWIKI_MODEL_ID` unset | the model step fails before the CLI starts; the rest of the pipeline still runs and republishes whatever is already on `openwiki-source`, then the job fails |
| model run fails mid-way | completed pages are pushed and published so the next run resumes; the job fails at the end (`Propagate OpenWiki failure` runs `exit 1`) |
| source push rejected | the publish step is skipped, so nothing references a commit that is on no source branch; the agent-instruction PR step still runs, and the job fails |
| converter throws | nothing is pushed to wiki `master`; the job fails |

## What the converter guarantees

[`openwiki_to_github_wiki.mjs`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/scripts/openwiki_to_github_wiki.mjs)
takes one argument, an output directory, and reads the tree under `openwiki/`.
GitHub names a wiki page after its file name alone, so the converter flattens the
tree, rewrites links between pages into page names, and pins links into the
repository to the commit each page documents.

### Page names come from file paths

Every published wiki page is `<name>.md` in the output directory. Names come from
paths, never from frontmatter:

| Source path | Published page |
| --- | --- |
| `openwiki/quickstart.md` | `Home.md` |
| `openwiki/architecture/index.md` | `Architecture.md` |
| `openwiki/architecture/overview.md` | `Architecture-Overview.md` |
| `openwiki/operations/ci-and-release.md` | `CI-and-Release.md` |
| `openwiki/workflows/csv-import-export.md` | `CSV-Import-Export.md` |
| `openwiki/architecture/ui-system.md` | `UI-System.md` |
| `openwiki/operations/wiki-publishing.md` | `Wiki-Publishing.md` |

The rules behind the names:

- **`quickstart.md` is the wiki's `Home`.** It is the only page whose name is not
  derived from its file name.
- **A folder's `index.md` takes the folder's name** (`owns()`), and the converter
  additionally replaces that page's leading `# Files` heading with `# <title>`, so
  a generated directory listing reads as a page.
- **Everything else is title-cased from its hyphenated stem.** Words are split on
  `-`, each is capitalised, the small words `and`, `of` and `the` stay lower-case
  unless they are first, and `ui`, `ci` and `csv` expand to `UI`, `CI` and `CSV`.
  A new page whose stem contains an unlisted acronym will publish as e.g.
  `Api-and-Webhooks`, so extend the acronym list if that matters.
- **`Overview`, `Home` and any base name already taken are folder-prefixed.**
  `architecture/overview.md` therefore publishes as `Architecture-Overview`; a
  prefixed root-level page would take a `Root-` prefix. Folder segments are
  title-cased the same way, so `concepts/overview.md` would publish as
  `Concepts-Overview`.
- **A name starting with `_`, or two pages mapping to one name, throws** with
  `two pages map to the wiki page <name>`. GitHub reserves `_Sidebar`, `_Footer`
  and `_Header`, so no source page may start with an underscore, and two pages
  cannot share a name — two `index.md` files in folders that reduce to the same
  stem, for example, abort the whole publish.
- Root `index.md` and `INSTRUCTIONS.md` are never published; the brief stays on the
  source branch. Dot-prefixed files and folders are skipped entirely.
- **Titles are separate from names.** The frontmatter `title:` field (or a
  sentence-cased fallback derived from the file name) is what appears in
  `_Sidebar.md` and in the `# <title>` heading of an index page. The page's own
  frontmatter is otherwise dropped: OKF fields such as `type`, `tags`, `verified`
  and `generated` never reach the wiki.

### Link rewriting

`convertTarget` classifies each link target in a page:

- absolute URLs (`scheme:`) and same-page anchors (`#...`) are left alone;
- a target that stays inside `openwiki/` is a **wiki page link** and is replaced by
  the target page's wiki name plus its anchor, e.g.
  `architecture/overview.md#anchor` becomes `Architecture-Overview#anchor`. A
  directory-style target resolves to that folder's `index.md`;
- a target that escapes with `..` is a **repository link**, resolved relative to
  the `openwiki/` tree and rewritten to
  `https://github.com/BigtoC/ledgerly/<tree|blob>/<page sha>/<repo path>`, with
  `tree` chosen when git reports a directory at that commit and `blob` otherwise.
  `../PRD.md` from a root page becomes a `blob` link at that page's commit.

The pin is the page's own documented commit, not `HEAD`: `shaOf` takes the page's
`gitHead` from `.page-manifest.json`, falling back to `.last-update.json`'s
`gitHead` for pages absent from the manifest (which is how the generated section
`index.md` files get theirs). If that commit is not a commit of the local clone,
the converter throws `<page> documents commit <sha>, which is not on this
repository's main branch` — which is why the workflow checks out full history.

Inside a page, rewriting is deliberately narrow:

- fenced code blocks (`` ``` `` or `~~~`) are never rewritten;
- link targets inside inline code spans stay as written;
- reference-style link definitions (`[label]: target`) are rewritten;
- lines that are exactly `<!-- openwiki: ... -->` generator notes are dropped from
  the published page, so a hidden note cannot split a list on the wiki. A live
  example sits in
  [Bootstrap and routing](Bootstrap-and-Routing).

A wiki link whose target page does not exist only **warns**: the converter prints a
`::warning title=OpenWiki link::` annotation and returns the target unchanged. One
fallback applies — if exactly one existing page has the same base file name, the
link is redirected to it and the warning says so. Repository links that do not
exist at the page's commit warn similarly and are still emitted, as a `blob` URL
that will 404.

### Sources blocks, sidebar and footer

- **Sources.** Every frontmatter `resource: repo://<path>` entry is rendered as a
  collapsible block appended to the page:
  `<details><summary>Sources (N files at <code><sha7></code>)</summary>` followed by
  a bulleted list of links to each file at the page's commit. Pages whose
  frontmatter lists no sources get no block.
- **`_Sidebar.md`** is rebuilt from scratch: `**[Home](Home)**`, any root-level
  pages, then one bold section heading per source folder (linked to that folder's
  `index.md` page when it exists, otherwise unlinked) followed by its member pages
  sorted by reading order and then alphabetically.
- **`_Footer.md`** is a constant notice: the pages are generated and CI
  regenerates them from the `openwiki-source` branch of the wiki's Git repository.

### Stale pages and idempotence

After writing, the converter deletes every `*.md` in the output directory it did
not produce this run. Renaming or deleting a source page therefore renames or
deletes the wiki page, and a hand-edited wiki page that no source page maps to is
removed. Non-Markdown files in the wiki repository are left alone.

The write itself is idempotent with respect to commit pins. Before overwriting a
file the converter compares old and new text with all 40-hex SHAs and
`<code><sha7></code>` spans stripped; when they match, the existing file is kept
untouched. A run that only moves the documented commit therefore leaves old bytes
in place and stages nothing, which is why the publish step usually reports
`Wiki pages are unchanged.` The side effect is that a verified-but-unchanged page
keeps its earlier pinned SHAs until its text changes.

## `## Page hierarchy` is a load-bearing heading

The reading order used by the sidebar and by section ordering is not computed from
the tree. It is parsed out of `quickstart.md`: the converter takes the text
between `## Page hierarchy` and the next `## ` heading and collects every link
target matching `dir/name.md` (lowercase letters, digits and hyphens, exactly two
path segments). The resulting list is deduplicated and defines a rank; sections
sort by the rank of the first listed page in them, and pages inside a section sort
by rank and then alphabetically.

So editing [`quickstart.md`](Home)'s `## Page hierarchy` section is how
a contributor controls the wiki's navigation order. Renaming or removing that
heading, or writing links that do not match the two-segment pattern, silently
falls back to alphabetical order rather than failing. Adding a page there is not
how the page gets published — the page is published because its file exists.

## Invariants a contributor can break

- **Renaming or adding a source page renames or adds a wiki page.** The old wiki
  page is deleted by the stale sweep, so outside links to it break.
- **A page name must not start with `_`**, and two pages must not reduce to the
  same wiki name; either one aborts the publish for the whole run.
- **Folder `index.md` pages own their folder's name**; a sibling page with the
  same base name as its folder, or a second `index.md` that reduces to the same
  stem, collides.
- **`Overview`-titled pages (and colliding base names) are folder-prefixed**, which
  changes the page's URL, so renaming `overview.md` renames the published page
  rather than keeping `Architecture-Overview`.
- **Links must escape `openwiki/` with `..` to reach repository files.** A bare
  `lib/foo.dart` link is treated as a wiki page link, warns, and is left
  unrewritten.
- **A link to a missing page only warns and is left as written** — nothing fails,
  so a broken cross-page link reaches the wiki unless you read the run's
  annotations.
- **The `## Page hierarchy` heading in `quickstart.md` is an input to the
  pipeline**, not decoration.
- **Do not hand-edit pages on the wiki's `master` branch** — the converter
  overwrites and deletes them from the source tree on the next run.
- **Do not expect CI to catch a converter change.** `check.yml` ignores
  `.github/scripts/**`, so a change to
  [`openwiki_to_github_wiki.mjs`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/scripts/openwiki_to_github_wiki.mjs) is
  first exercised by the next `openwiki-update.yml` run.
- **An unset `OPENWIKI_MODEL_ID` fails the run** rather than falling back to
  OpenWiki's default model.

## Running the pipeline locally

The converter must run from the repository root, against a checkout that contains
the commits the manifest references, so keep the main clone's history intact:

```bash
git clone -b openwiki-source https://github.com/BigtoC/ledgerly.wiki.git openwiki
git -C openwiki fetch --depth=1 origin master
git -C openwiki worktree add --detach /tmp/wiki-pages FETCH_HEAD
node .github/scripts/openwiki_to_github_wiki.mjs /tmp/wiki-pages
```

It prints `N pages converted into <out_dir>`, plus any
`::warning title=OpenWiki link::` annotations for links it could not resolve. To
refresh the source tree itself, run `openwiki code --update` inside `openwiki/`
with the same environment the workflow passes, commit, and push to
`openwiki-source`; a manual `workflow_dispatch` then publishes it.

### Reading the wiki source locally

The `Code wiki` section of [`README.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/README.md) carries the contributor
commands for the same checkout:

```bash
git clone -b openwiki-source https://github.com/BigtoC/ledgerly.wiki.git openwiki  # once
git -C openwiki pull                                # fetch the latest CI update
openwiki visualize                                  # graph + reader on 127.0.0.1:4321
openwiki visualize openwiki --export /tmp/openwiki-viz  # static copy, kept outside the repo
```

`git -C openwiki pull` fetches the latest CI update from the wiki repository, so a
local read sees the same tree the converter does; `openwiki visualize` serves the
page graph and a reader on `127.0.0.1:4321`, and `openwiki visualize openwiki
--export <dir>` writes a static copy of that graph. The static copy is kept
outside the repository (`.gitignore` ignores `openwiki/` only), so an export
directory is never part of a commit.

## Related pages

- [CI, release and documentation site](CI-and-Release) — the other workflows, and why `.github/scripts/**` and `**/*.md` changes skip the Flutter gates.
- [Build, code generation and dependency hygiene](Build-and-Codegen) — the generated files whose changes the weekly run documents.
- [Ledgerly wiki quickstart](Home) — the page whose `## Page hierarchy` section drives this pipeline's ordering.


<details>
<summary>Sources (7 files at <code>35466e5</code>)</summary>

- [`.github/scripts/openwiki_to_github_wiki.mjs`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/scripts/openwiki_to_github_wiki.mjs)
- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/check.yml)
- [`.github/workflows/openwiki-update.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/openwiki-update.yml)
- [`.gitignore`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.gitignore)
- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/AGENTS.md)
- [`CLAUDE.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/CLAUDE.md)
- [`README.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/README.md)

</details>
