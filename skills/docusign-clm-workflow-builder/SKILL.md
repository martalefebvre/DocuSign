---
name: docusign-clm-workflow-builder
description: Build, configure, publish, and manage workflows in Docusign CLM, including workflow steps, variables, expressions, and templates.
---

# Docusign CLM Workflow Builder

Source: "Workflows in Docusign CLM" (DocuSign, June 2026).

## Overview
Docusign CLM workflows automate repeatable business processes by connecting workflow steps. Use them to eliminate unnecessary risk and reduce errors. The workflow designer supports **English only** — ensure the Default Account Language is English before building.

Key entry points:
- Create/configure workflows: **Admin → Workflows → Configuration tab**
- Run/monitor workflows: **Admin → Workflows → Activity tab**
- Templates: **Admin → Workflows → New Workflow → Use a Template**

## Create a Workflow
1. Log in to Docusign CLM.
2. Select **Admin** in the navigation header.
3. Select **Workflows** in the Admin sidebar. The Workflows page opens.
4. Select **New Workflow > Advanced Workflow**. The workflow designer displays a New Workflow window.
5. Define workflow settings:
   - **Workflow Name** — required; limited to 100 alphanumeric characters.
   - **What type of content will kick off this workflow?** — choose one:
     - **A document generation configuration** — starts when somebody generates a document using a document generation configuration.
     - **A document** — starts when a specific document is created, edited, or uploaded.
     - **Custom XML** — starts with something other than a document (e.g. an uploaded XML file, form submission XML, or a parent workflow's XML for a sub-workflow).
     - **A folder** — starts when a user or integrator interacts with a folder.
     - **This workflow will start without content** — no document/form trigger; initiated by smart rules or bulk actions. The incoming `Params` variable is empty.
   - Select **Create Workflow**. The designer opens with a **Start** step on the canvas.
6. Add steps: search the Add Steps list and drag each step to the canvas.
7. Connect steps: select a step, drag the connector to the next step, select the connecting arrow, and set **Follow this link if last action output is** (e.g. Success).
8. Select each step and complete the fields in the **Step Properties** panel.
9. Select **Save your changes**. The workflow is saved as unpublished and appears on the **Configuration** tab.

## Publish a Workflow
1. **Admin → Workflows → Configuration** tab, select the workflow name.
2. Make any changes and **Save your changes**.
3. Select **Create and publish versions** on the toolbar → **Versions and Publishing** panel.
4. Select **Publish** for the working version. Status becomes "Published".

Publishing makes the workflow available for execution; changes to an existing workflow add to that workflow.

## Start a Workflow
1. **Admin → Workflows → Configuration** tab.
2. Check a published workflow → **Start Workflow**.
3. Optional: choose a document to kick off, or **PROVIDE CUSTOM PARAMETERS** and paste parameters.
4. Select **Start**. The workflow appears on the **Activity** page; select the workflow name there to inspect activity per step.

## Manage Workflows
- **Rename**: Configuration tab → workflow name → info icon → edit **Workflow Name** → Save.
- **Clone**: duplicate a workflow design to create similar workflows with a few differences.
- **Delete**: from the Workflows page.
- **Activity count / monitor**: Activity tab → select workflow.
- **Search steps/groups/lanes**: use the search feature in the designer.
- **Redact sensitive data**: Remove Variable Values from workflow details.
- **Delay purging**: retain workflow activity by delaying purge; a schedule for purging completed/failed/aborted workflows can be set.
- **Due dates / business days**: business day = 8 hours; "1 day" = 3 business days. Only Monday–Friday.

## Workflow Steps by Category

### Automated Document Management Steps
- **Agreement Insights** (CLM/CLM+): sends CLM documents and attribute data to Docusign Insight ad-hoc.
- **Check In Document / Check Out Document / Check Out Document Cancellation**: manage document checkout. A check-out must be followed by a Check In step later in the same workflow; failing to check in causes the check-out step to fail.
- **Combine Documents**: merge up to 250 files (≤200 MB) into one PDF or DOCX. Include a file extension in the document name. Cannot mix file types (e.g. DOCX + JPEG). Word docs with unresolved comments keep those comments visible in the resulting PDF.
- **Compare Documents / Compare Document Versions / Compare Tracked Content**: compare two documents/versions; store results as new doc/version or in a variable.
- **Copy or Move Document / Copy or Move Folder**: relocate or duplicate documents/folders, with or without attributes.
- **Create Folder**: create a folder (optionally reuse existing, inherit parent attribute groups, restrict allowed attribute groups).
- **Create Link**: store a link/bookmark to an external document/website inside a folder.
- **Delete Document Reminder**: remove an existing reminder from a document.
- **Document Generation**: generate new documents (or upload existing) via a Document Generation Configuration + Template; merge data via Update Value(s) or an input XML variable.
- **Edit CLM Agreement Attributes**: update agreement info and associate to a party (DocuSign Party ID, Document Type, Effective Date, Expiration Date).
- **Edit Party**: update party information (Party Name, External ID, Business Type, Business Contact Name, Business Phone Number).
- **Email Document**: send one or more documents as attachments (Native or PDF format), with From/To/Reply To/Subject/Body; body can include simple variables and HTML.
- **Evaluate an XPath**: evaluate an XPath expression against an XML variable (Params, document XML, folder XML) and output Boolean/Number/String/Node Set.
- **Evaluate Document Text**: search text within a document; outputs Match / No Match / Failure.
- **Extract PDF Fields**: extract PDF form field values into an XML variable.
- **Find Attachments**: find related documents (attribute relationships, eForm attachments, inbound email pairs); max 200 docs.
- **Find Document / Find Documents by Folder / Find Documents by Metadata**: locate documents (path/variable/ID; by folder incl. subfolders; by attribute values) and store in XML variables; outputs Match / No Match.
- **Find EOS Parent Folder**: find the next highest External Object Storage (EOS) parent folder (e.g. Salesforce.Account).
- **Find Folder**: find a folder and store in a folder-type variable.
- **Rename Document**: update the document title.
- **Update Document Keywords / Update Folder Description / Update Folder Metadata Value / Update Security**: metadata and security updates; for Update Security enable **Wait for the update to complete**, assign to security groups rather than users, avoid duplicate security, and assign security right after creating a folder.
- **Update Obligation Values**: update a document's obligation data (used with Use Obligation Data).
- **Write Text Document**: create a text document for later steps.
- **XML Merge Document**: create a document from template content + XML data.

### Human Workflow Steps
Human steps require a person to complete an action; they display as tasks on users' **Tasks** page. Assignees can also download/upload versions, compare versions, and edit attributes.
- **Approve**: review a document and approve/reject; the choice determines the output path (Approved / Rejected / Cancel / Failure / Timeout - Action / Reminder). Configure Display Name, Stage Name, Document, Checkout, assign to user(s) or task group, "Any one assignee" vs "All of the assignees", "Assign tasks in order", Instructions, custom approve/reject button text, custom action button, Comments (required/optional/omit), Link to next step, Task Assignment Email, Due Date / timeout (0-999 in months/weeks/days/hours/minutes, business-days-only option), reminders (recurring possible; UAT Test Reminder limited to 3 executions).
- **Choice**: user reviews documents and picks from customizable choices; each choice links to another step.
- **Choose Documents / Choose Users**: choose documents from a folder or users from CLM for later steps.
- **Create or Upload Doc**: human task that launches a document generation intake form to gather data.
- **Data Reconciliation**: task for an internal user to review changes to tracked content.
- **Edit Document**: task to review and edit a document.
- **Edit Form / Fill Form / Full Page Edit Form**: tasks to complete/fill eForms (.sxform).
- **Review and Send for External Review**: prepare external review email (notification, subject, recipients) and send.
- **Review and Send for Signature**: prepare and send a document for electronic signature (choose who needs to respond).
- **Review Data**: assign users/task groups to review and populate up to 50 attributes; supports standard AOM/ADM attributes (Party, Type, Value, Effective Date, Expiration Date) and custom attributes. Requires workflow delegated permission.
- **Routing**: assign a task to choose the next path; routing options can come from a comma- or pipe-delimited expression.

**ActionRejected path**: For Choose Users / Choose Documents, enable **Enable the ActionRejected button** and connect a line with "Follow this link if last action output is: ActionRejected" to let users cancel a task and switch activities.

### Engine Workflow Steps (logic & flow)
- **Convert JSON to XML / XML to JSON**: data conversion between JSON strings and XML (use Newtonsoft namespace/`json:Array` attribute when arrays are required).
- **Create Variable from CSV**: ingest a CSV (≤1 MB, ≥2 columns, header row, must be in a CLM folder) into a custom XML variable (≤5 MB); optional ETL configuration; commonly paired with a loop.
- **Decision**: evaluate conditions → route to an output path; Else = default. Example: `If PaymentTerms = "Net 30" → Standard; Else → Non-Standard`.
- **Finish**: final step; the workflow should conclude here. A workflow that stops without reaching Finish shows as "Failure"; without Finish it may show as "Complete" even on failure. Multiple Finish steps are allowed.
- **For-Each Loop / For Loop**: iterate over an XML iterator (serial or parallel) or run a counter-based loop (counter increments per cycle).
- **Get Next Autonumber Value**: retrieve the next auto number.
- **Logger**: log a message in the workflow monitor.
- **Next Loop**: visual marker for the end of a loop (optional, not required for loop function; counts toward activity limits).
- **Resource Variable**: load user/security group info into an Actor variable (Expand Groups required for group input).
- **Rule**: evaluate a condition → True or False.
- **Set Workflow Output**: pass child workflow output to the parent workflow.
- **Set Workflow Process Name**: set the process name shown in reports; parent workflows should set it (sub-workflows inherit).
- **Start**: identifies where the workflow begins.
- **Update Parent Variable**: update a variable in the parent workflow.
- **Update Variable from CSV / Update Variable From XML / Update Variable Value**: set or change variable values (not applicable to system, caret, or Params variables).

### Integration Workflow Steps
- **Add Salesforce Activity History / Add Salesforce Task**: add activity history or tasks to a Salesforce object.
- **Connections**: share data between CLM and purchased connectors (Netsuite Financials, Workday Financials) via Connection/Object Type/Object ID and Create/Update/Get actions.
- **Create New Salesforce Object**: create an object (e.g. Opportunity) with field values.
- **Excel ETL**: use an Excel file as an ETL source with a configuration document/variable.
- **Http Client**: make outbound HTTPS calls (only HTTPS 1.0/1.1). Configure Content, Encoding, Method, Endpoint URL, Headers; capture Response Variable, Response Status Code, Response Headers; outputs Success / Failure / Response Failure.
- **Invoke Web Service**: call a configured web service; optional Retry on Failure, store output in XML variable; outputs Success / Failure / Timed Out.
- **Maestro Workflow**: trigger an existing **Workflow Builder** workflow with a payload (XML converted to JSON). You must have a published Workflow Builder workflow; only your own account's workflows are selectable. Store the Maestro Instance ID in a variable.
- **Salesforce ETL**: retrieve real-time Salesforce data via SOQL into XML; use a configuration document (static query), configuration variable (dynamic query via expression), or a document generation form (no SOQL knowledge needed; form must ship in the same deployment package).
- **Update Salesforce**: update field values of a Salesforce object.

### Scheduling & Communication Steps
- **Email**: send a preconfigured email (From, To, BCC, CC, Subject, Body) to assignees.
- **Timer Trigger**: after a Timeout duration, trigger a custom-defined output.
- **Update Information**: update text in the Info column on Tasks and Workflow Activity pages.
- **Wait for Signal**: hold the workflow until a signal is received through an API; optional timeout output path.

### Visual Aid Elements (not functional steps)
- **Lane / Pool**: resizable labeled boxes for organizing the canvas (e.g. "Rejection Path" and "Approval Path" lanes inside a Pool).

## Variables
Variables are containers the workflow can reference/manipulate. Keep the number limited; prefer XML variables to house multiple data points. Naming: capitalize first letter of each word, use whole words.

### Creatable variable types
- **Date**: stores a date (e.g. EffectiveDate from Params).
- **ID List**: stores multiple document/folder IDs (output of search steps).
- **Params ("Incoming content")**: stores the data that triggered the workflow. Do not modify Params; copy to a new variable to manipulate. For document-generation triggers, `TemplateFieldData` node holds the form field values.
- **Iterator**: points to a repeating node in another XML variable (for loops over table rows like `<Product>` in `<ProductsTable>`).
- **Number**: stores an integer; usable directly in C# expressions.
- **Text**: stores simple text (for rules, email merging, populating step inputs).
- **XML-type**: structured data. Subtypes:
  - **Actor** — represents a CLM user (name, email, user ID) with a predefined schema.
  - **Custom XML** — any structured data; paste/upload XML or define nodes manually.
  - **Document** — structured data points for a document (created date, description, ID).
  - **Folder** — structured data points for a folder (name, description, parent folder ID).

### Limits
Variable Value size limit: 5 MB; Total Variable Value limit: 25 MB (UAT since Apr 5, 2021; production for new accounts since May 14, 2021).

### Create a variable
1. Admin → Workflows → Configuration → open workflow.
2. Select the **Variables** tab → **Create a Variable**.
3. Name, optional description, choose Type, edit schema (Paste XML / Upload XML / manually edit nodes), **Save**.

### Update a variable value
Use the **Update Variable Value** step: select the Variable, set New Variable Value, save, publish, and start the workflow.

### System variables
- `<%#System.Link%>` — task link to the current workflow instance.
- `<%#System.Date%>` — current date (server locale).
- `<%#System.Time%>` — current time (server locale).
- `<%#System.Uid%>` — workflow instance ID; always include in error/failure notification emails.
To capture them, write into a custom variable via Update Variable Value. Access in C# expressions via `GetVariableValue("variable_name")` only within larger expressions.

### Caret (^) variables
Created automatically when an action occurs; names are preceded by `^` (e.g. `^Find Document 1DocumentIds`). Empty if the action did not complete. View in Workflows → Activity → Variables & Values.

## Expressions (Expression Builder)
C# expressions add custom automation to step fields. Open via the icon next to a field on the Step Properties panel → Expression Builder → enter C# → **Save** validates.

Constraints & best practices:
- Max 300 expressions per workflow instance per 15 minutes.
- Use only namespaces from the Docusign allowlist (download from the build-an-expression doc).
- Prefer plain activities over expressions; combine expressions that operate on the same data.
- Use **Current Date** for date-only (account time zone); use **DateTime.Now** only when time-of-day matters (machine time zone, not guaranteed).
- Get an XML variable value: `_context.XmlVariables["xmlvariablename"].ValueString`.
- Get a non-XML variable value: `GetVariableValue("variablename")`.

Common examples:
- Increment: `Convert.ToInt32(GetVariableValue("SetNumber")) + 1`
- Duration: `Current Date.Subtract(DateTime.Parse(GetVariableValue("WF_StepStart")))`
- Add days: `DateTime.Parse(GetVariableValue("InvoiceDocument.Params.Documents.Document.Invoices.InvoiceDate_FormattedDate")).AddDays(30)`
- Add business days (skip Fridays→3 days): loop on `current.AddDays(1)` else `current.AddDays(3)`.
- Trim leading zeros: `GetVariableValue("ContractNumber").ToString().TrimStart('0')`
- Regex-clean filename chars: `System.Text.RegularExpressions.Regex.Replace(GetVariableValue("DocName"), "[\\\\/:*?\"<>|]","_")`
- Parse task comments: `var comment = GetVariableValue("^Approve 1Comments"); ...`
- Update XML node value / add node: use `System.Xml.XmlDocument` with `GetXmlNode("//Documents").OuterXml`, `SelectSingleNode`, `CreateElement`, `AppendChild`, return `doc.OuterXml`.

## Templates
Built-in workflow templates (Admin → Workflows → New Workflow → **Use a Template**):
- **Internal Approval** — review & approve documents (approvers as task groups/users, optional approval order, lock document while out for approval, personalized email, Finish or Kick off a new workflow).
- **Edit Document** — automate document reviews (review & edit a document).
- **Start Another Process** — bypass review and generate customized documents.
- **Negotiation** — collaborate on a document.
- **Routing** — send tasks and documents to participants.
- **Signature** — get documents electronically signed.

## AI-Assisted Data Discovery
Workflows can use advanced AI (Docusign Iris) or legacy AI to discover agreement metadata:
- Use the **"Use AI Data Insights"** step; XML output is documented for Iris.
- Assign tasks to review Iris AI suggestions **before** or **after** they are applied to CLM document attributes; reviewers see assigned suggestions in CLM.

## Workflow Builder (Maestro) Integration
CLM workflows can invoke **Workflow Builder** (Maestro) for advanced eSignature functionality (e.g. SMS/WhatsApp delivery):
1. Define a data model to send Workflow Builder data to CLM.
2. Create a published Workflow Builder workflow that invokes eSignature functionality.
3. In CLM, add a **Maestro Workflow** step, select the Workflow Builder workflow, define a payload (XML that a Convert JSON/XML step turns into JSON), and store the Maestro Instance ID.
4. Define a CLM payload to invoke eSignature APIs (sample payload in the doc).
5. Migrate the CLM workflow from UAT to production and connect to Workflow Builder.

## Bulk Metadata Updates
Bulk document/folder metadata updates can be performed via XML in CLM workflows:
- Build XML directly for updating metadata, or use a manifest file + expressions.
- CSV manifest file templates are provided; the Create Variable from CSV step ingests CSV data.

## Task Groups
- Task groups receive workflow task assignments (organized groups of CLM users). Create via human step assignment ("Create task group") or admin. After creation, members cannot be rearranged. Round-robin assignment applies.

## Send for Signature via Workflow
To send a document for signature using a workflow, use the **Review and Send for Signature** human step (prepare + send) or the **Maestro Workflow** step for advanced eSignature.
