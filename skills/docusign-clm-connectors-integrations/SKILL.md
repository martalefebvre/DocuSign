---
name: docusign-clm-connectors-integrations
description: Configure connectors and integrations for Docusign CLM, including connections workflow steps, eSignature (Docusign, AdobeSign, OneSpan), Workday Financials, SAP Ariba, Coupa, Docusign Monitor, IAM/Agreement Manager, Google Docs, and Microsoft 365/Office/Word add-ins.
---

# Connectors and Integrations for Docusign CLM

Source: "Connectors and Integrations for Docusign CLM" (DocuSign, June 2026).

## Overview
- **Connectors**: apps enabling information sharing between Docusign features and third-party platforms (Workday Financials, SAP Ariba, Coupa, NetSuite, etc.).
- **Integrations**: apps embedding Docusign features in third-party platforms (Salesforce, Microsoft 365, Google Docs, eSignature, Monitor, IAM).
- Administered under **Admin → Integrations → Connections** (add/manage/delete connections). Workflow **Connections** step automates data sharing.

## Connections
- **Add**: Admin → **Connections** → Add Connection → select system → credentials → Connect. Multiple instances supported.
- **Manage/Delete**: select connector → Manage Connection (edit name/credentials — doesn't affect configured workflow steps) or Disconnect (⚠ affects existing workflow connection steps).

### Connections in Workflows
Admin → Workflows → drag the **Connections** step → configure: select Connection, Object type, Action (**Create/Update/Get**; for Update/Get set Object id) → Next.
- **Map fields** (Create/Update): Add field → select external fields → Assign CLM variables (or Custom input); arrays/lists support extra fields/lists.
- **Add Response Fields** (Create/Get/Update): Add field → select object fields → Store output in variable.
- **Custom fields**: custom field names don't display; select the custom-field object response fields (e.g. NetSuite `customFieldList > customField` → scriptId/value) to retrieve them.
- **Common errors**: insufficient permissions (grant object permissions to connector user), invalid credentials (update via Manage Connection), missing required fields (incl. custom-required), invalid data type format.

## Electronic Signature Integrations
Configure under **Admin → Electronic Signature** (Integrations/preferences).
- **Docusign eSignature** (Business Pro required): service account with "Account-Wide Rights" + "Send on Behalf of Rights" → Electronic Signature Type = "I am a Docusign Customer" → Designated Sender + password → options (signatures in order, download certificate of completion) → who can take action (Sender + Super Admin, or any user with privileges).
- **AdobeSign**: obtain an integration key (contact Adobe support for authorization → Adobe Sign Account → Personal Preferences → Access Tokens → create token) → Electronic Signature Type = "I am an AdobeSign Customer" → API/Integration Key → Designated Sender email → options (any order, written signature, password protect, expiry).
- **OneSpan**: Electronic Signature Type = "I am an OneSpan Sign Customer" → API key → Designated Sender.
- **Send for signature**: select document → **Send > For Signature** → recipients (≤25) → message → options → Send. Doc checked out while out for signature; verified PDF checked back in.

## Workday Financials Connector
Sync purchase requisitions, supplier contracts, and amendments between CLM and Workday. Start in either system. Requires: Workday tenant (My Account > Organization ID) + hostname (Public Web Service → View WSDL → location element, e.g. `wd5-enterprise-services1.myworkday.com`). Create an **Integration System User** (Session Timeout Minutes = 0; assign integration security groups; exempt from password expiration) and an **Integration Security Group** (Get/Put on Supplier Contracts/Suppliers/Procurement domains; submit business processes; activate pending security policy changes). Supported objects/actions per Workday APIs: Suppliers, Supplier Contracts (Create/Get/Update), Purchase Requisitions (Create/Get), etc.

## SAP Ariba Connector
Sync contract workspaces, contract line items, and suppliers. Create API apps in the **Ariba Developer Console** (App 1 Contract Workspaces Retrieval/Modification/Line Item Download; plus Master Data, Sourcing Project Mgmt, Async Requests, Event Mgmt, Project Document Mgmt, Contract Workspaces State Change, Supplier Data with Pagination) → request API access → Generate OAuth Secret → note Base64 Client ID, Client Secret, API Key. Install from **Docusign App Center** (SAP Ariba Contract Workspaces; or the **Unified SAP Ariba App** with SAP Ariba API Collection dropdown). Configure in Ariba: Intelligent Configuration Manager → Parameters → set `Application.ACM.ThirdPartyCLMSystemIntegration.Enabled/Hostname/URLContext` (+ Pre Award parameters). Initiate Authoring from Ariba contract workspace → Docusign CLM generates doc + workflow → signed copy syncs back.

## Coupa Connector
Sync contracts and source-to-pay (requisitions, contract requests, suppliers, supplier risk). Create OAuth client in Coupa (Setup → Integrations → Oauth2.0/OpenID Connect Clients → Grant Type "Client Credentials", unique Login/Contact Email, select ALL scopes) → Client ID/Secret → site address (`{instance}.coupahost.com`) + OAuth token URL (`https://{{site}}/oauth2/token`). Install **Coupa** app from App Center → Manage Connection → Client Id/Secret/instance. Objects: Approvals, Contracts, Requisitions, Suppliers, EasyFormResponse, Supplier Risk, Legal Agreement (write-file upload). Create Coupa custom fields: `docusignclminitiated` (Boolean, requisitions), `docusignclmlink` (HTML), `docusignclmstatus` (Text). Recommend **Process Automator** in Coupa to trigger CLM workflows via API on requisition submission.

## Docusign Monitor Integration (CLM/CLM+, not CLM.CM)
Requires Docusign Monitor license (org admin enables from Docusign Admin). Widgets (max 10): CLM Document Activity; specific events (document deleted/downloaded, external review sent/complete/canceled, generation form updated, new version); **CLM idle session timeout updated**; **CLM folder security modified**. Alerts: Alert - CLM security setting modified; Alert - Unusual CLM document deletion/download volume (threshold editable). Track events, alert history, recommended actions, CSV download, custom widgets.

## IAM / Agreement Manager
Docusign CLM Integration with the IAM Platform and **Docusign Agreement Manager** (admin permissions; map CLM attributes to Agreement Manager; access agreements from CLM). Obligation Management and Party Management for accounts with IAM plans (NA11/NA21 sites + IAM plan).

## Google Docs / Microsoft 365 / Office
- **Google Docs for Docusign CLM**: install from App Center; add/disable/reconnect connections; private vs shared connections; open a CLM document in Google Docs.
- **Microsoft 365 Connector (App Center)**: install, add/reconnect/disable connections, private vs shared, open documents in Microsoft 365.
- **Docusign CLM AI-Assisted Review Add-In for Microsoft Word**: install; contract review; playbooks (create/edit/delete, rule writing tips, optimization, rule examples, export/import, generate); insert contract clauses; chat.
- **Microsoft Office Add-in for Docusign CLM**: enable Microsoft 365 for the Web connector, download/install/authenticate the manifest, install add-in.
- **Docusign CLM Clause Library Add-In for Microsoft Office**: install manifest add-in for Windows and macOS.
- **Docusign Edit**: install for macOS/Windows; modify documents; update Docusign Edit/SpringCM Edit.
