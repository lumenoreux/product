# Upgrade the Self-Service Dashboard UI

## Description

**As a** dashboard viewer or creator,
**I want** a cleaner, more consistent Self-Service Dashboard,
**so that** I can read, filter and edit dashboards with less effort.

**Scope**
- Dashboard header and open tabs
- Filter bar and filter settings panel
- Chart, KPI and table cards
- Edit mode

**Reference:** Self-Service Dashboard prototype (`lumenore-dashboard-prototype.html`)

**Out of scope (to confirm):** changes to data, calculations, APIs or permissions.

## Acceptance Criteria

**Header and tabs**
- [ ] Open dashboards appear as tabs, with separate view and edit tabs.
- [ ] The view header shows the dashboard name and info icon, Edit, Reset, View preference, More options and Dashboard Analyst.

**Filters**
- [ ] Each applied filter shows its label and selected value in the filter bar.
- [ ] Selecting a filter opens a side panel with Configure, Cascading and Parameters tabs, and Cancel and Update actions.
- [ ] Filter label is mandatory. Table and Column stay disabled until the previous field is selected.
- [ ] In edit mode, users can add a filter from the filter bar.

**Cards**
- [ ] Each card has a title, a filter scope control and consistent actions (chart type, sort, refresh, info, more options).
- [ ] Chart legends and data tables show the same values as the current dashboard.

**Edit mode**
- [ ] Users can rename the dashboard, save a copy, customize, add content, cancel or publish.
- [ ] Cards can be edited, customized, duplicated, cleared or deleted.
- [ ] Cancel discards unpublished changes. Publish makes them visible to viewers.

**General**
- [ ] Colours and icons follow the Lumenore design library.
- [ ] The layout works on common desktop and laptop widths without overlapping or clipped controls.
- [ ] All controls are keyboard accessible and icon-only buttons have accessible names.
