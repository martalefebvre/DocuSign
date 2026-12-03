---
name: docusign-clm-reporting
description: Create, run, edit, filter, group, and export reports in Docusign CLM, including document, workflow, user, agreement, and obligation reports, plus report access and dashboard widgets.
---

# Reporting in Docusign CLM

Source: "Reporting in Docusign CLM" (DocuSign, January 2026).

## Overview
CLM reports gather and analyze data from documents, workflows, and user actions. Report data refreshes automatically when opened. Visualize reports as tables or charts by adding them as dashboard widgets. Users see only records they have access to.

Access (default): only CLM administrators can view, create, edit, export, and delete reports. Grant view/export via report Access tab or full CRUD via the **Create, Edit and Delete Any Report** delegated permission.

## Types of Reports
- **Agreements Approaching Renewal** — auto-renewing agreements with a termination notice date in the next 12 months (party management must be enabled; cannot edit/delete). Filters: Agreement Type, Party, Party Type, Notice Date, Renewal Date. Columns: Agreement, Type, Value, Party, Party Type, Notice Date, Renewal Date.
- **Agreements Expiring Soon** — contracts expiring in the next 12 months (party management; cannot edit/delete). Filters: Agreement Type, Party, Party Type, Expiration Date. Columns: Document Name, Agreement Type, TCV, Party, Party Type, Business Contact, Expiration Date.
- **Document Report** — documents and attributes. Filters (edit): Description, Document Is In Trash, Document Name, File Size, Source, Total Storage, Created By/Date, Modified By/Date, Checked Out By/Date, Location + location fields, Document Attributes. Columns: Document Name/ID, Description, File Size, Source, Total Storage, Created/Modified/Checked-out info, Location + location details, custom attributes.
- **Document Activity Report** — document actions (who added/changed documents). Filters (edit): Activity Name, User. Columns: Activity Name/Date, User, Document Name/ID.
- **Upcoming Obligations** — obligations due in next 12 months (party management; cannot edit/delete). Filters: Obligation, Party, Agreement Type, Due Date. Columns: Obligation, Party, Document Name, Agreement Type, Due Date.
- **Users Report** — user status, delegated permissions, group memberships. Columns: Last/First Name, Email, User Status, Permission Profile, Delegated Permissions, Group Memberships, Created Date, Last Login Date, User Persona, Managed By, Login Count (Last 30/60/90 Days), Full Name.
- **Workflow Overview** — completion time and process failures; merges sub-workflow data into primary workflows. Only workflows with human steps. Filters: Current Stages, Currently Assigned To, Document Attributes, Expected Completion Date, Initiated By, Last Updated, Start Date, Status, Was Ever Assigned To, Workflows. Columns incl. Workflow Name/ID, Start Date, Last Updated, Status, Duration, Time in Current Stage, Documents, Version, etc.
- **Workflow Processes** — primary and sub-workflows (admin must enable: **Enable workflow processes reports** on Account Settings). Only workflows with human steps.
- **Workflow Summary** — workflow performance summary (admin must enable: **Enable workflow summary reports**). Columns: Workflow Name, Total Workflows, Completed, Executing, Aborted, Failed, % Complete, Avg. Days to Completion, Longest Stage (Days/Name), Most Common Aborted/Failed/Executing Stage + %.
- **Workflow Steps** — individual workflow steps (duration, completed by, comments). Only workflows with human steps. View filters: Completed By, Currently Assigned To, Step Name, Step Start Date, Workflow Name.

## Create and Run a Report
1. **Reports** in the navigation header → **New Report** → choose type.
2. Enter unique name, optional description; for workflow reports choose the workflow report type → **Create Report**.
3. (Optional) Configure filters on the **Filters** tab; **Preview Report** shows a sample.
4. (Optional) **Access** tab → add users/groups to view/export.
5. (Optional) For Document/Workflow reports: **Add Dimension** to group data.
6. (Optional) **Customize Columns** → show/hide/reorder, add custom-attribute columns.
7. **Save** to save and run.

## Manage Reports
- **Edit**: open report → Actions → Edit → modify → Save. (Can't edit Agreement/party reports.)
- **Create a Copy**: open report → Actions → Create a Copy → name/description → Save Report.
- **Delete**: open report → Actions → Delete → Delete.
- **Export**: select report → **Export > Export as CSV / XLSX** → choose a CLM location → Export → email sent → Download. Direct download if ≤5,000 records. >5,000 records must be saved to CLM first.
- **Export Documents as ZIP**: from Document, Workflow Overview, Workflow Processes, or Workflow Steps reports — select rows (per page only) → Actions → Export Documents as ZIP. For grouped reports, expand groups to select individual rows.

## Filters
- Filters when viewing (some reports): Agreements Approaching Renewal, Agreements Expiring Soon, Document, Upcoming Obligations, Workflow Steps. Viewing filters are personal (visible only to you) and also apply to dashboard widgets.
- Filters when editing: apply for all viewers. Available for most reports.
- **Relative date filters**: All Time, Today, This Week, Last Week, This Month, Last Month, This Year, Last Year, Rolling (Last/Next nn Days [7/30/60/90/120], Last/Next nn Months), Custom Date Range.

## Grouping
Group the Document, Document Activity, or Workflow Steps reports (Edit → Grouped by; Document Attributes option; date frequency Daily/Weekly/Monthly/Yearly). Grouped reports can display as bar/donut charts. Exported grouped reports include only high-level group details.

## Dashboard Visualization
Dashboard → Add → Widget → drag **Report** widget → select report → Display Type (table, or bar/donut chart if grouped; bar can be horizontal/vertical) → Save. Filters applied from dashboard are also applied on the Reports tab. CLM.CM requires the **New Dashboard** (Account Settings → Dashboard Version).

## Delegated Permission
Admin → Delegated Permissions → New Delegated Permission → select **Create, Edit and Delete Any Report** → assign to user (Admin → Users → user → Delegated Permission).
