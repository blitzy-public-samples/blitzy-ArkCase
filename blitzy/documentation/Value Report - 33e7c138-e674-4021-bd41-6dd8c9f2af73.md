# 1. Value Delivered

You can now compare two schedules for moving all of ArkCase to ServiceNow, with a proposed first test that compares how the two systems list and display complaints without changing records. Building and checking that blueprint in-house with an AI coding assistant would have tied up one engineer for 11.8 working weeks. With Blitzy, your engineers were free for other work while the blueprint was being built.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 172px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>471</b>engineer-hours"] ~~~ tile1["<b>$47,100</b>cost avoided"] ~~~ tile2["<b>40 hours</b>Blitzy run time"]
```

**Who the work holds, and for how long.** One block is one engineer for one calendar week.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "gantt": {"displayMode": "compact", "useWidth": 600, "barHeight": 16, "barGap": 0, "topPadding": 28, "leftPadding": 184, "rightPadding": 28, "gridLineStartPadding": 4, "fontSize": 15, "sectionFontSize": 15, "topAxis": true}, "themeVariables": {"taskBkgColor": "#2D1C77", "activeTaskBkgColor": "#5B39F3", "taskTextOutsideColor": "#333333", "taskTextDarkColor": "#333333", "sectionBkgColor": "#FFFFFF", "altSectionBkgColor": "#FFFFFF", "sectionBkgColor2": "#FFFFFF", "titleColor": "#333333", "textColor": "#666666"}, "themeCSS": ".task { stroke: #FFFFFF; stroke-width: 2px; rx: 3px } .active0 { stroke-width: 0 } .taskText, .taskTextOutsideRight, .taskTextOutsideLeft, .grid .tick, .grid ~ .grid .domain { display: none } .grid .domain { display: block; stroke: #FFFFFF; stroke-width: 3000px } .grid ~ .grid .tick { display: block } .grid .tick line { stroke: #E4DEFD } .grid .tick text { font-size: 12px; transform: translateY(-5px) } .activeText0 { display: block } .activeText0:not(.taskTextOutsideRight) { fill: #FFFFFF !important } .sectionTitle0 { transform: translateX(-10px) } .task1 { transform: translateY(8px) } .task2 { transform: translateY(16px) } .task3 { transform: translateY(24px) } .sectionTitle1 { transform: translate(-10px, 8px) } .sectionTitle2 { transform: translate(-10px, 16px) } .sectionTitle3 { transform: translate(-10px, 24px) }"}}%%
gantt
    dateFormat YYYY-MM-DD
    axisFormat Week %-W
    tickInterval 1week
    weekday monday
    todayMarker off
    section Blitzy, 1.7 days
    none of your engineers :active, 2001-01-01, 40.7h
    section 10 engineers, 8.2 days
    held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h; held :2001-01-01, 168h; held :2001-01-08, 28.7h
    section 5 engineers, 16.5 days
    held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 59.9h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 59.9h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 59.9h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 59.9h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 59.9h
    section 2 engineers, 41.2 days
    held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 168h; held :2001-01-22, 168h; held :2001-01-29, 168h; held :2001-02-05, 148.7h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 168h; held :2001-01-22, 168h; held :2001-01-29, 168h; held :2001-02-05, 148.7h
```

An engineer using a coding assistant starts each piece of work, steers it, and checks the result. With Blitzy, your team approves the plan up front and reviews the proposed branch changes afterward, so other priorities do not have to wait for an engineer to finish the blueprint.

# 2. What You Can Do Now

Your business and engineering teams can review the same migration plan, from what ArkCase does today to what they would test before switching a case type to ServiceNow.

**Completed hours by capability.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "xyChart": {"width": 600, "height": 190, "showDataLabel": true, "showDataLabelOutsideBar": true, "plotReservedSpacePercent": 45, "xAxis": {"labelFontSize": 15, "labelPadding": 8, "showTick": false, "axisLineWidth": 1}, "yAxis": {"showLabel": false, "showTick": false, "showTitle": false, "showAxisLine": false}}, "themeVariables": {"xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#5B39F3", "xAxisLabelColor": "#333333", "xAxisLineColor": "#C9C2E8", "dataLabelColor": "#333333"}}, "themeCSS": ".left-axis text { font-size-adjust: 0.52 } .bar-plot-0 text { font-size: 15px; font-weight: 600 } .bar-plot-0 rect { rx: 2px }"}}%%
xychart-beta horizontal
    x-axis ["Compare migration roadmaps", "Plan how both systems coexist", "Trace rules, access, and data", "Define what counts as a match", "Scope the first migration proof"]
    y-axis 0 --> 197
    bar [164, 104, 84, 60, 59]
```

| Capability | What it gives you | Hours | Value |
|---|---|---:|---:|
| Compare migration roadmaps | Your program leads can compare two estimates for the same scope from the point the project is authorized to start. They can see what can run in parallel and how the plan sequences verification, switching systems, and retiring ArkCase by case type. | 164 | $16,400 |
| Plan how both systems coexist | Your architects can distinguish what ServiceNow could provide as standard, what needs configuration or custom work, and which connections to ArkCase the transition would rely on. | 104 | $10,400 |
| Trace rules, access, and data | Your business, security, and data owners can see how current Complaints rules and workflows map to proposed ServiceNow behavior. They can consult the access and data inventories rather than reconstructing them from source. | 84 | $8,400 |
| Define what counts as a match | Your business and test owners can trace Complaints requirements to planned tests and acceptance criteria. That makes it easier to distinguish behavior the design aims to preserve from deliberate differences and to agree on the evidence to ask for. | 60 | $6,000 |
| Scope the first migration proof | Your engineers can start from a source-based inventory of ArkCase modules, interfaces, and dependencies. They can use it to review why the proposed first test focuses on listing complaints and viewing their details. | 59 | $5,900 |

# 3. What Is On Your Branch

You own a migration blueprint your maintainers can revise without rebuilding the analysis. Your team can read it in the repository or as PDFs and use the supporting inventories, figure sources, and schedule calculations to trace the plan back to its evidence and assumptions.

The delivery totals 9,147 billed lines. The billing label “Code” includes the document text, figure definitions, and supporting data. Code, comments, and removed lines count toward billing; blank lines do not.

| Category | Files | Code | Comments | Removed | Blank |
|---|---|---|---|---|---|
| Documentation | 53 | 9,147 | 0 | 0 | 799 |

See the Project Guide for publication status and next steps.

# 4. How It Was Proven

You can review the migration plan knowing its inventories, figures, acceptance criteria, and schedule calculations have already been checked for consistency. The Project Guide records 29 of 33 grouped documentation checks passing. Those checks confirmed, for example, that the schedule totals can be recalculated and the printed figures match their source graphics. The checks cover the blueprint and its supporting evidence, not a running migration.

**How the work was checked.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 120px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>79</b>reviews"] --> tile1["<b>24</b>test runs"] --> tile2["<b>485</b>issues found"] --> tile3["<b>29</b>tests passing"]
```

The 79 reviews checked the delivered material against the plan and your project’s rules. The 24 test runs exercised the documentation package, checking the published material against its supporting data and calculations. This work found 485 issues. The issues not listed as remaining or divergent in the Project Guide were corrected before delivery. The completed hours include the testing, review, and corrections your engineers would otherwise have had to do.

# 5. How We Calculated This

- **Engineer-hours.** The Project Guide estimates 471 hours for an engineer using an AI coding assistant to do the completed work, including testing, review, and corrections.
- **Cost avoided.** Each hour is valued at $100, giving $47,100 in avoided engineering cost before the price of Blitzy. To use your own rate, multiply the completed hours by that rate.
- **Working time.** One engineer works 8 hours a day, 40 hours a week, and 2,080 hours a year. Working time excludes weekends; calendar days include them.
- **Team comparison.** Each team divides the work evenly, and each engineer works 8 hours a day on 5 of every 7 calendar days. This favors the teams because it does not count time spent handing work from one engineer to another.
- **Your team’s time.** Blitzy ties up no engineer while it works. The comparison does not count your team’s time approving the plan beforehand or reviewing the pull request, the proposed changes to your branch, afterward.
- **Blitzy run time.** The 40 hours count the clock time Blitzy spent working, not the time it waited. Blitzy works around the clock, so 24 of those hours equal one calendar day.
- **Billed lines.** The line counts cover the delivery billed at commit `6334c42f62823043cc1d1ac27467f8a7f72237cd`. The bill also charges for the current Project Guide and Value Report once each; their lines are not included in these figures.
