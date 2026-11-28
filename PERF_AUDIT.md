---
# Kept out of the published GitHub Pages site: this is a developer-facing audit,
# not part of the user-facing multilingual installation guide.
published: false
---

# Algorithmic Performance Audit — TermuxUbuntuPRoot

**Date:** 2026-11-28
**Scope:** entire repository (`main` @ `7936720`)
**Result:** **No code changes. No CONFIRMED findings. Nothing to optimize.**

This document is the deliverable of a performance review whose mission was to find
quadratic-or-worse work in hot paths and replace it with equivalent, lower-complexity
code. The review found no executable hot paths, because the repository contains no
executable code. It is a documentation project. Fabricating optimizations for a
13-file Markdown repository would violate the review's own evidence standard, so this
report documents *why* there is nothing to change rather than inventing changes.

---

## 1. Evidence: repository inventory

Every file in the tree, at full depth, excluding `.git`:

| Extension | Count | Kind |
| --- | --- | --- |
| `.MD` (upper) | 12 | Localized installation guides (`README.ar/bn/en/es/fa/fr/hi/id/pt-br/ru/tr/zh`) |
| `.md` | 1 | Language-selection index (`README.md`) |
| `.yml` | 1 | GitHub Pages deployment workflow (`.github/workflows/jekyll-gh-pages.yml`) |
| `LICENSE` | 1 | Apache 2.0 text, no extension |

- **Total tracked files: 15.** Working-tree size excluding `.git`: **112 KB**. Prose: **6,191 words**.
- **Source code files in any language: 0.** No `.py`, `.sh`, `.js`, `.ts`, `.go`, `.rs`, `.c`, `.cpp`, `.java`, `.rb`, `Makefile`, `Gemfile`, `_config.yml`, `_layouts`, `_includes`, `_data`, `_sass`, or `_posts`.
- **No symlinks, submodules, device nodes, or binary files.** There is no hidden native artifact that a docs-only tree might conceal.
- **No `.gitignore`** and `git status --ignored` is empty — there is no untracked or ignored code being deliberately hidden from this audit.
- **History: exactly 1 commit** (`7936720 Create jekyll-gh-pages.yml`). `git log --all --diff-filter=D` lists **no deleted files**, so no previously-shipped implementation was removed and cannot be a hidden optimization target.

## 2. Project Profile

### Execution model

The project's only repeatable execution is **CI-side static site generation**:

- Entry point: `.github/workflows/jekyll-gh-pages.yml`, triggered on `push` to `main`
  and `workflow_dispatch`.
- Build: `actions/jekyll-build-pages@v1` renders the repository root with Jekyll,
  then `actions/upload-pages-artifact@v3` / `actions/deploy-pages@v5` publish `_site`.
- **Zero Liquid**: `grep` for `{%` and `{{` across all Markdown returns **0 matches**.
  There are no `for`/`include`/`where` loops, no collections, no `_data` files, no
  plugins. The number of generated pages equals the number of Markdown files (13).
- The runtime "user program" is the reader's own terminal: the guides tell a human to
  type package-manager commands. The repository does not execute those commands.

**Consequence:** the total work done per build is *linear* in file count, and every page
is independent of the others. There is no loop over a collection anywhere in the repo,
so there is no nesting to collapse and no per-item inner scan to index. The dominant
build cost is fixed Jekyll/Ruby process startup and gem loading, which is constant and
not attributable to this repository's content.

### Time budget

None. Static site generation is an offline, once-per-push batch job with no frame
budget, no latency SLA, and no throughput target. Even a 10× build-time regression here
would be invisible behind the CI job's fixed overhead.

### Constraint set (as inferred, then respected)

| Constraint | Status in this repo |
| --- | --- |
| Allocation rules / fixed pools | None. No runtime of the project's own. |
| Concurrency (threads, async, locks, ISR context) | None. Build job only; `concurrency: group: "pages"` is CI serialization, not project code. |
| Determinism (replays, lockstep, exact-output tests) | The rendered HTML is the only output. Not a performance constraint, but it does forbid reordering or restructuring page content. |
| Numeric requirements (FP order, fixed-point, overflow) | Not applicable. No arithmetic in the repo. |
| ABI / API / binary layout / serialization stability | Not applicable. Public surface is the rendered documentation and the stable `README.*.MD` filenames that the language index links to. |
| Binary size / cache layout / battery / interop cost | Not applicable. |
| Toolchain limits | Ruby/Jekyll are **not** available in this review environment; see §4. |

### Data scale

Realistic collection sizes: **13 Markdown pages**, **5 distinct shell snippets**,
**0 data records**. Even under a hypothetical quadratic algorithm, n = 13 is three
orders of magnitude below the threshold where super-linear work is measurable. Per the
review's "size matters" rule, an O(n²) over n ≤ 10 that runs once on every push is
explicitly out of scope.

## 3. Hot-path mapping and candidate evaluation

The ranked hot-path list for this repository is empty: nothing is reachable from a
repeated entry point. For completeness, every category of inefficiency the review was
asked to hunt, and what it turned up:

| Candidate category | What was actually searched | Result |
| --- | --- | --- |
| Hidden quadratics inside a loop | Fenced code blocks across all 13 files, extracted and deduplicated | **5 distinct snippets, all single-line package-manager invocations.** No loop, no iteration, no containment search. |
| Explicit nested work (all-pairs, set ops by double loop) | `for`/`while`/`until`/`xargs`/`find`/`grep` in snippet bodies | **0 matches.** |
| Redundant recomputation / loop-invariant work | Liquid tag scan; Jekyll layout/include scan | **0 Liquid tags, 0 layouts, 0 includes, 0 plugins.** No template-level repeated computation exists. |
| Repeated string/buffer concatenation | Snippet bodies | No concatenation; the five snippets are static literals. |
| N+1 I/O or per-item queries | Workflow step graph | **5 `uses:` steps**, a fixed linear pipeline. No per-item invocation. |
| Worse-than-quadratic (cubic, exponential recursion) | Whole tree | No recursion anywhere; no functions at all. |
| Interaction between the 12 localized guides | Cross-file link graph | Each file is an independent page. The shared 5-command block is *duplicated content*, not *recomputed work* — see §5. |

Every candidate is therefore classified **not-a-finding**, not "CONFIRMED" and not
"SPECULATIVE": there is no location with super-linear complexity, so the CONFIRMED
threshold (traced, understood, actually hot) is never met.

### Correctness observation recorded during the audit

Internal link integrity was checked because the only public API here is the link graph
from the language index: all **13** `README*` link targets resolve to existing files.
This is a correctness sanity check, not a performance finding.

## 4. Verification performed, and its limits

- **Baseline tests:** none exist. There is no test suite, no test runner, and no CI job
  other than the Pages deploy. A "failing baseline" is therefore not applicable.
- **Build:** **not run locally.** `ruby`, `gem`, and `jekyll` are all absent from this
  environment, and the environment's network allowlist excludes `rubygems.org`, so the
  Jekyll toolchain cannot be installed. I did not run the Pages build, and I am not
  claiming a measured build time.
- **Consequence for the report:** the linearity claim in §2 is **derived**, not measured.
  It rests on directly verified facts — 13 Markdown inputs, 0 Liquid tags, 0 layouts, 0
  includes, 0 plugins — which fully determine that the build performs one independent
  render per file with no cross-file iteration.
- **Benchmarks:** none written, because there is no code to benchmark. A micro-benchmark
  over 13 static files would measure Jekyll's process startup, not this repository.

## 5. Not changed, and why

- **Duplicated 5-command block across 12 localized guides.** Each language file repeats
  `pkg update && pkg upgrade -y`, `pkg install proot-distro -y`,
  `proot-distro install ubuntu`, `proot-distro login ubuntu`, and
  `apt update && apt upgrade -y`. This is a **maintenance** cost (12 copies to keep in
  sync), not a runtime performance cost: the duplication is never re-processed in a loop
  and collapsing it into an include would *add* a Liquid include, i.e. add work to make
  the build slower. Out of scope for a performance review; belongs in a docs-structure
  discussion.
- **Keyword-oriented FAQ sections** repeated per language. Same reasoning: content
  duplication, no algorithmic cost.
- **The workflow's 5 actions.** A fixed, linear, sequentially-dependent pipeline. There
  is no redundant step to batch or cache away without altering deployment behaviour
  (e.g. dropping `cancel-in-progress: false` would change deploy semantics, and that
  setting is deliberate and documented in the file's own comments).

## 6. Follow-ups

None required for performance. If the repository ever gains executable code — for
example an installer script, a link checker, or a translation-sync tool — this audit's
profiling scaffolding (toolchain inventory, Liquid/template scan, snippet extraction)
can be re-run as the starting point. That would be a genuine optimization target; the
current tree is not.

## 7. Deviation from the requested deliverable

The mission specified the PR title `perf: reduce algorithmic complexity in hot paths`.
That title describes changes this PR does not contain, because no such changes exist.
Using it would misrepresent the diff, so the PR is titled as a report-only audit and is
intended to be closed, or merged purely as documentation, at the maintainer's
discretion. Reporting an accurate null result is preferable to shipping cosmetic or
micro-level edits that pad the diff without improving anything.
