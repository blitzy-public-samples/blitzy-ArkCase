# 1. Status

This documentation-only blueprint defines how to move ArkCase to ServiceNow, using Complaints as the worked example and its list and detail views as the proposed read-only proof slice ([Implementation plan](blueprint/documentation/5-implementation-plan.md)). Eight of the 12 planned work items are complete; the analysis freeze, document presentation, validation and commit-history items are partial. Before publishing the blueprint, settle the history and Markdown layout, verify the original specification citations, and rerun the full publication checks.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion: 93.3%
    "Completed Work (452h)" : 452
    "Remaining Work (32.5h)" : 32.5
```

| Complete | Remaining | Tests passing | Blocking |
| --- | --- | --- | --- |
| 93.3% (452h) | 32.5h | 32 of 33 documentation checks | 5 tasks |

Hours are what an engineer working with an AI coding assistant would need, including testing, review and corrections.

The [planned milestones](blueprint/documentation/5-implementation-plan.md#implementation-sequencing) are not runtime results. M-01 records the approach and inventory, and S-01 records current Complaints behavior. M-02/S-02 proves the list and detail; S-03 closes the remaining reads; M-03/S-04 closes writes, workflows and interfaces. M-04 completes the domain waves, M-05 the cross-cutting work, and M-06 test data and content reconciliation. M-07 closes whole-system parity and M-08 establishes cutover readiness. Live transfer and retirement follow by case type.

# 2. Work Completed

The release adds the analysis, four Markdown/PDF pairs and their supporting figures, data tables and schedule calculations. No existing project files changed (`cda48134fe..eedb387d1c`). The check counts refer to documentation, not migration acceptance cases.

| Capability | Status | Hours | Proven by | Not covered |
| --- | --- | ---: | --- | --- |
| Current-state inventory and proof-slice selection | Partial | 52 | One analysis check reconciled 143 modules, 1,033 dependency pairs, 706 interface entries, 29 workflows and 65 Complaints backlog items in [`blueprint/analysis`](blueprint/analysis). The proof slice is two proposed read-only items, BL-001 and BL-002 ([method](blueprint/analysis/method.md#proof-slice-selection)). | Source counts do not establish deployed schema, case types and content volumes. The original specification comparison remains open. |
| Business rules, security and data | Complete | 84 | Seven checks passed for [Business rules, security and data](blueprint/documentation/2-business-rules-security-and-data.md), including six figures and joins covering 380 current rule rows, 57 proposed rules and the role and entity counts. | Effective role ownership and grants, deployed access and retention settings, and scanner findings are unknown. |
| ServiceNow target design and coexistence | Partial | 104 | Seven checks passed for [Target design](blueprint/documentation/3-target-design.md), including ten figures, all module-phase assignments and the 65-item gap register. The interface ledger identifies 151 distinct Complaints entries. | Platform limits, whether legacy services can be called from ServiceNow, and bridge behavior remain unverified. |
| Parity, traceability and acceptance | Partial | 60 | Seven checks passed for [Requirements and acceptance](blueprint/documentation/4-requirements-and-acceptance.md), including four figures and joins across 165 requirements, 225 trace rows, 25 planned cases and 38 acceptance criteria. | No migration cases ran against ArkCase or ServiceNow. Customer sign-off and citation verification remain open. |
| Implementation, release gates and cutover plan | Partial | 128 | Seven checks passed for the [Implementation plan](blueprint/documentation/5-implementation-plan.md), including 13 figures, 65 backlog items and 307 coexistence links. The [PDF](blueprint/documentation/5-implementation-plan.pdf) puts the component names beneath their code names. | The Automated Test Framework (ATF), write and workflow replay, rollback and live cutover are future work. |
| Benchmark and schedule basis | Complete | 24 | One schedule check reproduced the phase arithmetic and milestone placements from the [five schedule files](blueprint/schedule); the benchmark was checked against Git object `89e7676059`. | No elapsed benchmark or gate timings, fixed-work basis or notice-to-proceed finish were measured. The timings are conditional planning offsets, not commitments. |

The package’s data syntax and additions-only checks account for the other two passes. Across the four tagged PDFs, all 33 printed figures matched the checked-in images at 192 pixels per inch or better; all 23 Markdown image embeds also matched. An independent full reprint and verification in the customer’s chosen reader and assistive technology were not exercised.

# 3. Work Remaining

The release below is publication of the blueprint. The implementation gates in the blueprint are not publication tasks.

| Task | Why it matters | Priority | Hours | Blocks release |
| --- | --- | --- | ---: | --- |
| **T1. Resolve commit history and the analysis freeze.** The repository owner accepts the longer history, limits the six-commit rule to initial delivery, or authorizes a maintainer to regroup and verify an identical final tree. Confirm that the four later edits to [`method.md`](blueprint/analysis/method.md) are acceptable as corrections against the same baseline. | This resolves two plan requirements: exact history and the first-commit evidence freeze. Published history should not be replaced without approval. | High | 5 | Yes |
| **T2. Supply the original Technical Specification and verify citations.** Check the [schema comparison](blueprint/analysis/method.md#schema-comparison) and the four Evidence appendices, especially [requirements](blueprint/documentation/4-requirements-and-acceptance.md#citations) and [implementation](blueprint/documentation/5-implementation-plan.md#citations). | The original section locators, schema comparison and cited requirements cannot be independently confirmed without it. | Medium | 4 | Yes |
| **T3. Recreate and run the full documentation publication check outside the checkout.** Rebuild the four [PDFs](blueprint/documentation), then check ordered text, figures, footers, links, table tags and assistive-technology reading order against the Markdown. Recheck figure breakdowns, shared sentences, evidence joins, schedule arithmetic and history after final edits. | The checkout has readable artifacts and figure sources, but not the full print or validation helpers. A fresh full reprint and the chosen reader’s behavior are unverified. | Medium | 8 | Yes |
| **T4. Decide the Whitebox component layout.** Accept the inline names in the [Markdown building-block table](blueprint/documentation/5-implementation-plan.md#whitebox-building-block-view), or preserve all ten rows and put the plain names beneath the code names without raw HTML. Recheck the PDF if the source changes. | The two formats preserve the same component associations but not the same stacking. | Low | 2 | Yes |
| **T5. Review, merge and publish the blueprint.** Record the rulings in this guide, including the cross-cutting gate interpretation, and merge and publish the approved Markdown, PDFs and supporting files from `blueprint/`. | Readers need one approved, internally consistent version and an explicit record of any accepted departures. | Medium | 13.5 | Yes |
| **Choose the Markdown viewer and minimum width.** Decide whether to publish the current layout with the PDFs as the narrow-screen option, restore the older layout, or authorize a wrapping mechanism that preserves exact identifiers. See [Target design](blueprint/documentation/3-target-design.md), [Requirements and acceptance](blueprint/documentation/4-requirements-and-acceptance.md) and [Implementation plan](blueprint/documentation/5-implementation-plan.md). | In generic Markdown, Target design has needed horizontal scrolling at 768 px. Requirements and acceptance and Implementation plan have needed it at 375 px; Implementation plan fits at 768 px. The publication plan sets no viewport target. | Low | — | No |
| **Set a wording policy for three surfaces.** Decide whether 108 verb-first labels in [Target design](blueprint/documentation/3-target-design.md) are prose, whether six hidden descriptions in [`charts/`](blueprint/documentation/charts) use the same voice, and whether the [acceptance](blueprint/documentation/data/4-acceptance-criteria.csv) and [gap](blueprint/documentation/data/3-complaints-gaps.csv) CSVs follow it. | These choices determine whether to edit labels or supporting sources. Target design is already at its 7,000-word ceiling. | Low | — | No |
| **Supply reference inputs only if the package should be revisited.** The reference action plan, Blueprint Program deck and scanner export were not supplied. | The prescribed structure stands without the two references. The [security findings figure](blueprint/documentation/2-business-rules-security-and-data.md#security-access-and-compliance-model) shows unknown severity counts, not an absence of findings. | Low | — | No |

A dash marks work outside the delivery plan; it does not count toward completion.

Before starting the migration, use the four Evidence appendices and [schedule questions](blueprint/schedule/schedule-basis.md#questions-for-human-judgment) to resolve the planned inputs:

- **Customer estate and policy:** deployed schema, attachment volumes and types, case types and profiles, unknown role ownership and grants, default assignment, identity, document and field access, audit and masking, retention and holds, and the acceptance thresholds for performance, recovery and accessibility.
- **Platform and interfaces:** release and entitlements, execution and size limits, effective credentials and trust for portal, mail, capture and private services, request/response formats, list freshness, sorting, paging, errors, locks, and review, referral, invoice, calendar and batch outcomes.
- **Adoption and retirement:** unresolved coexistence links, reverse reads and case-number lookup, identifier mapping and change delivery, retained folder, editing and declaration behavior, recoverable delta capture and replay, and live reconciliation and sign-off by case type.
- **Schedule:** confirm benchmark coverage, transferability and elapsed duration; pipeline capacity, gate lengths and wave readiness; discovery, foundation, phase and calendar bases; pass and role effort, caller readiness, customer access, content volumes, final verification and staffing. No completion date follows from the current model.

# 4. Divergences

| Plan or rule said | Delivered | Why | Action |
| --- | --- | --- | --- |
| Exactly six commits, ending with the schedule basis. | `cda48134fe..eedb387d1c` contains 28 commits and no merges. The six prescribed subjects and document section lists come first; 22 commits follow `15ccb813a0`. | Corrections were added to the published branch. Published history was regrouped at the initial delivery; no approval for replacing the current history is on record. | **T1.** Decide whether the current history is acceptable or authorize a maintainer to replace it. |
| Freeze measurements and supporting evidence in the first commit. | The seven analysis CSVs remain as added in `a3493d9f74`; [`method.md`](blueprint/analysis/method.md) changed in `e2f7481d66`, `69857f580d`, `da5f7ac9c4` and `f231bb1018`. | The same-baseline ledger was corrected and replay details were clarified. Parts of that evidence were not final at the first commit. | **T1.** Confirm the exception or include the corrected evidence in an authorized regrouping. |
| Verify the blueprint against the existing Technical Specification. | The [analysis](blueprint/analysis/method.md#schema-comparison) and Evidence appendices cite the document as specified, but the assertions and locators could not be checked against the original. | The original was not supplied. | **T2.** Supply it and verify the affected claims. |
| Run the complete documentation validation gate. | On `eedb387d1c`, 32 of 33 independent checks passed. The exact-history check failed. The full original gate and a fresh PDF build were not independently rerun. | The original helpers do not ship with the bundle. The history mismatch is real, not a tooling failure. | **T1** resolves history. **T3** reconstructs the repeatable check and full reprint. |
| Put each plain component name below its code name. | The names share a single row and cell in the [Markdown](blueprint/documentation/5-implementation-plan.md#whitebox-building-block-view); the [PDF, page 33](blueprint/documentation/5-implementation-plan.pdf#page=33), stacks them. | Keeping both names in one neutral Markdown cell preserves the association without raw HTML. | **T4.** Accept the layout difference or change it. |
| Start cross-cutting interface work when the first caller passes its code gate, and close the gate when no replaced caller remains on ArkCase. | [AC-12 and AC-13](blueprint/documentation/data/4-acceptance-criteria.csv) and the [schedule basis](blueprint/schedule/schedule-basis.md) use the consuming module’s test release and passing ATF for IF-685 and IF-688. M-05 also requires passing evidence for roles, integrations, notifications and reporting. | The two bindings are inbound-only and have no in-scope caller. Checking the replaced-caller list alone does not cover the other named workstreams. | **T5.** Confirm the strengthened gate and the inbound entry rule. |
| Use the preliminary size, interface and backlog reads only until committed evidence is available. | The [method](blueprint/analysis/method.md#frozen-results-without-a-csv) records 5,977 files and 646,571 source lines rather than 5,979 and 648,803; 340 references stay inside Wave 1 rather than 425 including the sample. REST remains 663 operations, classified by response (566 value, 89 no-body, eight stream), not Java return type. The graph excludes 17 external wildcard imports. | The plan gives precedence to the repository. Two third-party Java files are excluded, the Wave 1 calculation separates sample links, and handler return type does not establish response shape. | None. The committed counts govern. |
| Begin with the 49-item sample and 15 named parity cases and use the Technical Specification domain label. | [`sample-plan.csv`](blueprint/analysis/sample-plan.csv) has 65 items; [`4-parity-cases.csv`](blueprint/documentation/data/4-parity-cases.csv) has 25 planned cases. The two proof items remain below the three-item expectation. The [scope](blueprint/documentation/5-implementation-plan.md#defined-scope-of-delivery) uses **Case management**, not **Case Management**. | The backlog covers additional source-backed effects; the extra cases cover the read contract and replay edge cases. The capitalization follows the plan’s prescribed catalog label. | None. The proof scope and future test obligations are stated explicitly. |
| Show Complaints relationships within the figure’s node limit. | The [relationship inventory](blueprint/documentation/2-business-rules-security-and-data.md#data-and-content-model-inventory) lists two facts not drawn: file-version repository object ID and the object association’s parent/target pointers. | The plan allows grouping and limits the figure to 15 nodes; the inventory retains these facts. | None. The text table is the complete reference for those facts. |
| Write customer documents in declarative voice. | [Target design](blueprint/documentation/3-target-design.md) retains 90 verb-first replacement cells, four comparable inbound labels (IF-672/673/677/678) and 14 verb-first function labels. Six source descriptions (`3-adoption-flow`, `3-case-type-states`, `3-changed-request`, `3-difference-classification`, `4-acceptance-lifecycle`, `5-phase-flow`) and two companion CSVs also use commands. | The plan does not settle whether operation labels count as prose or extend the rule to descriptions absent from the published figures or to companion data. | Decide the wording policy in section 3. For the acceptance CSV, review AC-01, AC-04, AC-08, AC-13, AC-17, AC-33, AC-34 and AC-37. |

# 5. Run It

From a fresh checkout of the delivery branch, open the [four Markdown/PDF pairs](blueprint/documentation) and their linked analysis CSVs. The PDFs are ready to read without a build. There is no application to start, and no project environment variables, credentials, database, containers or ServiceNow instance are needed.

For the checks below, use Bash, Git 2.56.1, Node.js 22.23.5, Mermaid CLI 12.2.0 with Mermaid 12.4.1 and Puppeteer 25.19.0, Chrome 159.0.8154.58, Python 3.12.3 with `vl-convert-python` 1.9.0.post1 (Vega-Lite 5.21), and Poppler 24.02.0. Set `DOC_TOOLS` to the root of that installed toolchain, with a Puppeteer configuration that points to the host Chrome. Set `PRIVATE_SCRATCH` to an existing private writable directory. The commands keep caches, temporary files and render output there.

Run from the checkout root in a Bash shell:

```bash
set -e
: "${DOC_TOOLS:?Set DOC_TOOLS to the installed documentation toolchain}"
: "${PRIVATE_SCRATCH:?Set PRIVATE_SCRATCH to a private writable directory}"
R=$(pwd -P)
W=$(mktemp -d "$PRIVATE_SCRATCH/preview.XXXXXX")
trap 'rm -rf -- "$W"' EXIT
mkdir -p "$W"/{tmp,home,cache,config,run}
chmod 700 "$W/run"
export PATH="$DOC_TOOLS/node-v22.23.5-linux-x64/bin:$PATH" CI=true PYTHONDONTWRITEBYTECODE=1
export HOME="$W/home" XDG_CACHE_HOME="$W/cache" XDG_CONFIG_HOME="$W/config" XDG_RUNTIME_DIR="$W/run" TMPDIR="$W/tmp"
pop() { local exe=$1; shift; LD_LIBRARY_PATH="$DOC_TOOLS/poppler/usr/lib/x86_64-linux-gnu" "$DOC_TOOLS/poppler/usr/bin/$exe" "$@"; }
git --version
git status --porcelain
git diff --check cda48134fe..HEAD
git rev-list --count cda48134fe..HEAD
for pdf in blueprint/documentation/[2-5]-*.pdf; do
  pop pdfinfo "$pdf" | grep -E '^(Title|Tagged|Pages|Page size):'
done
(cd "$W" && TMPDIR=/proc/self/cwd/tmp "$DOC_TOOLS/node_modules/.bin/mmdc" \
  -p "$DOC_TOOLS/config/puppeteer.json" \
  -i "$R/blueprint/documentation/charts/3-changed-request.mmd" \
  -o "$W/3-changed-request.png" -b white -s 2)
"$DOC_TOOLS/venv/bin/python" - "$W" <<'PY'
from pathlib import Path
import json, sys, vl_convert
src = Path('blueprint/documentation/charts/4-planned-cases.vl.json')
out = Path(sys.argv[1]) / '4-planned-cases.png'
out.write_bytes(vl_convert.vegalite_to_png(json.loads(src.read_text()), vl_version='5.21', scale=2))
PY
cmp blueprint/documentation/charts/3-changed-request.png "$W/3-changed-request.png"
cmp blueprint/documentation/charts/4-planned-cases.png "$W/4-planned-cases.png"
```

The current checkout reports 28 commits and four tagged US Letter PDFs. Both `cmp` commands exit silently on exact matches. To rebuild all four PDFs, also install Pandoc 3.14 and pikepdf 10.19.0 and complete T3: recreate the private print-copy, stylesheet and tag handling before running the full gate. The checked-in files do not include a one-command rebuild.
