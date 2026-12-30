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

| Cited object and lines | Evidence and interpretation |
| --- | --- |
| `blitzy/documentation/Project Guide.md:18–30` | Recorded total of 833 person-hours: 783 completed plus 50 remaining. All completed hours are labeled autonomous; none are manual. |
| `blitzy/documentation/Project Guide.md:49–54` | The Guide gives an owner and an ETA for each open issue but states no role split. Summing ETA hours by owner gives 8 + 12 = 20 for the platform engineer, 16 for the security administrator and 5 + 4 + 5 = 14 for the product owner. |
| `servicenow-case-management-poc/README.md:852–858` | Six named modules and a reference to Pentaho/Solr aggregates for dashboards and reports. |
| `servicenow-case-management-poc/tables/x_casemgmt_case.xml:168`, `x_casemgmt_case_task.xml:218`, `x_casemgmt_case_party.xml:222` | The three benchmark tables extend no platform table: each `super_class` element is empty. |

The target differs by design: `x_arkcase_complaint` is proposed to extend the platform customer service case table, which extends task (ADR-002). The model uses **833 and 50 person-hours per slice** for Without and With Blitzy, respectively. Those rates are inferred from the benchmark record; they are not measured approach-specific rates. The assumed calendar is **2 + 8 + 5 = 15 days**, four parallel wave pipelines and **21 days per nominal step**. The benchmark record supplies neither measured elapsed time nor observed pipeline throughput. The phase sizing below uses planning assumptions, not benchmark measurements.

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

**Display arithmetic.** Keep the recorded benchmark inputs as ~833, ~783 and ~50. Exact translation is slice equivalents × hours per slice and is stored in `translation_hours` for P2 and P3. Round extrapolated translation independently to the nearest 50 below 10,000 or 100 from 10,000. P2 displays ~850 and ~50; P3 displays ~5,850 and ~350. Translation is not ranged.

| Approach | Exact translation sum | Exact total rounded independently | Sum of displayed translation rows | Displayed sum minus exact total |
| --- | ---: | ---: | ---: | ---: |
| Without Blitzy | 6,664 | ~6,650 | ~6,700 | +36 |
| With Blitzy | 400 | ~400 | ~400 | 0 |

The Without Blitzy displayed translation sum is 50 above the independently rounded aggregate. The recorded benchmark saving is ~783 per slice. Full Complaints gives `1 × 783 = 783`, rounded to ~800, equal to P2's displayed translation difference `850 − 50 = 800`. If the scope changes and those calculations diverge, use P2's displayed translation difference for the package saving and record the gap. Neither figure is the saving on P1 and P2 combined.

## Without Blitzy phase sizing

The [phase ledger](data/phase-sizing.csv) records one row per phase, approach and case (low or high). Weekly capacity is team × 40 engineer hours per week; the Without Blitzy P3 team works in parallel pods. At each endpoint, add fixed hours to displayed translation hours to get phase person-hours. P1 and P4 have no translation allocation; all their hours are fixed. Total effort adds the displayed phase rows without further rounding.

**Fixed-work basis.** Discovery, setup, the parity harness and cutover readiness still need people under both approaches, so fixed work does not compress like translation. Blitzy produces the catalog, harness and recorded cases; people review and accept them. Its fixed effort is about 26% to 28% of the integrator's overall, from about a fifth in P1 to about two-fifths in P2 (38% to 43%). P1 and P4 scale with the estate of 143 modules and 646,571 lines (about 647,000). Without Blitzy, the high-to-low ratios are 1.67 to 1.75; With Blitzy, they are 1.67 to 2.00. P3 has the largest absolute spread (800 Without Blitzy hours). The benchmark's open 50 hours across three human roles show that review and acceptance remain when translation is automated.

**Calendar and rounding.** Without Blitzy, divide displayed phase hours by weekly capacity. The phases run in sequence from notice to proceed, including discovery and foundation work. Each start equals the preceding finish, and each finish adds the phase duration. Sum unrounded durations; round half up once for display, to one decimal. Use weeks when the range's high end is below 13 weeks. Otherwise divide both bounds by 52 ÷ 12 weeks per month (about 4.33) and show months. Ledger `weeks` and `months` show phase spans to nine decimal places; `start` and `finish` show the case endpoints from notice to proceed. Do not use rounded ledger spans or displayed durations as inputs to another sum.

| Phase | Slice equivalents | Displayed translation hours | Fixed hours (estimate) | Team | Weekly capacity (hours) | Person-hours (estimate) | Timeline (estimate) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| P1 Discovery and target platform design | 0 | 0 | ~600 to 1,000 | 3 | 120 | ~600 to 1,000 | 5.0 to 8.3 weeks (*cumulative: 5.0 to 8.3 weeks*) |
| P2 Core platform foundation and Complaints app | 1 | ~850 | ~400 to 700 | 5 | 200 | ~1,250 to 1,550 | 6.3 to 7.8 weeks (*cumulative: 2.6 to 3.7 months*) |
| P3 Domain waves and later modules | 7 | ~5,850 | ~1,200 to 2,000 | 10 | 400 | ~7,050 to 7,850 | 4.1 to 4.5 months (*cumulative: 6.7 to 8.2 months*) |
| P4 Automated parity and data tooling | 0 | 0 | ~800 to 1,400 | 6 | 240 | ~800 to 1,400 | 3.3 to 5.8 weeks (*cumulative: 7.4 to 9.6 months*) |
| **Total** | **8** | **~6,700** | **~3,000 to 5,100** | — | — | **~9,700 to 11,800** | **7.4 to 9.6 months** |

## With Blitzy phase sizing and cycles

Translation runs inside the benchmark calendar with fixed work alongside it. For each case use the longer of the benchmark span in weeks and fixed hours ÷ weekly capacity. Divide calendar days by seven: P2 has one 15-day run, P3 has two 15-day cycles, and P1 and P4 have no benchmark span. The P2 fixed range includes the pre-PS-01 foundation: environment setup, platform case and task tables, access roles and recorded current behavior.

| Phase | Slice equivalents | Displayed translation hours | Fixed hours (estimate) | Team | Weekly capacity (hours) | Person-hours (estimate) | Timeline (estimate) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| P1 Discovery and target platform design | 0 | 0 | ~120 to 240 | 3 | 120 | ~120 to 240 | 1.0 to 2.0 weeks (*cumulative: 1.0 to 2.0 weeks*) |
| P2 Core platform foundation and Complaints app | 1 | ~50 | ~150 to 300 | 3 | 120 | ~200 to 350 | 2.1 to 2.5 weeks (*cumulative: 3.1 to 4.5 weeks*) |
| P3 Domain waves and later modules | 7 | ~350 | ~300 to 500 | 3 | 120 | ~650 to 850 | 4.3 weeks (*cumulative: 7.4 to 8.8 weeks*) |
| P4 Automated parity and data tooling | 0 | 0 | ~200 to 400 | 3 | 120 | ~200 to 400 | 1.7 to 3.3 weeks (*cumulative: 9.1 to 12.1 weeks*) |
| **Total** | **8** | **~400** | **~770 to 1,440** | — | — | **~1,170 to 1,840** | **9.1 to 12.1 weeks** |

In P2, the 15-day calendar sets the low endpoint and the fixed work sets the high. P3 collapses to 4.3 weeks because two 15-day cycles exceed fixed work at both ends (2.5 to 4.2 weeks). If measured Complaints scope needs more slices, pipeline the stages and add eight days per extra slice, then recheck the gate calendar.

| Work | Benchmark span | Pipeline allocation | Steps touched |
| --- | --- | --- | --- |
| Complaints, all three passes | 15 days | First-project slice, with serial gates | 1 |
| Cycle 1 | 15 days | Wave 1: 1; Wave 2: 2; Wave 3: 1 | 1 to 2 |
| Cycle 2 | 15 days | Wave 3: 1; Wave 4: 2; one free | 2 to 3 |
| Cross-cutting and test data tooling/reconciliation | Inside P3 | No separate pipeline allocation | 1 to 3, conditional |
| Whole-system parity and cutover readiness | Inside P4 | No separate pipeline allocation | 4, conditional |

Wave work follows M-03 and its passing test ATF result. Each wave enters in order with a free pipeline and a bridge or replacement ready for each open link. Plan an unresolved link as a bridge until its kind is confirmed. In the nominal grid, Waves 1 and 2 touch steps 1 to 2, Wave 3 touches 1 to 3, and Wave 4 touches 2 to 3. The sequencing chart uses step numbers only; its roadmap counterpart gives the step length. The nominal grid does not date live retirement.

## Milestone finishes and cumulative savings

**Promotion gate.** Follow development, test, then production. An exit needs promotion to test, a passing Automated Test Framework (ATF) run on test, and readiness for production promotion. Later entries cite the preceding test release and ATF result. ATF never runs on production. The initial entry instead requires all three instances, ATF enabled on test, and an empty application promoted along the path. Production approval and customer acceptance are not timed codebase dependencies.

**First slice.** M-01 precedes step 1. S-01 records current Complaints behavior and must be complete before the first proof-slice gate run. Days 3 to 10 may write code for all three passes. A pass enters only when its gate permits promotion to test. The With Blitzy P2 estimate assumes three serial test ATF and harness runs fit Days 11 to 15: S-02/M-02 for PS-01, S-03 for the remaining reads, then S-04/M-03 for writes, workflows and interfaces, with a role-based access check. If the runs overrun, retain their order and move the dependent finishes.

The [milestone ledger](data/milestone-finishes.csv) records the steps, finishes from notice to proceed and detailed exit criteria. Each estimate uses the end of its phase, not a separate allocation to the gate. For cumulative hours saved, subtract With Blitzy from Without Blitzy using low against low and high against high.

| Milestone | Canonical step | With Blitzy finish (estimate) | Without Blitzy finish (estimate) | Exit basis | Cumulative hours saved (estimate) |
| --- | --- | --- | --- | --- | ---: |
| M-01 | Before step 1; no computed step | 1.0 to 2.0 weeks | 5.0 to 8.3 weeks | Platform approach recorded and current system cataloged. | ~480 to 760 |
| M-02 | 1 | 3.1 to 4.5 weeks | 2.6 to 3.7 months | Foundation application on test; PS-01 cases reach expected classes. | ~1,530 to 1,960 |
| M-03 | 1 | 3.1 to 4.5 weeks | 2.6 to 3.7 months | First project complete: all three passes close in order and role checks pass. | ~1,530 to 1,960 |
| M-04 | 3 | 7.4 to 8.8 weeks | 6.7 to 8.2 months | Each wave module passes its recorded cases; a bridge or replacement is ready for each open link at entry. | ~7,930 to 8,960 |
| M-05 | 3 | 7.4 to 8.8 weeks | 6.7 to 8.2 months | Start each caller-driven interface after its first in-scope caller passes its code gate on test with a passing ATF result. Start each inbound-only binding after the consuming module's code release reaches test and has a passing ATF result there. The FOIA module consumes IF-685; the privacy module consumes IF-688. Require recorded passing test evidence for the planned changes to roles, integrations, notifications and reporting. Require a caller list showing that no caller of a replaced interface remains on ArkCase. Exit after promotion from development to test, passing ATF on test and readiness to promote to production. | ~7,930 to 8,960 |
| M-06 | 3 | 7.4 to 8.8 weeks | 6.7 to 8.2 months | Enter per module after its code phase passes, with that release on test and its passing ATF result on test. Require accepted tooling and reconciliation of record, field and attachment counts and checksums on test data. No live transfer or change of system of record. | ~7,930 to 8,960 |
| M-07 | 4 | 9.1 to 12.1 weeks | 7.4 to 9.6 months | Whole-system parity passes after M-04, M-05 and M-06. | ~8,530 to 9,960 |
| M-08 | 4 | 9.1 to 12.1 weeks | 7.4 to 9.6 months | Codebase ready for cutover after M-07. Live transfer and retirement by case type follow outside the schedule. | ~8,530 to 9,960 |

Shared phase-end estimates do not imply simultaneous gate exits. M-02 and M-03 use the end of P2; M-04 to M-06 use the end of P3; and M-07 and M-08 use the end of P4. Keep the same M IDs and steps in both charts, the milestone catalog and the paired comparison. Only the sequencing view adds S-01 to S-04; S-01 stays outside the grid.

**Milestone-to-effort crosswalk.** Match the milestone ID in the milestone ledger to its phase in the phase ledger. Use the exact workstream ledger labels below to identify the effort scope; a match does not assign hours to the gate.

| Milestone | Phase | Workstream ledger labels | Effort treatment |
| --- | --- | --- | --- |
| M-01 | P1 | `Recording and expert input`; `Technical governance` | P1 fixed effort covers discovery and design; only the P1 share of each workstream belongs here. |
| M-02 | P2 | `Proof slice` | The pass has no separate hours. Foundation effort is included in P2 fixed work. |
| No program milestone | P2 | `Complaints, first pass` | The remaining read-only pass has no separate hours. |
| M-03 | P2 | `Complaints, all three passes`; `Complaints, remainder` | The parent is translation for all passes. The remainder has no separate hours. |
| M-04 | P3 | `Wave 1`; `Wave 2`; `Wave 3`; `Wave 4`; `Rounding, wave rows to the P3 row` | The waves cover P3 translation. The rounding line reconciles the displayed sum to P3; it is not labor. |
| M-05 | P3 | `Interfaces` | The P3 interface allocation contributes to cross-cutting work; it is not the whole scope of roles, notifications and reporting. |
| M-06 | P3 | `Data tooling` | The P3 tooling share contributes to readiness. It does not isolate test-data reconciliation or time a live transfer. |
| M-07 | P4 | `Automated parity review` | The P4 allocation contributes to whole-system parity, without assigning hours to the gate. |
| M-08 | P4 | `Data tooling`; `Automated parity review` | P4 fixed work includes cutover readiness. It is not an additional workstream or a live cutover estimate. |

The three Complaints child rows remain part of the translation-only parent and do not enter the sums. The fixed workstream rows pool the allocated shares across phases. `Total` rolls up all four phases. Neither that row nor cumulative savings add labor or savings to their components.

## Exact and displayed workstream arithmetic

For each approach and case, multiply each phase's fixed hours by its allocation percentages and sum by workstream. Divide technical governance equally among architecture, security and release review; round each review half up to a whole hour for display.

| Phase | Fixed-hour allocation |
| --- | --- |
| P1 | 50% recording and expert input; 50% technical governance |
| P2 | 40% recording and expert input; 30% automated parity review; 30% technical governance |
| P3 | 40% interfaces; 20% data tooling; 20% automated parity review; 20% technical governance |
| P4 | 40% data tooling; 60% automated parity review |

The exact columns show estimated person-hours before display rounding. The [workstream ledger](data/workstream-hours.csv) holds the displayed values and endpoints. Subtract With Blitzy from Without Blitzy using low against low and high against high. The Complaints parent carries translation only; item counts do not measure effort for any of its three passes.

| Workstream | Exact Without | Exact With | Without Blitzy (estimate) | With Blitzy (estimate) | Saved (estimate) | Basis |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Complaints, all three passes | 833 | 50 | ~850 | ~50 | ~800 | yes, 1 slice |
| Proof slice | to be verified | to be verified | to be verified | to be verified | to be verified | no; part of the Complaints row |
| Complaints, first pass | to be verified | to be verified | to be verified | to be verified | to be verified | no; part of the Complaints row |
| Complaints, remainder | to be verified | to be verified | to be verified | to be verified | to be verified | no; part of the Complaints row |
| Wave 1 | 833 | 50 | ~850 | ~50 | ~800 | yes, 1 equivalent |
| Wave 2 | 1,666 | 100 | ~1,650 | ~100 | ~1,550 | yes, 2 equivalents |
| Wave 3 | 1,666 | 100 | ~1,650 | ~100 | ~1,550 | yes, 2 equivalents |
| Wave 4 | 1,666 | 100 | ~1,650 | ~100 | ~1,550 | yes, 2 equivalents |
| Rounding, wave rows to the P3 row | 0 | 0 | ~50 | 0 | ~50 | reconciling line; exact translation total Without Blitzy: 6,664 |
| Interfaces | 480 to 800 | 120 to 200 | ~480 to 800 | ~120 to 200 | ~360 to 600 | yes, planning assumption; least certain: callers per interface not stated |
| Recording and expert input | 460 to 780 | 120 to 240 | ~460 to 780 | ~120 to 240 | ~340 to 540 | yes, planning assumption |
| Technical governance | 660 to 1,110 | 165 to 310 | ~660 to 1,110 | ~165 to 310 | ~495 to 800 | yes, planning assumption |
| Automated parity review | 840 to 1,450 | 225 to 430 | ~840 to 1,450 | ~225 to 430 | ~615 to 1,020 | yes, planning assumption |
| Data tooling | 560 to 960 | 140 to 260 | ~560 to 960 | ~140 to 260 | ~420 to 700 | yes, planning assumption; least certain: content volumes not stated |
| **Total** | **9,664 to 11,764** | **1,170 to 1,840** | **~9,700 to 11,800** | **~1,170 to 1,840** | **~8,530 to 9,960** | sum of displayed rows |
| Architecture review | 220 to 370 | 55 to 310/3 | ~220 to 370 | ~55 to 103 | ~165 to 267 | yes, one third of technical governance, rounded |
| Security review | 220 to 370 | 55 to 310/3 | ~220 to 370 | ~55 to 103 | ~165 to 267 | yes, one third of technical governance, rounded |
| Release review | 220 to 370 | 55 to 310/3 | ~220 to 370 | ~55 to 103 | ~165 to 267 | yes, one third of technical governance, rounded |

**Exact P3 check:** `833 + 3 × 1,666 = 5,831`; `50 + 3 × 100 = 350`. **Display check:** `5,850 − (850 + 3 × 1,650) = 50`; `350 − (50 + 3 × 100) = 0`. The reconciling row adjusts displayed values, not labor.

Adding the Complaints parent to the exact P3 wave sum gives translation subtotals of 6,664 Without Blitzy and 400 With Blitzy. The displayed translation subtotals are ~6,700 Without Blitzy and ~400 With Blitzy. The five fixed workstreams sum to ~3,000 to 5,100 Without Blitzy and ~770 to 1,440 With Blitzy. The exact and displayed totals each add fixed work to their respective translation subtotals.

The three Complaints children and the three review details do not enter Total. The With Blitzy high-end reviews add to 309 after rounding, but technical governance retains its 310 hours.

**Savings.** Pair low against low and high against high. Divide each hours difference by the displayed Without Blitzy hours for that case. For time, subtract the unrounded finishes in weeks, then apply the duration-unit rule. Divide each unrounded time difference by the corresponding Without Blitzy finish, and round percentages to whole numbers.

| Comparison | Without Blitzy hours | With Blitzy hours | Hours saved | Hours reduction | Time saved | Time reduction |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Recorded benchmark slice, translation hours only | ~833 | ~50 | ~783 | 94% | — | — |
| First project (M-03) | ~1,850 to 2,550 | ~320 to 590 | ~1,530 to 1,960 | 83% to 77% | 8.1 to 11.6 weeks | 72% at both ends |
| Full estate (M-08) | ~9,700 to 11,800 | ~1,170 to 1,840 | ~8,530 to 9,960 | 88% to 84% | 5.3 to 6.8 months | 72% to 71% |

The displayed differences behind about 8,500 to 10,000 hours saved are 8,530 and 9,960. The program's percentage reduction in person-hours is lower than for translation alone because fixed work compresses less.

## First-project slice and pod arithmetic

**Benchmark slice execution.** The [benchmark ledger](data/benchmark.csv) holds the recorded per-slice saving (`benchmark_recorded_completed_hours`, ~783) and the inferred translation rates of 833 and 50. One slice covers all Complaints source lines; its ~800 estimated translation hours saved do not measure any role or individual pass.

| Assumed stage | Benchmark `name` key | Days | Length | Codebase work |
| --- | --- | --- | ---: | --- |
| Reverse engineering | `benchmark_reverse_engineering_days` | 1 to 2 | 2 days | Package the Complaints baseline and its case definitions with the frozen rule, workflow and interface inventory. Recording counts toward P2 fixed work, not translation. |
| Target code completion | `benchmark_target_code_completion_days` | 3 to 10 | 8 days | Complete tables, rules, flows, access controls, REST resources and pages; coding does not enter a later pass. |
| Platform build and parity closure | `benchmark_platform_build_and_parity_days` | 11 to 15 | 5 days | Close PS-01, remaining reads and then write/workflow/interface gates with ATF and harness replay; include the bridge in the final pass. |
| **Total** | `benchmark_planning_days` | **1 to 15** | **15 days** | **First-slice planning span.** |

With Blitzy, P1 and P2 carry ~270 to 540 fixed hours. The benchmark open-work split of 20, 16 and 14 hours yields the 40%, 32% and 28% ratio; it is not a measure of Complaints. Apply each share to both fixed-work endpoints and round half up to whole hours. Add the single P2 translation figure separately.

| Verification pod component | Benchmark open-work hours | Share of P1 and P2 fixed work | With Blitzy person-hours (estimate) |
| --- | ---: | ---: | ---: |
| Platform engineer | 20 | 40% | ~108 to 216 |
| Security administrator | 16 | 32% | ~86 to 173 |
| Product owner | 14 | 28% | ~76 to 151 |
| Complaints translation | — | — | ~50 |
| **Total** | **50** | **100%** | **~320 to 590** |

The pod total equals P1 and P2 person-hours in the [phase ledger](data/phase-sizing.csv). Its M-03 finish is 3.1 to 4.5 weeks from notice to proceed. The same Without Blitzy scope is ~1,850 to 2,550 hours and finishes in 2.6 to 3.7 months.

## Questions for human judgment

| Missing input or decision | Dependent values and handling |
| --- | --- |
| Benchmark elapsed duration (`benchmark_elapsed_days`) | to be verified. The 15-day benchmark calendar is a planning input for P2 and each P3 cycle, not a measurement. |
| Benchmark proxy coverage (`benchmark_scope_coverage`) | Confirm that the six named modules and two proxies are comparable in scope to the benchmark. Their measured 97,421 lines determine the equivalents but do not establish coverage. |
| Transferability of benchmark labor rates | Check whether the inferred 833 and 50 person-hours per slice apply to Complaints and the remaining estate. They underpin the translation component, not the fixed-work estimates. |
| Effective pipeline capacity (`parallel_pipelines`) | Confirm four concurrent pipelines and timely wave gates after the M-03 release on test and its passing ATF result. This supports the two P3 cycles. |
| Lengths and fit of three serial test ATF and harness runs | The length of each gate run, individual gate finishes and whether all three runs fit the last stage are to be verified. |
| Wave-entry bridge or replacement readiness for each open link, including in-process links that need a target interface | Confirm readiness at each planned wave entry. A late bridge or replacement can move the P3 milestones and the dependent P4 finishes. |
| Complaints pass effort split | The three pass allocations are to be verified. Use the translation-only parent without treating an unknown split as zero. |
| Validate the supplied phase basis, capacity, team assumption and workstream split | Check the estimated fixed effort, usable weekly capacity, team sizes and allocations under both approaches before treating the ranges as commitments. Identify and count callers per interface to validate the Interfaces estimate, which feeds P3 hours. Measure deployed content and attachment volumes to validate the Data tooling estimate, which feeds P3 and P4 hours. Both estimates feed program totals. |

M-04 marks completion of all four waves; P3 also needs M-05 and M-06. M-07 waits for all three milestones, and M-08 waits for M-07.

**Sequencing decision.** The nominal step grid starts after M-01. S-01's place before step 1 describes gate order only; it has no computed step. Its timing within the P2 foundation is to be verified. Each nominal step is about 3 weeks, so steps 1 to 4 cover about 12 weeks. With Blitzy, the low ends of M-07 and M-08 fall 8.1 weeks after M-01, inside the nominal span of step 3. Their high ends fall in step 4. Keep step 4 by gate order and retain the estimated finishes. Implementation sequencing continues to govern IDs, steps and gate order.

**Forward handoff.** The [benchmark ledger](data/benchmark.csv) separates benchmark evidence from planning assumptions. The [phase ledger](data/phase-sizing.csv) supplies duration and cumulative finishes from notice to proceed for both cases. The [milestone ledger](data/milestone-finishes.csv) supplies the catalog and finish comparison. The [workstream ledger](data/workstream-hours.csv) supplies the paired-hours breakdown and chart. Use the milestone-to-effort crosswalk to avoid double counting. The schedule inputs remain internal to the calculation record.
