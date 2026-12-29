# Schedule basis

Internal calculation record for the ArkCase codebase comparison. Figures here are inputs to the Implementation plan, not release commitments or evidence of completed parity.

## Benchmark inputs and provenance

**Same scope, different approach.** Without Blitzy models an AI-accelerated integrator; With Blitzy models autonomous system-level transformation. Both include static code and configuration extraction, table and access-control normalization, replacement with platform primitives, module translation, and automated dual-execution parity. Neither includes instance provisioning or licensing, security authorization or penetration testing, user acceptance gates, live transfer or cutover, or hosting.

**Frozen source.** The [analysis method](../analysis/method.md) fixes ArkCase source at `cda48134fe489ce6297030264da0abe886d58b7b`. Counts come from [module sizes](../analysis/size-by-module.csv); the wave order uses [module dependencies](../analysis/module-dependencies.csv). Links between owners count static references, not calls. The root POM (lines 187–196), Complaints plugin POM (lines 10–17) and close-complaint form POM (lines 12–15) establish lineage, not a second measurement. The [benchmark ledger](data/benchmark.csv) records inputs and their evidence classes; the other three ledgers are checked against the calculations below.

| Measured scope | Modules | Source files | Nonblank lines |
| --- | ---: | ---: | ---: |
| ArkCase estate, E | 143 | 5,977 | 646,571 |
| Complaints plugin | 1 | 118 | 14,024 |
| Close-complaint form | 1 | 10 | 1,080 |
| Complaints, C | 2 | 128 | 15,104 |
| Estate outside the sample, E − C | 141 | 5,849 | 631,467 |
| Benchmark proxy, B | 8 | 844 | 97,421 |

The 79 files in the Complaints screen subtree belong to `acm-standard-applications/arkcase`. They are already in E and are not added to C. The frozen schema union contains **199 declared table names and 2,080 column declarations** across database branches, not a deployed count. The two repository types are `cmis:folder` and `cmis:document`; neither is a file extension. The deployed schema is not stated in the plan.

**Benchmark identity.** The reference is the `x_casemgmt` proof of concept for cases, tasks, parties, roles and access, a public portal, and dashboards. It is not PS-01. The eight selected module sizes are measured; their coverage of the benchmark is inferred.

| Module | Basis for inclusion | Files | Lines |
| --- | --- | ---: | ---: |
| `acm-case-file-plugin` | Named | 162 | 17,140 |
| `acm-task-plugin` | Named | 90 | 15,738 |
| `acm-person-plugin` | Named | 144 | 17,227 |
| `acm-service-users` | Named | 174 | 20,927 |
| `acm-admin-plugin` | Named | 119 | 11,574 |
| `acm-service-portal-gateway` | Named | 46 | 3,854 |
| `acm-dashboard-plugin` | Dashboard aggregate proxy | 76 | 6,898 |
| `acm-report-plugin` | Report aggregate proxy | 33 | 4,063 |
| **Total** | **Six named owners and two proxies** | **844** | **97,421** |

For the Pentaho/Solr aggregates, the dashboard plugin exposes dashboard configuration and role-based widgets (`GetDashboardConfigAPIController.java:59–74`, `GetWidgetsByUserRolesAPIController.java:57–84`). The report plugin wires the report service to Pentaho and Solr and wires scheduling and output collection (`acm-report-plugin/src/main/resources/spring/spring-library-report.xml:10–16,49–64`). These static facts explain the proxy choices; they do not prove coverage. Report definition files are excluded from the interpretation because the proof of concept rebuilt report views.

**Historic provenance.** The branch name `origin/blitzy-7871c364-a98a-4b0b-9eda-3e6a8571a6d2` identifies the historical benchmark. Git reads the cited files at the pinned commit `89e76760599fb9a4320244d58303d93a86e54332` with `git show <commit>:<path>`, without checking out or merging the branch or the commit.

| Cited object and lines | Recorded content |
| --- | --- |
| `blitzy/documentation/Project Guide.md:18–30` | 833 person-hours total: 783 completed plus 50 remaining. All completed hours are labeled autonomous; none are manual. |
| `blitzy/documentation/Project Guide.md:43–54` | Open-work split by owner: platform engineer 8 + 12 = 20, security administrator 16 and product owner 5 + 4 + 5 = 14 person-hours. |
| `servicenow-case-management-poc/README.md:852–858` | Six named modules and a reference to Pentaho/Solr aggregates for dashboards and reports. |
| `servicenow-case-management-poc/tables/x_casemgmt_case.xml:168`, `x_casemgmt_case_task.xml:218`, `x_casemgmt_case_party.xml:222` | The three benchmark tables extend no platform table: each `super_class` element is empty. |

The target differs by design: `x_arkcase_complaint` is proposed to extend the platform customer service case table, which extends task (ADR-002). The model uses **833 and 50 person-hours per slice** for Without and With Blitzy, respectively. Those rates are inferred from the benchmark record; they are not measured approach-specific rates. The assumed calendar is **2 + 8 + 5 = 15 days**, four parallel wave pipelines and **21 days per nominal step**. The record supplies no measured elapsed duration, observed pipeline throughput or phase basis.

## Slice arithmetic and reconciliation

Use the [benchmark ledger](data/benchmark.csv) `name` keys `estate_lines` for E, `complaints_lines` for C and `benchmark_lines` for B. Size the sample and the residual estate separately. `ceil(15,104 / 97,421) = ceil(0.155038…) = 1` Complaints slice. `ceil((646,571 − 15,104) / 97,421) = ceil(6.481836565…) = 7` remaining equivalents. This gives **8** in all. There is one measured size basis; no low or high cases are implied. Only a change to the measured source scope of Complaints changes its numerator. The number of PS-01 items does not.

**Wave construction.** Put Case management first; then repeatedly choose the unplaced domain with the fewest outgoing reference occurrences to other unplaced domains. Break ties by lowest feature ID, with the Shared platform roll-up last on a tie. Rank modules within each domain by weighted inbound references, highest first; use the full owner path for ties. Set aside the two Complaints owners before accumulating lines. Close each wave when adjacent domains reach 97,421 lines; attach the leftover domains to the last wave. The threshold is a planning choice, not a minimum proved by the benchmark.

Use the `Gate | Domains | Modules | Files | Lines` table under [Domain order, waves and coexistence](../analysis/method.md#domain-order-waves-and-coexistence) for frozen membership and totals. Join the `Module` owner paths in the [Module order within domains](../analysis/method.md#module-order-within-domains) table to [size-by-module.csv](../analysis/size-by-module.csv) on `module` and sum `source_files` and `lines` by `Gate`. Join both `from_module` and `to_module` in [module-dependencies.csv](../analysis/module-dependencies.csv) to the same owner keys, and sum `references` for domain order and the reference-count reconciliation below.

For each wave's joined lines `L`, calculate the exact share `7 × L / 631,467`. Allocate each whole part first; award the two remaining equivalents to the largest fractions, Wave 4 then Wave 3. Round shares to two decimals for display only. The Complaints sample has no residual share and is excluded from the total.

| Wave | Domains in order | Modules | Files | Lines | Exact share | Share, rounded | Whole part | Exact fraction | Allocated |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Sample | Complaints | 2 | 128 | 15,104 | n/a | n/a | n/a | n/a | 1 (separate) |
| 1 | Case management (other modules), External request integration, Discovery, Oversight, Operational visibility, Case support, Reference data | 34 | 953 | 99,596 | 697,172 / 631,467 | 1.10 | 1 | 65,705 / 631,467 | 1 |
| 2 | Shared platform (roll-up) | 55 | 2,298 | 212,803 | 1,489,621 / 631,467 | 2.36 | 2 | 226,687 / 631,467 | 2 |
| 3 | Access administration, Content management | 35 | 1,313 | 151,213 | 1,058,491 / 631,467 | 1.68 | 1 | 427,024 / 631,467 | 2 |
| 4 | Work management, Privacy/SAR extension, Financial support, U.S. Government FOIA extension | 17 | 1,285 | 167,855 | 1,174,985 / 631,467 | 1.86 | 1 | 543,518 / 631,467 | 2 |
| **Total** | **Residual estate** | **141** | **5,849** | **631,467** | **7** | **7.00** | **5** | **2** | **7** |

**Planning-read reconciliation.** The frozen estate, back end and Wave 3 each have two fewer files and 2,232 fewer nonblank lines than the planning reads after excluding two third-party Java files. Wave membership and slice allocations are unchanged. The frozen graph counts 340 cross-domain references inside Wave 1 after the sample is set aside. The planning read of 425 also included 85 between the sample and Wave 1. See the `Complaints backlog` record under “Source size and mechanism totals” in the analysis method; BL-001 and BL-002 remain the two selected T1 items. Reference and backlog counts do not enter the slice calculations.

**Display arithmetic.** Show the recorded benchmark inputs of 833, 783 and 50 unrounded as ~833, ~783 and ~50. Round an independently extrapolated row to the nearest 50 below 10,000, or to the nearest 100 from 10,000, and prefix `~`. In [phase-sizing.csv](data/phase-sizing.csv), sum exact `translation_hours` and the displayed sized amounts in `person_hours` separately by approach. Subtract displayed With from Without for the saving; divide by displayed Without and round to a whole percent. Unknown fixed effort is not part of either total or its savings percentage.

| Approach | Exact sum of sized phase products | Exact total rounded independently | Sum of displayed phase rows | Displayed sum minus exact total |
| --- | ---: | ---: | ---: | ---: |
| Without Blitzy | 6,664 | ~6,650 | ~6,700 | +36 |
| With Blitzy | 400 | ~400 | ~400 | 0 |

The Without Blitzy displayed total is 50 above the independently rounded aggregate. The benchmark comparison uses the recorded ~783 completed hours as the saving per slice. Full Complaints gives `1 × 783 = 783`, rounded to ~800; this equals P2's displayed `850 − 50 = 800`, so the gap is zero. If scope changes and these two display calculations diverge, use the P2 displayed saving for both first-project uses and record the gap.

## Without Blitzy phase sizing

The [phase ledger](data/phase-sizing.csv) has one row per phase and approach. Multiply 833 by the sized slice count in P2 and P3 only. No phase basis supports the fixed work or any Without Blitzy timeline. An unsized phase has no translation product, not zero effort.

| Phase | Slice equivalents | Exact translation hours | Displayed engineering effort | Fixed hours | Start, finish and elapsed time |
| --- | ---: | ---: | --- | --- | --- |
| P1 Discovery and target platform design | 0 | not sized | to be verified | to be verified | to be verified |
| P2 Core platform foundation and Complaints app | 1 | 833 | ~850 plus fixed work to be verified | to be verified | to be verified |
| P3 Domain waves and later modules | 7 | 5,831 | ~5,850 plus fixed work to be verified | to be verified | to be verified |
| P4 Automated parity and data tooling | 0 | not sized | to be verified | to be verified | to be verified |
| **Total** | **8** | **6,664** | **~6,700 plus fixed work to be verified** | **to be verified** | **to be verified** |

## With Blitzy phase sizing and cycles

Apply 50 per sized slice in P2 and P3. Day 0 is the start of **changed-code work**. P1 and the pre-PS-01 foundation are outside this clock. The foundation includes environment setup, platform case and task tables, access roles and recorded current behavior. The duration of each prerequisite and the finish from notice to proceed are **to be verified**. Keep all first-project slice hours in P2, including its initial reverse engineering.

| Phase | Slice equivalents | Exact translation hours | Displayed engineering effort | Fixed hours | Changed-code calendar |
| --- | ---: | ---: | --- | --- | --- |
| P1 Discovery and target platform design | 0 | not sized | to be verified | to be verified | to be verified; before Day 0 |
| P2 Core platform foundation and Complaints app | 1 | 50 | ~50 plus fixed work to be verified | to be verified | Day 0 to Day 15 (Weeks 0 to 2.1), conditional; pre-slice duration to be verified |
| P3 Domain waves and later modules | 7 | 350 | ~350 plus fixed work to be verified | to be verified | Nominal wave translation only: Day 15 boundary to Day 45 (Weeks 2.1 to 6.4), 30 days (1.0 months), conditional on M-03 and timely wave entries and exits; actual wave span, M-04 finish and full P3 finish to be verified |
| P4 Automated parity and data tooling | 0 | not sized | to be verified | to be verified | to be verified; nominal step 4 only |
| **Total** | **8** | **400** | **~400 plus fixed work to be verified** | **to be verified** | **to be verified** |

P2 consumes work Days 1 to 15. If measured Complaints scope needs more slices, pipeline the stages and add eight days per additional slice, the length of the longest stage. Recheck the gate calendar before using any recalculated finish.

The phase ledger's P3 offsets and 1.0 months describe 30 nominal days of wave translation only: two 15-day cycles, with work on Days 16 to 45. Day 16 work requires the M-03 release on test with passing ATF by the Day 15 boundary. Each wave enters in order only when a pipeline is free and a bridge or replacement is ready for each open link. Plan a link of unresolved kind as a bridge until its kind is confirmed. Day 45 is the nominal M-04 finish only if every wave enters and exits on schedule. It does not date M-05, M-06 or the full P3 finish.

| Work | Planned workdays | Pipeline allocation | Steps touched |
| --- | --- | --- | --- |
| Complaints, all three passes | 1 to 15 | First-project slice, with serial gates | 1 |
| Cycle 1 | 16 to 30 | Wave 1: 1; Wave 2: 2; Wave 3: 1 | 1 to 2 |
| Cycle 2 | 31 to 45 | Wave 3: 1; Wave 4: 2; one free | 2 to 3 |
| Cross-cutting and test data tooling/reconciliation | to be verified | Not sized | 1 to 3, conditional |
| Whole-system parity and cutover readiness | to be verified | Not sized | 4, conditional |

**Conversion and chart spans.** Divide days by 7 for weeks or by 30.4 for months. Show weeks below three months, months to one decimal otherwise, and the quarter from Month 12 (`ceil(month / 3)`). Day 15 is Week 2.1 (0.5 months); the nominal 30-day P3 wave span is 1.0 months. Day 45 is Week 6.4 (Month 1.5 cumulative), the conditional M-04 label. On 21-day steps, Waves 1 and 2 touch steps 1 to 2, Wave 3 touches 1 to 3, and Wave 4 touches 2 to 3. The sequencing chart uses step numbers only; its roadmap counterpart gives the step length. The four-step grid is nominal and does not compute a P4 finish or live retirement date.

## Milestone finishes and cumulative savings

**Promotion gate.** Follow development, test, then production. An exit needs promotion to test, a passing Automated Test Framework (ATF) run on test, and readiness for production promotion. Later entries cite the preceding test release and ATF result. ATF never runs on production. The initial entry instead requires all three instances, ATF enabled on test, and an empty application promoted along the path. Production approval and customer acceptance are not timed codebase dependencies.

**First slice.** M-01 and S-01 precede step 1; S-01 records current Complaints behavior. Days 3 to 10 may write code for all three passes. A pass enters only when its gate permits promotion to test. Days 11 to 15 contain three serial test ATF and harness gate runs: S-02/M-02 for PS-01; S-03 for the remaining reads; then S-04/M-03 for writes, workflows and interfaces, with a role-based access check. No run length or individual gate finish is measured. If the runs do not fit, preserve their order, move dependent finishes, and mark any finish that cannot be supported by sequencing **to be verified**.

The [milestone ledger](data/milestone-finishes.csv) supplies the step, paired finish and criterion rows. Only M-02, M-03 and M-04 have conditional or planned offsets. The cumulative savings below come from paired displayed phase rows, not from allocating effort to individual gates.

| Milestone | Canonical step | With Blitzy changed-code finish | Without Blitzy finish | Exit basis | Cumulative saving on sized hours |
| --- | --- | --- | --- | --- | --- |
| M-01 | Before step 1; no computed step | to be verified | to be verified | Platform approach recorded and current system cataloged. | to be verified |
| M-02 | 1 | Day 15 (Week 2.1), first-slice upper bound only if all three serial gates fit Days 11 to 15 | to be verified | Foundation application on test; PS-01 cases reach expected classes. | to be verified |
| M-03 | 1 | Day 15 (Week 2.1), first-slice upper bound only if all three serial gates fit Days 11 to 15 | to be verified | First project complete: all three passes close in order and role checks pass. | ~800 |
| M-04 | 3 | Day 45 (Week 6.4, Month 1.5), nominal if M-03 and the wave entry and exit gates fit the plan; actual finish to be verified | to be verified | Each wave module passes its recorded cases; a bridge or replacement is ready for each open link at entry. | ~6,300 |
| M-05 | 3 | to be verified | to be verified | Start per interface after its first caller passes its code gate on test with a passing ATF result. Require recorded passing test evidence for the planned changes to roles, integrations, notifications and reporting. Require a caller list showing that no caller of a replaced interface remains on ArkCase. Exit after promotion from development to test, passing ATF on test and readiness to promote to production. | ~6,300 on sized work, plus work to be verified |
| M-06 | 3 | to be verified | to be verified | Each module's code gate precedes accepted tooling and reconciliation of record, field and attachment counts and checksums on test data. No live transfer or change of system of record. | ~6,300 on sized work, plus work to be verified |
| M-07 | 4 | to be verified | to be verified | Whole-system parity passes after M-04, M-05 and M-06. | ~6,300 on sized work, plus work to be verified |
| M-08 | 4 | to be verified | to be verified | Codebase ready for cutover after M-07. Live transfer and retirement by case type follow outside the schedule. | ~6,300 on sized work, plus work to be verified |

M-02 and M-03 share a planning ceiling, not a finish date or a simultaneous exit. M-04's offset is `15 + 2 × 15 = 45` days; it does not size M-05 or M-06. M-05 to M-08 remain in their steps by order only. Keep the same M IDs and steps in both charts, the milestone catalog and the paired comparison. Only the sequencing view adds S-01 to S-04; S-01 stays outside the grid.

**Milestone-to-effort crosswalk.** Match the milestone ID in the milestone ledger to its phase in the phase ledger. Use the exact workstream ledger labels below to identify the effort scope; a match does not assign hours to the gate.

| Milestone | Phase | Workstream ledger labels | Effort treatment |
| --- | --- | --- | --- |
| M-01 | P1 | None dedicated | Discovery and design are unsized. |
| M-02 | P2 | `Proof slice` | Unsized child. Do not assign the Complaints parent hours to this gate; the pre-slice foundation is also unsized. |
| No program milestone | P2 | `Complaints, first pass` | Unsized child for the remaining read-only functions. |
| M-03 | P2 | `Complaints, all three passes`; `Complaints, remainder` | The parent covers all sized Complaints translation, not just the remainder. The remainder is an unsized child. |
| M-04 | P3 | `Wave 1`; `Wave 2`; `Wave 3`; `Wave 4`; `Rounding, wave rows to the P3 row` | The four waves cover all sized P3 translation. Use the rounding row only to reconcile their displayed sum to P3; it is not labor. |
| M-05 | P3 | `Interfaces` | Partial and unsized. The row does not size the full cross-cutting scope, which also includes roles, notifications and reporting. |
| M-06 | P3 | `Data tooling` | Partial and unsized. No dedicated row sizes test-data reconciliation. |
| M-07 | P4 | None dedicated | Whole-system parity effort is to be verified; cumulative savings do not size it. |
| M-08 | P4 | None dedicated | Cutover-readiness effort is to be verified; cumulative savings do not size it. |

The three Complaints child rows sit under the sized parent. They have no separate effort allocation and do not enter the sums. `Recording and expert input`, `Technical governance` and `Automated parity review` are separately unsized, with no basis to assign them exclusively to a phase or milestone. `Total` rolls up sized P2 and P3 work. Neither that row nor cumulative milestone savings represent additional labor or savings to add to their components.

## Exact and displayed workstream arithmetic

The [workstream ledger](data/workstream-hours.csv) holds displayed values. Exact products below apply only to independently sized work; unsized rows do not enter the sums. Do not split the Complaints parent across its three passes. Their item counts do not measure effort.

| Workstream | Exact Without | Exact With | Displayed Without | Displayed With | Displayed saving | Sizing basis |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Complaints, all three passes | 833 | 50 | ~850 | ~50 | ~800 | 1 slice |
| Proof slice | to be verified | to be verified | to be verified | to be verified | to be verified | Part of Complaints; no separate effort basis |
| Complaints, first pass | to be verified | to be verified | to be verified | to be verified | to be verified | Part of Complaints; no separate effort basis |
| Complaints, remainder | to be verified | to be verified | to be verified | to be verified | to be verified | Part of Complaints; no separate effort basis |
| Wave 1 | 833 | 50 | ~850 | ~50 | ~800 | 1 equivalent |
| Wave 2 | 1,666 | 100 | ~1,650 | ~100 | ~1,550 | 2 equivalents |
| Wave 3 | 1,666 | 100 | ~1,650 | ~100 | ~1,550 | 2 equivalents |
| Wave 4 | 1,666 | 100 | ~1,650 | ~100 | ~1,550 | 2 equivalents |
| Rounding, wave rows to the P3 row | 0 | 0 | ~50 | 0 | ~50 | P3 display less sum of displayed wave rows |
| Interfaces | to be verified | to be verified | to be verified | to be verified | to be verified | Waits for callers per interface |
| Recording and expert input | to be verified | to be verified | to be verified | to be verified | to be verified | Waits for customer access |
| Technical governance | to be verified | to be verified | to be verified | to be verified | to be verified | Waits for phase basis for architecture, security and release reviews |
| Automated parity review | to be verified | to be verified | to be verified | to be verified | to be verified | Waits for a phase basis |
| Data tooling | to be verified | to be verified | to be verified | to be verified | to be verified | Waits for content volumes |
| **Total** | **6,664** | **400** | **~6,700 plus fixed work to be verified** | **~400 plus fixed work to be verified** | **~6,300 on sized hours only** | **Sized rows only; fixed work to be verified** |

**Exact P3 check:** `833 + 3 × 1,666 = 5,831`; `50 + 3 × 100 = 350`. **Display check:** `5,850 − (850 + 3 × 1,650) = 50`; `350 − (50 + 3 × 100) = 0`. The zero is a known rounding difference, not an estimate of fixed work. Adding the corrected wave sum and the Complaints parent gives the displayed totals, with no unsized rows in the sums.

| Comparison | Displayed difference | Percentage basis | Displayed percentage |
| --- | ---: | ---: | ---: |
| Recorded benchmark inputs | ~783 | 783 / 833 | 94% |
| P2 and full Complaints | ~800 | 800 / 850 | 94% |
| P3 sized translation | ~5,500 | 5,500 / 5,850 | 94% |
| Total sized translation | ~6,300 | 6,300 / 6,700 | 94% |

These are savings on sized work only. A time saving or time-compression percentage is **to be verified** while either approach's comparable finish is unsized.

## First-project slice and pod arithmetic

**Benchmark slice execution:** The [benchmark ledger](data/benchmark.csv) uses recorded completed work (`benchmark_recorded_completed_hours`, ~783) as the saving per slice in the benchmark comparison. For Complaints translation, use the inferred rates `without_blitzy_hours_per_slice` (833, from `benchmark_recorded_total_hours`) and `with_blitzy_hours_per_slice` (50, from `benchmark_recorded_open_hours`). One slice covers all Complaints source lines; the extrapolated package saving is ~800 sized hours, not a role or pass estimate.

| Assumed stage | Benchmark `name` key | Days | Length | Codebase work |
| --- | --- | --- | ---: | --- |
| Reverse engineering | `benchmark_reverse_engineering_days` | 1 to 2 | 2 days | Work from the frozen rule, workflow and interface inventory and define the recorded cases. S-01 remains a prior prerequisite. |
| Target code completion | `benchmark_target_code_completion_days` | 3 to 10 | 8 days | Complete tables, rules, flows, access controls, REST resources and pages; coding does not enter a later pass. |
| Platform build and parity closure | `benchmark_platform_build_and_parity_days` | 11 to 15 | 5 days | Close PS-01, remaining reads and then write/workflow/interface gates with ATF and harness replay; include the bridge in the final pass. |
| **Total** | `benchmark_planning_days` | **1 to 15** | **15 days** | **First-slice planning span; gate-run fit is to be verified.** |

| Verification pod role | Benchmark `name` key | Benchmark open work (recorded) | Complaints role hours |
| --- | --- | ---: | --- |
| Platform engineer | `benchmark_open_platform_engineer_hours` | 20 | to be verified |
| Security administrator | `benchmark_open_security_administrator_hours` | 16 | to be verified |
| Product owner | `benchmark_open_product_owner_hours` | 14 | to be verified |
| **Total** | `benchmark_recorded_open_hours` | **50** | **~50 sized plus fixed work to be verified** |

The benchmark role split adds to `20 + 16 + 14 = 50`; it is not a basis for splitting Complaints work or for inferring staffing. Use the With Blitzy P1 and P2 rows of [phase-sizing.csv](data/phase-sizing.csv) for the Complaints pod total. P1 contributes no sized product and remains unsized; P2 contributes `1 × 50 = 50`. The same Without Blitzy scope has ~850 sized hours plus fixed work to be verified, and its duration is to be verified. The pod spans the plan through the conditional M-03 Week 2.1 offset; M-01 work is outside the changed-code clock and has no computed finish.

## Questions for human judgment

| Missing input or decision | Dependent values and handling |
| --- | --- |
| Benchmark elapsed duration (`benchmark_elapsed_days`) | The assumed 2/8/5 calendar days give P2 its 15-day changed-code span. Day 15 is an upper bound for M-02 and M-03 only if all three serial test ATF and harness gates fit Days 11 to 15 in order. The same 15 days per wave cycle underpin the 30-day P3 wave span and the Day 45 M-04 offset. Benchmark elapsed time, actual gate days and unsupported dependent finishes are to be verified. |
| Benchmark proxy coverage (`benchmark_scope_coverage`) | The measured 97,421 lines are the denominator for the one Complaints slice and the seven remaining equivalents allocated by wave. Using six named and two proxy modules to represent one comparable benchmark slice for both approaches is inferred. Coverage is to be verified; the calculated equivalents do not establish comparable scope. |
| Transferability of benchmark labor rates | The inferred `without_blitzy_hours_per_slice` (833) and `with_blitzy_hours_per_slice` (50) support sized P2/P3, workstream and estate translation effort, displayed and cumulative sized savings, and the pod's ~50 sized hours. Actual rates, effort and savings are to be verified; the recorded hours are not measurements of either approach on Complaints or the remaining estate. |
| Effective pipeline capacity (`parallel_pipelines`) | Four assumed concurrent pipelines let seven equivalents fit the two planned 15-day wave cycles. The P3 wave span and Day 45 M-04 offset also require M-03 on test with passing ATF by Day 15, a free pipeline in wave order, a bridge or replacement ready for each open link at entry, and timely wave exits. Effective capacity and actual wave timing are to be verified. |
| Phase basis for both approaches | All fixed hours, full effort totals and any full-effort savings remain to be verified. Includes governance and parity review; does not replace the sized translation figures. |
| Without Blitzy calendar basis | All phase spans, milestones M-01 through M-08, comparable time savings and time-compression percentages are to be verified. |
| P1 duration and pre-PS-01 foundation duration, including recording S-01 | Both spans, M-01's finish and all notice-to-proceed finishes are to be verified. They are prerequisites, not Day 0 work and not zero. |
| Lengths and fit of three serial test ATF and harness runs | Individual gate finishes are to be verified. The record does not establish that S-02/M-02, S-03 and S-04/M-03 fit Days 11 to 15. Preserve order; unsupported conflicting finishes, including dependent wave offsets, are to be verified. |
| Wave-entry bridge or replacement readiness for each open link, including in-process links that need a target interface | Readiness at each planned wave entry is to be verified. A late bridge or replacement can move the P3 wave span and M-04, M-07 and M-08 finishes even if M-03 fits Day 15. The actual wave span and those finishes are to be verified. |
| Complaints pass and role effort splits | The three pass rows and all role hours are to be verified. Keep the measured scope and sized parent total separate from these unmeasured splits. |
| Caller code-gate readiness, replacement of remaining ArkCase callers and cross-cutting timing basis | Per-interface effort and the M-05, full P3, M-07 and M-08 finishes are to be verified. Cross-cutting starts per interface after its first caller passes its code gate on test. M-05 requires recorded passing test evidence for the planned changes to roles, integrations, notifications and reporting. It also requires a caller list showing that no caller of a replaced interface remains on ArkCase. |
| Customer access | Recording/expert-input effort is to be verified; it depends on access to people and source behavior. |
| Content volumes, deployed schema and customer configuration | Effort for data tooling and reconciliation is to be verified, as are the M-06, full P3, M-07 and M-08 finishes. M-06 requires accepted tooling and reconciliation of record, field and attachment counts and checksums on test data. The declaration union cannot establish deployment or attachment volumes. |
| P4 basis and readiness work | P4 span, M-07 and M-08 finishes and finish from notice to proceed are to be verified. Test readiness does not date live transfer or retirement. |
| Staffing | to be verified. No staffing estimate follows from four pipelines or the benchmark's role hours; leave all phase-ledger `fte` cells blank. |

M-04 marks completion of all four waves, not full P3, which also waits for M-05 and M-06. M-07 waits for all three milestones, and M-08 waits for M-07.

**Sequencing decision.** The derived spans fit the canonical steps only under the stated assumptions. Verify that the three first-slice exits fit the final stage and that each wave can enter and exit on schedule. Do not move any canonical ID, step or gate to make a finish fit. Mark an incompatible finish **to be verified** and report the dependency in the PR even if the arithmetic passes.

**Forward handoff.** This record and the four linked CSVs supply Document 5's schedule sections and charts. Use the milestone ledger for the finish comparison. Use the milestone-to-effort crosswalk in Document 5's effort outputs to distinguish sized scope from partial and unsized work and to avoid double counting. Take the paired effort chart's rows and figures from the workstream ledger. Carry the entry gates into the planned P3 phase table span and the M-04 finish in the milestone catalog and finish comparison. The Day 15 boundary and Day 16 work entry require the M-03 release on test with passing ATF by Day 15, a free pipeline in wave order, and a bridge or replacement ready for each open link. Show 30 days (1.0 months) for nominal wave translation only and Day 45 as the nominal M-04 changed-code offset. Both depend on timely wave entries and exits. Keep the actual wave span, full P3 finish and actual M-04, M-07 and M-08 finishes **to be verified**. Reconcile the two step charts, the catalog and the comparison against canonical sequencing before finalizing Document 5. Do not name or link the calculation record or its four CSVs in the customer Markdown, charts, appendix or PDF. The schedule files belong in the separate `Add schedule basis` package commit after Document 5.
