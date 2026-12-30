# 1. Value Delivered

You can now evaluate a plan to move all of ArkCase to ServiceNow in stages, starting with a proposed trial that lets staff view complaints without changing records. With an AI coding assistant, one of your engineers would have spent 11.3 working weeks starting each piece of work, steering it and checking the result. Your engineers were free for other work while Blitzy prepared the blueprint.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 172px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>452</b>engineer-hours"] ~~~ tile1["<b>$45,200</b>cost avoided"] ~~~ tile2["<b>33 hours</b>Blitzy run time"]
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
    section Blitzy, 1.4 days
    none of your engineers :active, 2001-01-01, 33.5h
    section 10 engineers, 7.9 days
    held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h; held :2001-01-01, 168h; held :2001-01-08, 21.5h
    section 5 engineers, 15.8 days
    held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 43.1h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 43.1h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 43.1h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 43.1h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 43.1h
    section 2 engineers, 39.6 days
    held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 168h; held :2001-01-22, 168h; held :2001-01-29, 168h; held :2001-02-05, 110.3h; held :2001-01-01, 168h; held :2001-01-08, 168h; held :2001-01-15, 168h; held :2001-01-22, 168h; held :2001-01-29, 168h; held :2001-02-05, 110.3h
```

When other work is waiting, you can bring a plan to your migration discussions without first reassigning an engineer to map the existing system and gather the evidence.

# 2. What You Can Do Now

Your teams can agree on what to preserve, where to start and what evidence to ask for before the migration advances. They can do that from the same blueprint instead of reconstructing ArkCase behavior for each decision.

**Completed hours by capability.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "xyChart": {"width": 600, "height": 190, "showDataLabel": true, "showDataLabelOutsideBar": true, "plotReservedSpacePercent": 45, "xAxis": {"labelFontSize": 15, "labelPadding": 8, "showTick": false, "axisLineWidth": 1}, "yAxis": {"showLabel": false, "showTick": false, "showTitle": false, "showAxisLine": false}}, "themeVariables": {"xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#5B39F3", "xAxisLabelColor": "#333333", "xAxisLineColor": "#C9C2E8", "dataLabelColor": "#333333"}}, "themeCSS": ".left-axis text { font-size-adjust: 0.52 } .bar-plot-0 text { font-size: 15px; font-weight: 600 } .bar-plot-0 rect { rx: 2px }"}}%%
xychart-beta horizontal
    x-axis ["Sequence the migration", "Plan how both systems coexist", "Identify rules and data to preserve", "Define what counts as a match", "Choose where to start"]
    y-axis 0 --> 183
    bar [152, 104, 84, 60, 52]
```

| Capability | What it gives you | Hours | Value |
|---|---|---:|---:|
| Sequence the migration | Delivery leads can work through what moves together, what evidence supports each release and how to check that records and attachments reconcile before retiring ArkCase for a case type. They can compare scheduling approaches against a shared benchmark without treating the estimates as promised dates. | 152 | $15,200 |
| Plan how both systems coexist | Architects can see where a ServiceNow replacement is proposed and where work still relies on ArkCase during the transition. That gives them a common basis for planning which connections to keep or replace at each stage. | 104 | $10,400 |
| Identify rules and data to preserve | Operations, security and data teams can review how Complaints works today, from workflow and access to case records and documents. They can compare those rules with what the proposed design keeps or changes. | 84 | $8,400 |
| Define what counts as a match | Product owners and testers can trace requirements to planned checks and sign-off criteria. They can distinguish behavior that should match ArkCase from differences the design intends to introduce. | 60 | $6,000 |
| Choose where to start | Your team can use the ArkCase inventory and the detailed Complaints example to review a manageable starting point: the proposed read-only complaint list and detail views. | 52 | $5,200 |

The Project Guide covers what remains.

# 3. What Is On Your Branch

Your maintainers can keep the blueprint current without reconstructing the analysis behind it. They own editable documents and matching PDFs, along with the source data, diagram definitions and schedule calculations that let them check and update the plan.

The delivery totals **9,113 billed lines**. Billing counts code, comments and removed lines, but not blank lines. The billed text here is documentation and its supporting material, not changes to the application.

| Category | Files | Code | Comments | Removed | Blank |
|---|---|---|---|---|---|
| Documentation | 55 | 9,113 | 0 | 0 | 790 |

# 4. How It Was Proven

You can review the blueprint knowing its inventories, figures and schedule calculations were checked against their supporting records. The completed hours already include the testing, review and corrections your engineers would otherwise have done.

**How the work was checked.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 120px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>69</b>reviews"] --> tile1["<b>17</b>test runs"] --> tile2["<b>457</b>issues found"] --> tile3["<b>32</b>tests passing"]
```

The 69 reviews compared the delivered blueprint and its supporting material with the plan and your project’s rules. The 17 test runs checked what readers see in the documents and whether it agrees with the supporting data. Of the 457 issues found, each was corrected before delivery unless the Project Guide records it as remaining work or a divergence.

The documentation passed 32 checks. They confirmed that key counts and links from requirements to planned checks agree with the supporting records, printed figures match their source images, and schedule calculations can be reproduced. That evidence applies to the blueprint, not to a running system.

# 5. How We Calculated This

- **Completed effort.** The Project Guide’s 452 engineer-hours are what an engineer using an AI coding assistant would need for the completed blueprint, including testing, review and corrections.
- **Engineering cost avoided.** The $45,200 is 452 engineer-hours at $100 an hour, before the price of Blitzy. Use your own hourly rate to estimate the cost against your budget.
- **Working time.** One engineer works 8 hours a day, 40 hours a week and 2,080 hours a year. Working time excludes weekends; calendar days include them.
- **Team time.** The comparison divides the work evenly among the engineers, each working 8 hours a day on 5 of every 7 calendar days. This favors the teams because it excludes the time spent handing work from one engineer to another.
- **Your team’s time.** Blitzy ties up no engineer while it works. The report does not count your team’s time approving the plan beforehand or reviewing the proposed branch changes, called a pull request, afterward.
- **Blitzy’s run time.** The 33 hours count clock time spent working, not waiting. Blitzy works around the clock, so 24 active clock hours count as one calendar day.
- **Billed lines.** The line figures cover the work billed at commit `eedb387d1cc051a819a8d4ec8636647c29a6b7f9`. The current Project Guide and Value Report are each billed once; their lines are not in these figures.
