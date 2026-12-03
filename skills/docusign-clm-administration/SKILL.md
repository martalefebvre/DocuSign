---
name: docusign-clm-administration
description: Administer Docusign CLM and CLM.CM, including account settings, users, groups, security, delegated permissions, tasks, component packaging, document management, dashboards, and SSO.
---

# Docusign CLM Administration

Source: "Docusign CLM Admin Guide" (DocuSign, March 2026).

## Overview
Docusign CLM is a secure document-management platform for generating documents, collaborating with stakeholders, and automating business processes. Administrators maintain account management, user management, product integrations (e.g. Salesforce), automated workflows, and reporting.

Two admin personas:
- **Organization administrators** — set up the account, CLM Admin users, users, and groups (in Docusign Admin).
- **CLM administrators** — administer the CLM account (permission profiles, security, workflows, etc.).

Account types:
- **Docusign CLM** — users/groups managed in **Docusign Admin**.
- **CLM.CM** — users/groups managed on the **Users** page in the CLM Admin section.
Identify your type before following procedures.

## Requirements & Support
- Any connection to CLM must use **TLS 1.2**.
- PC: Windows 10+, .NET Framework 4.0, Visual C++ Runtime. Mac: macOS 10.14 (Mojave)+.
- Browsers: latest Chrome, Firefox, Safari, Edge. No dedicated Android/iOS app; some features may not work in mobile browsers.

## Service Limits (key ones)
- Doc upload: max 1.5 GB; 20 documents at once (menu/drag-drop).
- Folder: 10,000 direct child objects max; 100 subfolders shown in the folder tree (all still accessible by browsing).
- Doc/folder names: 255/100 chars; cannot begin/end with space, cannot end with period; prohibited special chars `/\:*?"<>|` (# and & auto-replaced in EOS folders).
- Document versions: 1000 max.
- Preview: 250-page limit; TXT 1 MB / other files 256 MB.
- eSignature from CLM: 25 MB per envelope (100 MB with chunked upload enabled — request from Support).
- Reporting: 5,000 records per CSV export.
- Search: 1 MB extracted/indexed content per doc; 268 MB max indexable file; 100 results (legacy, up to 1000 on request) / 1000 (modernized).
- Attributes: 400-char values; 50-char attribute-group/attribute names; >10,000 CSV rows degrades performance.
- Workflows: 300 expressions/instance/15 min; 5 MB per variable, 25 MB total variables (UAT + new prod accounts); 100 workflows started/hr (UAT) / 1,000 (PROD); 100,000 activities/instance (older revisions) / 10,000 (newer); 5,000 consecutive synchronous activities; workflows auto-abort after 365 days (PROD) / 90 days (UAT) under Executing/Paused.
- External review (manual): 25 MB combined.

## First Steps for an Org Administrator
1. Log on to Docusign eSignature with org admin credentials.
2. Open the Docusign Admin Dashboard.
3. Create a CLM administrator for your organization.

Org admins: create an organization from eSignature Admin (Organization Name → link accounts), create/assign a CLM Admin, add CLM User/CLM Viewer profiles to users, create/manage groups.

## Account Settings
Admin → **Account Settings** (Account Management):
- **Languages**: enable languages (Dutch, English, French, German, Japanese, Portuguese (Brazil), Spanish (LatAm/Spain)). Disabled languages fall back to default. Non-supported languages can be stored (use UTF-8) at your own risk; customer-generated content may cause doc-generation problems.
- **Default Currency** (requires Party Management): AUD, BRL, CAD, EUR, GBP, JPY, MXN, USD (default). Changes display only; does not update contract value (manual conversion).
- **Multi-recipient emails**: send individually (default) or one email to all (max 50 recipients).
- **External Review Completion by Email** (default off): PDF/DOCX only; reviewer replies with revised docs → ingested as a new version.
- **Trash**: permanent removal, retention limit, and document rules/schedules to auto-trash documents.

## Navigation & Actions
Admin → **Navigation & Actions** (Account Management):
- Customize navigation header + Actions menu per group or account; set an **account homepage** (default Documents page); add **custom actions** to the Actions menu (name, description, language, action behavior, open-in window, icon, pass user info); rename the Actions menu.

## Task Management
Admin → **Task Management** (or Task settings):
- Enable the updated Task Management page, task completion screens.
- Show/hide task columns; reassign, unassign, claim tasks; manage tasks for managed users; perform tasks of other task-group members; view unassigned tasks and assign them; enable/disable **Unified Task Management**; access the **Docusign Unified Task View**.

## Security
### Security Access Levels (CLM and CLM.CM)
Documents/subfolders inherit parent-folder security. Explicit permissions override group permissions. Access rights: **No Access, View, View & Create, View & Edit (default), View, Edit, & Delete, View, Edit, Delete, & Set Access**. Set per permission profile, user, or group. Use "View Permissions for All Users" (first 1,000 results). Admins/super admins have full access by default.

### CLM.CM Account Security (super admins)
Admin → **Security Settings**: session timeout, IP address restriction (Allow/Deny, comma-separated, RegEx ranges), password strength/expiration/reuse, 2-Step Verification (account-wide, optional 30-day grace), clickjack protection (safelisted framing domains), Salesforce authentication, login agreement prompt, sharing controls (public share on/off, view public docs).

### Device Management (CLM.CM)
Admin → **Device Management**: select a user → See Activity, Revoke a device, Revoke All (logs user out and deletes local content).

### Two-Factor / Two-Step Verification (CLM.CM)
Enable account-wide (Admin → Security Settings → Enable 2-Step Verification). Users: My Preferences → 2-Step Verification → On, then set up via Google Authenticator (QR scan or manual setup key; 6-digit code each login).

## Support Access
Help icon → **Grant Support Access** (choose duration, reuse or reset permissions, agree to terms). A "Docusign Support" user is created on first grant; do not delete it. Manage its permissions via Admin → Users → Docusign Support (persona, groups, managed by). Revoke via Help → Grant Support Access → Revoke access.

## Notifications (CLM.CM)
- Users: notifications for folder/document activity; delivery via real-time email, single digest, or notification counter (profile → My Preferences → Notification Preferences).
- Super admins: user-account notifications (enable/disable/change permission profile) and external-review notifications (reviewer/CC/sender completes or cancels) under Account Settings → Notifications.

## Component Packaging
Package CLM components (folders, attribute groups, eForms, etc.) as `.spackage` to transfer between accounts/environments (UAT ↔ PROD). Not for mass content migration.
1. Admin → **Deployment** → name/description → options (Auto Install, Overwrite existing, Include account settings, branding, nav/menu/toolbar customizations) → select components (folders can include documents + group security; forms can include submitted form documents) → Choose Storage Location → Save.
2. Download `.spackage` from source, upload to destination (Documents → File → Upload), double-click, **Install**. Needs View+Edit on the file to access and CLM admin to install. Package can't be edited in destination; reinstall to restore.

## Users & Groups
- **User management (CLM)**: Docusign Admin — add/edit users, groups, bulk actions.
- **Bulk update (CLM)**: Admin → Users → **Bulk update** → Export CSV template → edit → upload → Submit (updates Persona, ManagedBy, DelegatedPermissions, MailingLists). Uses Email column to locate users; can't add new users. Email notification on completion.
- **User management (CLM.CM)**: Admin → Users → New User (Login Name unique, Permission Profile, Delegated Permission, Persona, Managed By, Group Membership, Enable/Disable date, password-forever option, Send Email activation, profile info). Login name 2–100 chars, can't change after set.
- **Bulk import users (CSV)**: header row values — Email (required), FirstName, LastName, Role (default Full Subscriber), Groups (pipe-delimited), RemoveGroupsNotListed (default true), Active, Title, Department, Company, Address1-3, City, State, PostalCode, PhoneNumber, FaxNumber, Persona, ManagedBy, SendActivationEmail, EnabledStartDate, EnabledEndDate, PortalUser, ExemptFromUserSync.
- **User roles (CLM.CM)**: Guest, Limited Subscriber, Full Subscriber, User Administrator, Super Administrator.
- **User states (CLM.CM)**: Active, Inactive (can be in task groups; tasks can be allocated), Enabled, Disabled (in groups OK but no tasks allocated).
- **Email address functions**: unique identifier per user; recommend assigning workflow steps/tasks to groups or task groups rather than users; email mismatches can break File It widget/document generation.

### Permission Profiles
- **Docusign CLM** (assigned in Docusign Admin): **CLM Admin** (full admin; ≥1 required), **CLM User** (common; folders/docs/tasks, run reports, change password), **CLM Viewer** (guest; upload/view docs, search, complete eForms, change password).
- **CLM.CM**: Guest, Limited Subscriber, Full Subscriber, User Administrator, Super Administrator (highest; full repository access).

### Usernames (CLM)
Unique per environment, tied to one account; 3–100 chars, starts alpha/numeric; can't change after set; only super/user admins set them. REST API: pass username+email (defaults to email). SOAP: email = username. Bulk import: optional Username column (defaults to email). Multi-account users get per-account usernames (default account keeps email; others append Account ID).

## Delegated Permissions (limited admin rights)
- Only for CLM User profile (CLM) or Full Subscriber (CLM.CM).
- Create: Admin → **Delegated Permissions** → New Delegated Permission → name → select administrative areas → Save.
- Assign: Admin → Users → select user → Delegated Permission dropdown → Save.
- Available permissions: Document Generation; Object Mapping (AI tools; not CLM.CM); **Workflow & Automation** (workflows, smart rules, schedules, forms, reminder templates — engine respects folder security); UI Preferences (branding, navigation, actions); Security (two-step verification, logon restrictions, SAML SSO, password strengths); Attributes & Auto Numbers (attribute groups, auto numbers, import mappings); Inbound Folder Content (fax/email); Create, Edit and Delete Any Report; Integrations (Salesforce, eSignature, REST API); Users (users + task groups).

## Groups (CLM.CM)
Admin → **Groups** → New Group → name → Add Group Members (search users/groups; adding a group adds all its users) → Save. Define a group's security: Documents → select folder → Manage → Security → add group → choose security level → Save.

## Dashboards
Dashboard page → Add → Dashboard (name; Personal or later **Shared Dashboard** visibility → choose users/groups or Share with entire account). Shared dashboards don't grant additional access; recipients can't modify or add widgets. Add widgets: Add → Widget → drag onto dashboard. Widgets: Folder, Folder watchlist, My watchlist, Recent documents, Report, Saved Search, Search, Workflow inbox.

## Document Management
- Customize menus/toolbars (Admin or super admin): create custom menu items; customize document actions.
- **Document Classification**: customize and hide document types.
- **SFTP**: upload public key for auth; connect via SFTP; check limitations.
- **Public links**: create/remove public share links on folders.
- **eForms**: create/enable/edit/disable; enable/disable edits to submitted eForms; convert public↔private (CLM.CM); access public eForm.
- **Import bulk metadata**: custom CSV data file → attribute import mapping → document rule → activate upload.
- **Split PDF**; create explicit/recurring **Schedules**; **XPath**; interactive preview; writeback to Salesforce.
- **Template mapping** for document generation; markup documents for template creation; template map spreadsheet.
- **Custom Clause Libraries**: create a clause library; add custom clauses for document generation.
- **Agreement Actions**: Archive to Agreement; Start Workflow.

## SSO & Authentication (CLM.CM)
- Disable/enable password logon for SSO users (account default vs specific user; user admins set defaults, only super admins per-user).
- **SAML 2.0**: configure an identity provider (Entity ID, Assertion Consumer Service URL, Signing); SP-initiated SSO; ADFS (relying party trust, data source, claim rules, authorization rules, testing); install SSO certificate.
- **OAuth authorization** configuration.
- **Okta**: add the CLM.CM app, configure SAML 2.0, configure SCIM, provisioning options, groups, authentication.
- **OneLogin**: add the CLM.CM app, users/groups, parameter values, create users, assign roles/personas, provision with/without admin approval, provision mapping.
- **Salesforce identity provider**.
