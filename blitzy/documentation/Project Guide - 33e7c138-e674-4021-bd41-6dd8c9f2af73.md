# 1. Status

The [ArkCase-to-ServiceNow blueprint](blueprint/documentation) inventories the estate, defines the proposed read-only Complaints proof slice, and compares two delivery roadmaps from notice to proceed. Seven of the 12 original requirements are fully met, and all 12 requested schedule edits are delivered (`ba22b3b485..6334c42f62`). Before publishing the blueprint, restore bold text in three tagged PDFs, settle the original packaging and component layout, verify the Technical Specification citations, and run the final publication checks and review.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion: 92.1%
    "Completed Work (471h)" : 471
    "Remaining Work (40.5h)" : 40.5
```

| Complete | Remaining | Tests passing | Blocking |
| --- | --- | --- | --- |
| 92.1% (471h) | 40.5h | 29 of 33 grouped documentation checks | 6 tasks |

Hours are what an engineer working with an AI coding assistant would need, including testing, review and corrections. The checks cover the documents and their supporting files, not a running migration.

The [migration milestones](blueprint/documentation/5-implementation-plan.md#implementation-sequencing) are future gates. M-01 catalogs the estate and records the platform approach; S-01 records current Complaints behavior. M-02/S-02 verifies list and detail, S-03 verifies the remaining reads, and M-03/S-04 closes writes, workflows and interfaces for Complaints. M-04 completes the domain waves, M-05 the cross-cutting changes, and M-06 the migration tooling and reconciliation on test data. M-07 verifies whole-system parity, and M-08 establishes cutover readiness. Live transfer and retirement follow by case type.

# 2. Work Completed

The four Markdown and PDF pairs, their source inventories and their calculation files are under [`blueprint/`](blueprint/). The schedule update keeps the earlier three pairs and the analysis byte-identical. The counts below are grouped documentation checks; package build and scope checks account for the other passes in section 1.

| Capability | Status | Hours | Proven by | Not covered |
| --- | --- | ---: | --- | --- |
| Current estate inventory and proof-slice selection | Partial | 59 | One check reconciled 143 modules, 1,033 dependency pairs, 706 interface entries, 29 workflows and 65 backlog items. The [analysis](blueprint/analysis/method.md#proof-slice-selection) selects BL-001 and BL-002 as the proposed read-only list and detail slice. | Deployed case types and schema are not measured. The original specification comparison is open. |
| Business rules, security and data | Partial | 84 | Six checks passed for the [catalog](blueprint/documentation/2-business-rules-security-and-data.md), including rule, workflow, role and entity joins and the six printed figures. It maps 380 existing rules to 57 proposed rules. | Deployed grants, access, retention and scanner findings are unknown. |
| ServiceNow target design and coexistence | Partial | 104 | Six checks passed for the [design](blueprint/documentation/3-target-design.md), including ten figures, all module phase and fit assignments, and the 65-item gap register. The inventory identifies 151 distinct Complaints interfaces. | Platform limits, the reach of the bridge to ArkCase, and the proposed replacements were not validated against a live environment. |
| Requirements, parity and acceptance | Partial | 60 | Six checks passed for the [acceptance specification](blueprint/documentation/4-requirements-and-acceptance.md), including joins across 165 requirements, 225 trace rows, 25 planned cases and 38 acceptance criteria. | The comparison cases were not executed against either system. The customer has not approved intended differences or signed off. |
| Implementation sequencing, cutover and publication format | Partial | 136 | Seven checks passed for the [implementation plan](blueprint/documentation/5-implementation-plan.md) and [PDF](blueprint/documentation/5-implementation-plan.pdf), including 65 backlog items, 307 coexistence links, 13 matching figures and 38 bookmarks. | Test-only Automated Test Framework (ATF) gates, write and workflow replay, rollback and cutover are plans. No final customer reader or screen reader was exercised. |
| Benchmark, phase estimates and milestone comparisons | Complete | 28 | One check recomputed 16 phase cases, eight milestone finish pairs and the fixed-workstream allocations. It checked published totals, including the Complaints verification team, against the [five calculation files](blueprint/schedule/). The benchmark inputs match `89e7676059`. | No elapsed benchmark time or gate durations were measured, and capacity, caller counts, content volumes and individual Complaints pass estimates are not validated. |

All 33 printed figures and 23 inline Markdown images match their published graphics; ten Vega-Lite figures also regenerated byte-for-byte. The [schedule update](blueprint/documentation/5-implementation-plan.md#codebase-boundary-and-benchmark) includes discovery and platform foundation and accounts for fixed work and translation that can run in parallel. All milestone estimates use the new clock without changing gate order. The four schedule sections use 4,432 of 4,500 words; the rest of the body uses 6,720 of 9,500. All requested figures and the updated PDF were regenerated.

# 3. Work Remaining

Release means publication of the blueprint, not deployment of ArkCase or ServiceNow. The first six tasks are needed for publication; the later rows are owner decisions or inputs for subsequent migration work.

| Task | Why it matters | Priority | Hours | Blocks release |
| --- | --- | --- | ---: | --- |
| **T1. Repair the tag trees of three PDFs.** Apply the emphasis role mapping used by the [Implementation plan PDF](blueprint/documentation/5-implementation-plan.pdf) to the [Business rules](blueprint/documentation/2-business-rules-security-and-data.pdf), [Target design](blueprint/documentation/3-target-design.pdf) and [Acceptance](blueprint/documentation/4-requirements-and-acceptance.pdf) PDFs. Test the shipped copies with tagged text extraction. | The three PDFs show bold labels visually but omit them in Poppler’s tag-based reading order. A copy-only test restored the labels without changing the checked-in files. | High | 6 | Yes |
| **T2. Settle the original release package.** Decide three items together: the extra original commits, the two reports outside `blueprint/`, and the late updates to the [analysis record](blueprint/analysis/method.md). Approve those exceptions or assemble a separate release branch with the prescribed groups and compare its blueprint tree. | The original packaging gate does not pass. The six later schedule commits are authorized. Do not rewrite the published branch without owner approval. | Medium | 5 | Yes |
| **T3. Supply and verify the original Technical Specification.** Check the [schema comparison](blueprint/analysis/method.md#schema-comparison) and the Citations sections of all four pairs against it. Correct mismatches or explicitly qualify any unverifiable references. | The blueprint cites the original specification; the original has not been supplied for comparison. | Medium | 4 | Yes |
| **T4. Recreate and run the final publication gate.** Rebuild the four PDFs from their Markdown and graphic sources, then compare ordered text, figures, links, table tags and bookmarks. Check the final reading order in the customer’s chosen viewer and assistive technology. Rerun the text, evidence, chart, schedule and history checks after final changes. | The [published artifacts](blueprint/documentation/) can be inspected now, but the full print and validation helpers are not in the checkout. The chosen reader’s behavior is unverified. | Medium | 8 | Yes |
| **T5. Resolve the Whitebox names layout.** Accept the inline names in the [Markdown table](blueprint/documentation/5-implementation-plan.md#whitebox-building-block-view), or stack them without raw HTML while retaining their association and keeping all ten rows. If the source changes, recheck the print. | The formats associate the same component names but use different stacking. | Low | 2 | Yes |
| **T6. Review, merge and publish the blueprint.** Record the decisions in section 4, including approval of the inbound interface and cross-cutting exit rules and the proposed Complaints contract refinements. Publish the approved [documentation set](blueprint/documentation/) and supporting blueprint files through the repository’s normal release process. | The documents need one approved publication version. The design decisions must not be mistaken for accepted production behavior. | Medium | 15.5 | Yes |
| Choose a Markdown viewer and minimum supported width, or offer the PDFs for narrow screens. See [Target design](blueprint/documentation/3-target-design.md), [Acceptance](blueprint/documentation/4-requirements-and-acceptance.md) and the [Implementation plan](blueprint/documentation/5-implementation-plan.md#person-hours-for-sized-codebase-work). | Generic previews have needed horizontal scrolling in Target design at 768 px and in Acceptance and Implementation plan at 375 px. The revised person-hours table scrolls 35 px at 390 px and 50 px at 375 px; all cells are reachable, and the table fits in print and at 768 px. Literal headings and table structure were required. | Low | — | No |
| Set the wording policy for three surfaces: operation and function labels, figure-source descriptions, and companion CSVs. See the [Target design](blueprint/documentation/3-target-design.md), [`charts/`](blueprint/documentation/charts/) and the [acceptance](blueprint/documentation/data/4-acceptance-criteria.csv) and [gap](blueprint/documentation/data/3-complaints-gaps.csv) CSVs. | Whether the declarative-prose rule also governs these surfaces is unresolved. Target design is already at its word ceiling. | Low | — | No |
| Supply the three absent reference inputs if revisiting the package: the original layout reference, Blueprint Program deck and scanner export. See the [catalog’s findings section](blueprint/documentation/2-business-rules-security-and-data.md#security-access-and-compliance-model). | The prescribed layout substituted for the references. The security figure shows unknown severity counts, not zero findings. | Low | — | No |
| Validate the eight [schedule questions](blueprint/schedule/schedule-basis.md#questions-for-human-judgment) before committing dates or effort: historical elapsed time and proxy coverage, rate transferability, pipeline capacity, three serial gate runs and their fit, bridge/wave readiness, pass-level effort, and the phase basis. Include effective capacity, staffing, allocation, caller counts and deployed content and attachment volumes. | The roadmaps are estimates; the first project and its successors can move if the serial gates or caller and data assumptions fail. M-07/M-08 stay in step 4 by gate order even though their early estimates land in nominal step 3. | Medium | — | No |
| Settle the 23 [business, access and data questions](blueprint/documentation/2-business-rules-security-and-data.md#assumptions-and-open-questions) with customer policy and workflow owners. Confirm grants and identity, attachment permissions, audit, retention and holds, schema and content, and complaint review, closure, calendar, filing, referral and disposition choices. | Source rules do not determine deployed configuration or accepted replacement behavior. | Medium | — | No |
| Resolve the 21 [target design questions](blueprint/documentation/3-target-design.md#assumptions-and-open-questions) with platform and integration owners. Confirm the release and entitlements, limits and workloads, trust and access, callable bridge and content operations, case lookup, external map privacy, invoice rules and cutover readiness. | Deployment choices and the reach of private services have not been proven. | Medium | — | No |
| Agree the 24 [acceptance questions](blueprint/documentation/4-requirements-and-acceptance.md#assumptions-and-open-questions) with the customer. Confirm case types, sign-in and freshness differences, controlled baseline responses, performance and recovery targets, accessibility, audit and retention, and tests for retained or replaced behavior. | Test evidence and customer approval are required before adopting each case type. | Medium | — | No |
| Resolve the 43 [implementation questions and assumptions](blueprint/documentation/5-implementation-plan.md#assumptions-and-open-questions) with delivery and integration owners. Confirm interface fields, encoding, identity, errors and limits; close, review, intake and calendar behavior; reverse reads, typed identifier mapping, change delivery, recoverable delta replay, and load-test rules. Rehearse migration and rollback before adoption and reconcile live data before retirement. | No deployed contract, gate, live reconciliation or rollback has run. These questions overlap the design and acceptance lists and should be resolved once across the documents. | Medium | — | No |

A dash marks work outside the blueprint publication plan; it does not count toward completion.

# 4. Divergences

The requested estimate ranges, notice-to-proceed clock, in-place edits and additional schedule commits are approved changes, not exceptions to resolve. The original packaging and design differences below are assessed separately from those changes.

| Plan or rule said | Delivered | Why | Action |
| --- | --- | --- | --- |
| The original package has six ordered commits, ending with the schedule basis. | The prescribed six subjects and section lists come first (`a3493d9f74` to `15ccb813a0`), followed by 22 blueprint commits and two report commits before the approved schedule update (`ba22b3b485`). | Corrections and publication notes were committed after the original six. | **T2.** Approve the original history exception or prepare an equivalent release branch. |
| The original package adds only the mapped files under `blueprint/`. | All 103 planned files are present there. Two additional reports under `blitzy/documentation/` were added by `2b04c8248f` and `ba22b3b485`. They were not changed by the schedule update. | The two commits add separate publication reports. The reason they are on the delivery branch is not recorded. | **T2.** Accept them on the branch or exclude them from the release package. |
| Freeze all analysis evidence in the first commit. | The seven analysis CSVs are unchanged; [`method.md`](blueprint/analysis/method.md) was revised after `a3493d9f74` in `e2f7481d66`, `69857f580d`, `da5f7ac9c4` and `f231bb1018`. | Same-baseline evidence and replay details were corrected; some method entries were not final on the first commit. | **T2.** Confirm the freeze exception or include the corrected evidence in an approved release branch. |
| Verify the blueprint against the Technical Specification. | The [schema comparison](blueprint/analysis/method.md#schema-comparison) and the [customer citations](blueprint/documentation/5-implementation-plan.md#citations) give section locators without independent comparison to the original. | The original specification was not supplied. | **T3.** Supply it and reconcile the cited claims and locators. |
| Tagged PDFs preserve all readable content. | The PDFs for [business rules](blueprint/documentation/2-business-rules-security-and-data.pdf), [target design](blueprint/documentation/3-target-design.pdf) and [acceptance](blueprint/documentation/4-requirements-and-acceptance.pdf) lose bold content in tagged readback. The [implementation PDF](blueprint/documentation/5-implementation-plan.pdf) retains it. | The earlier PDFs use emphasis tags that Poppler 24.02.0 does not resolve without a role mapping. | **T1.** Restore and retest tagged emphasis in the three PDFs. |
| Run the complete documentation publication gate. | Section 1 records the independent package result on `6334c42f62`. Original scope/history and three PDF tag checks fail. A fresh same-template build of all four PDFs and the complete gate were not rerun here. | The print and full-gate helpers are private build inputs and do not ship with [`blueprint/`](blueprint/). The observed PDF and packaging failures are not tooling failures. | **T1**, **T2** and **T4**. Repair or approve the exceptions, then run the final gate. |
| Put each plain component name beneath its code name. | The [Whitebox Markdown](blueprint/documentation/5-implementation-plan.md#whitebox-building-block-view) puts both names inline in one cell; the [PDF](blueprint/documentation/5-implementation-plan.pdf#page=33) stacks them. | A single Markdown cell keeps the association without raw HTML. | **T5.** Accept the display difference or align both formats. |
| Start cross-cutting work after the first caller passes its code gate. | [AC-12](blueprint/documentation/data/4-acceptance-criteria.csv) uses the consuming module’s test release and passing ATF for IF-685 and IF-688. | The two inbound-only bindings have no in-scope caller. | **T6.** Ratify the inbound entry rule. |
| Close the cross-cutting gate when no caller of a replaced interface remains on ArkCase. | [AC-13](blueprint/documentation/data/4-acceptance-criteria.csv) also requires passing evidence for roles, integrations, notifications and reporting (`b917de874c`). | A closed caller register does not establish the other required outcomes. | **T6.** Ratify the additional exit criteria. |
| Use the proposed Complaints contracts and architecture decision rows. | The [contracts and decisions](blueprint/documentation/5-implementation-plan.md#provided-and-required-interface-contracts) narrow HTTP 409 to repeat-close, require write-free refusals and mapped replay identifiers, and distinguish case lookup, calendar rollback and closure. They allow multiple artifacts and tests per rule and require a callable interface or replacement for bridge links. | The detailed design distinguishes source behavior, accepted target changes and cases that still need test evidence (`e2f7481d66`, `2d2185573d`, `a460dde44c`, `da5f7ac9c4`). The schedule update was expressly limited to preserving these tables. | **T6.** Review the original contract refinements; keep unresolved wire and deployed choices in the appendix. |
| Use the preliminary measurements only until the committed analysis is available. | The [analysis](blueprint/analysis/method.md#frozen-results-without-a-csv) excludes two additional third-party Java files, excludes 17 external wildcard imports from the graph, and counts 340 within Wave 1 rather than 425 including the sample. REST remains 663 operations, classified by response rather than Java return type. | The plan gives precedence to source-derived counts. The Wave 1 calculation separates sample links, and a handler’s Java type does not establish the HTTP response shape. | None. The committed measurements govern. |
| Start with the 49-item and 15-case planning reads and use the Technical Specification domain label. | The [backlog](blueprint/analysis/sample-plan.csv) has 65 items; the [case register](blueprint/documentation/data/4-parity-cases.csv) has 25 planned cases. The two proof items are below the three-item expectation. The [scope table](blueprint/documentation/5-implementation-plan.md#defined-scope-of-delivery) uses **Case management**, not **Case Management**. | The backlog and test register cover additional source-backed effects and read/replay edge cases. The scope uses the prescribed catalog label. | None. The proof scope, expectation and future cases remain distinct. |
| Show the Complaints relationships within the figure’s node limit. | The [entity inventory](blueprint/documentation/2-business-rules-security-and-data.md#data-and-content-model-inventory) lists two facts not drawn: the file-version repository object ID and the object association’s parent and target pointers. | The node cap permits grouping; the inventory retains both facts. | None. Read the figure with its inventory. |
| Write customer documents in declarative voice. | [Target design](blueprint/documentation/3-target-design.md) has 90 verb-first replacement cells, four comparable inbound labels and 14 verb-first function labels. Six chart-source descriptions and the [acceptance](blueprint/documentation/data/4-acceptance-criteria.csv) and [gap](blueprint/documentation/data/3-complaints-gaps.csv) CSVs also use directive wording. | The plan does not settle whether operation labels, unpublished descriptions or supporting data are prose. | Set the wording policy in section 3. Review AC-01, AC-04, AC-08, AC-13, AC-17, AC-33, AC-34 and AC-37 in the acceptance CSV. |

# 5. Run It

From a fresh checkout, open the [four Markdown/PDF pairs](blueprint/documentation/) and their linked CSVs. The PDFs are ready to read. There is no application to start, no project environment variable or credential to set, and no database, container, ServiceNow instance or ATF run needed for this package.

For the checks below, install Bash, Git 2.56.1, Pandoc 3.14, Node.js 22.23.5, Mermaid CLI 12.2.0 with Mermaid 12.4.1 and Puppeteer 25.19.0, Chrome 159.0.8154.58, Python 3.12.3 with `vl-convert-python` 1.9.0.post1 (Vega-Lite 5.21), and Poppler 24.02.0. Set `DOC_TOOLS` to the installed documentation toolchain prefix, with `config/puppeteer.json` pointing to host Chrome. Set `PRIVATE_SCRATCH` to an existing private writable directory. The commands use that directory for temporary HTML, images, caches and tag text.

Run from the checkout root in Bash:

```bash
set -euo pipefail
: "${DOC_TOOLS:?Set DOC_TOOLS to the installed documentation toolchain}"
: "${PRIVATE_SCRATCH:?Set PRIVATE_SCRATCH to a private writable directory}"
R=$(pwd -P)
W=$(mktemp -d "$PRIVATE_SCRATCH/blueprint-preview.XXXXXX")
trap 'rm -rf -- "$W"' EXIT
mkdir -p "$W"/{tmp,home,cache,config,run}
chmod 700 "$W/run"
export PATH="$DOC_TOOLS/node-v22.23.5-linux-x64/bin:$PATH" CI=true PYTHONDONTWRITEBYTECODE=1
export HOME="$W/home" TMPDIR="$W/tmp" XDG_CACHE_HOME="$W/cache" XDG_CONFIG_HOME="$W/config" XDG_RUNTIME_DIR="$W/run"
export NPM_CONFIG_CACHE="$W/cache/npm" PIP_CACHE_DIR="$W/cache/pip"
pop() { local exe=$1; shift; LD_LIBRARY_PATH="$DOC_TOOLS/poppler/usr/lib/x86_64-linux-gnu" "$DOC_TOOLS/poppler/usr/bin/$exe" "$@"; }
git status --porcelain
git diff --check cda48134fe..HEAD
git diff --name-status ba22b3b485..HEAD
for F in blueprint/documentation/[2-5]-*.md; do
  P=${F%.md}.pdf
  "$DOC_TOOLS/pandoc-3.14/bin/pandoc" "$F" -f gfm -t html5 -s --fail-if-warnings \
    --metadata pagetitle="$(head -1 "$F" | cut -c3-)" -o "$W/${F##*/}.html"
  pop pdfinfo "$P" | grep -E '^(Title|Tagged|Pages|Page size):'
  pop pdfinfo -struct-text "$P" > "$W/tagged.txt" 2> "$W/tagged.err"
  if grep -qF 'Evidence limits.' "$W/tagged.txt" && ! grep -q '(Strong)' "$W/tagged.err"; then
    printf '%s: tagged emphasis present\n' "$P"
  else
    printf '%s: tagged emphasis incomplete\n' "$P"
  fi
done
(cd "$W" && TMPDIR=/proc/self/cwd/tmp timeout 90 "$DOC_TOOLS/node_modules/.bin/mmdc" \
  -p "$DOC_TOOLS/config/puppeteer.json" -i "$R/blueprint/documentation/charts/3-changed-request.mmd" \
  -o "$W/3-changed-request.png" -b white -s 2)
cmp blueprint/documentation/charts/3-changed-request.png "$W/3-changed-request.png"
"$DOC_TOOLS/venv/bin/python" - <<'PY'
import json
from pathlib import Path
import vl_convert
for spec in sorted(Path('blueprint/documentation/charts').glob('*.vl.json')):
    output = vl_convert.vegalite_to_png(json.loads(spec.read_text()), vl_version='5.21', scale=2)
    png = spec.with_name(spec.name.replace('.vl.json', '.png'))
    if output != png.read_bytes():
        raise SystemExit(f'Render differs: {png}')
    print(f'Matches: {png}')
PY
```

On `6334c42f62`, Git reports a clean checkout and 13 changed schedule paths against `ba22b3b485`. The PDFs are tagged US Letter; the tag probe identifies the incomplete emphasis from T1. The Mermaid comparison exits silently and all ten Vega-Lite checks print `Matches`. This is a preview and spot check, not the full publication gate. For an exact reprint, complete T4 and use pikepdf 10.19.0 with the print-copy and stylesheet helpers to restore the same layout, tags and metadata before validating the four PDFs. A generic Pandoc preview is not the print source.
