---
name: docusign-clm-user-guide
description: End-user tasks in Docusign CLM, including account setup, search, document management, check-in/check-out, annotations, comments and tasks, Document Preview, Document Review, agreement summary, bookmarks, folders, external review, eSignature, contacts/mailing lists, and task management.
---

# Docusign CLM User Guide

Source: "Docusign CLM User Guide" (DocuSign, 2025). User-facing procedures; see other skills for admin/workflow/reporting topics.

## Overview
- **Login/access**: via SSO or username/password. **Navigation header** contains: **Documents** (or **Agreements** for IAM-plan customers), **Tasks**, **Parties**, **Contacts**, **Reports**, **Search**, and **Profile**.
- **Account types**: `CLM.DS` (Docusign account) vs `CLM.CM` (non-Docusign login/portal). Some features (Agreement Summary, AI) require CLM.DS.
- **Site ID** identifies your CLM instance; each account lives at a specific site (e.g., `uatna11.springcm.com`).
- **Profile/preferences**: Profile menu → set preferences (notifications, search defaults, homepage).

## Search
- **Modernized search** (new default) and **legacy search** available. Use filters (document type, attributes, dates, folder, permission) to narrow results.
- **Saved searches**: run a search → save it for reuse; saved searches appear for quick access.
- **Export/download search results** to CSV for reporting.

## Document Management
- **Upload**: Documents → **File > Upload** → choose file(s). Uploaded docs get attributes applied.
- **Move/Copy**: select doc checkbox → **Edit > Move** or **Copy** → choose destination folder.
- **Delete/Restore**: select doc → **Edit > Delete** → moves to trash; restore from Trash folder.
- **Email**: select doc → **Send > Email** → choose recipients, subject/message, attachment format (**Native**, **PDF/TIFF**, or **Link**).
- **Download**: select doc → **File > Download** (downloads latest version).
- **Merge PDFs**: combine multiple PDFs into one document via document actions.
- **Compare versions**: see "Compare Document Versions With Document Review".
- **Edit with M365**: open in Microsoft Office Online (Word/Excel) for editing; also **Docusign Edit**.

## Document and Folder History
- **Document History** logged for: attributes added/changed/removed, attribute groups changed, document copied/renamed, signature request signed/expired/rejected/failed/delegated, checkout canceled, download justification, bookmarks added/changed, fax submission succeed/fail, reminders scheduled/changed/deleted/processed, Watch List add/remove, sent for external review, external review expires/completes/cancels/resent.
- **Folder History** logged for: folder created/moved/renamed, description set/changed/cleared, moved to trash, attributes changed, fax number assigned/unassigned, pinpoints enabled/disabled, email address added/changed/removed, folder shared, share accessed, security set/changed/removed.
- **Filter history** by: Folder Activity, Attribute Changes, Security Activity, Share Activity.
- **Troubleshooting**: "no history records" → uncheck all filters, confirm activity occurred, verify permission, and confirm the event is a tracked history action.

## Check-In and Check-Out
- **Check out**: Documents → select doc checkbox → **Edit > Check Out**. Locks the doc; only the checker can edit (others can still view/download). Icon shows next to name.
- **Check in**: **Edit > Check In** → **Upload** a new copy or **Select** an existing CLM doc → optional Description comment → **Save**. Saved as a new version in version history.
- **Cancel**: select **Cancel Check Out** to unlock without changes. Docusign Edit also does check-out for editing.

## Document Annotation (Legacy Preview - Pinpoints)
- As of July 1, 2025, most customers use **Document Review** instead of legacy preview.
- **Add pinpoint**: open doc → **Pinpoint** → pick color → click location → enter comment → **Save**.
- **View annotations**: **Pinpoint menu > Show Pinpoint Navigation** → panel lists all annotations.
- **Print annotations**: **File > Download With Comments** → downloads PDF with numbered inline placeholders and a numbered comment list on the last page.
- Note: pinpoints apply only to the version they were made on; not carried to new versions.

## Comments and Tasks (Collaboration)
- Works in **Document Review**. Highlight text → **Add a Comment** → comment box in right margin.
- **@-mention** a user or task group (type `@` + name). **Assign to** dropdown assigns a task. **Post** sends; assignees notified by email.
- **Reply**: open email notification → **View** → reply in right-side margin → **Reply**. A task is resolved by replying to the tagged comment.
- **Resolve task**: **Tasks** nav → select **Resolve Comment** task → document jumps to comment → reply → task marked complete.
- **Comment filters** (Comments tab → Filter): All Comments, Open, Resolved, Mentions, My Comments, By Version. If linked text is removed, the comment auto-resolves.
- **Task groups**: a task assigned to a task group can be **Claim** (assign to self), **Assign** (to another member), or **Reassign**. Requires admin-configured task groups.
- **Comment syncing with Word**: admin must enable "Enable compatibility with CLM comments" (Admin → Documents & Folders > Document & Folder Settings) plus **Show Microsoft Office Markup = Yes**. Word comments ingest on upload (prefixed "External •"); CLM comments export to desktop Word on download. Only desktop Word DOCX supported (not Office Online, Google Docs, Docusign Edit, External Review).
  - Download options: **Download** (with Word comments) vs check **All Comments** (**with CLM comments**).

## Document Preview (Legacy)
- Preview launches when selecting a doc; used to index, apply attributes, view Info, and launch tasks.
- **Rename/describe**: open doc → **Attributes** tab → edit Name/Description → **Save**.
- **Related documents**: **Info** tab → view **Related Documents**, or **Attach** → choose docs → **Apply** → **Save** (doc must already be uploaded).
- **Reminders**: Info tab → reminders icon → **ADD** → template (optional), name, date/time, recipients, subject/message → save. Up to 10 reminders; sent on the chosen date.
- **Send for signature** (legacy): **Send > For Signature** → add docs → add recipients → set **Signing Order** (optional) → **Recipient Type** (Needs to Sign / Receives a Copy / In-Person Signer) → **Recipient Authentication Type** (Phone / SMS / KBA) → subject, message, due date → **Send**.
- **Info tab fields**: Name, Permission, Last modified, Added on, File type, File size, related documents, reminders.
- **Edit PDF tab** (PDFs): extract, rotate, or delete pages.

## Document Review (Modern Preview)
- Central hub for agreement/document operations; default viewing format set by admin (**Admin → Documents & Folders > Document & Folder Settings > Default Document Viewing Format > Document Reviewer**).
- **Compatible extensions** (native preview): TXT, PDF, DOC, XLS, PPT, PPS, RTF, TIF, TIFF, DOCX, XLSX, PPTX, PPSX, JPG, JPEG.
- **Navigation icons**: Details (agreement info, attributes, related docs, reminders), Attributes, Tasks, Activity (workflow status/history), Version History, Comments, Hierarchy.
- **Actions menu**: download, upload new versions, send for review/signature. **Edit menu**: lock/unlock document, Docusign Edit, custom actions.
- **Document state icons**: deleted (can't edit), locked (locked for editing, out for approval/external review, or awaiting signature).
- **Assign attribute groups**: Attributes panel → Edit icon → `+` → select group → **Add** → complete required fields → **Save**.
- **Add/edit attribute groups**: Attributes panel → Edit icon → Delete (`-`) to remove group, `+` to add → **Save**. Only one group edited at a time; custom groups are CLM-only.
- **AI Extension**: Attributes panel → Document Details → Edit icon → accept/undo AI-suggested attributes, view source section, step through multiple suggested values, or enter manually → **Save**/Discard Changes.
- **Compare versions**: **Version History** → **Compare to current version** → pick a version (or **Select document** for a different doc). Added content = red underline; removed = strikethrough.
- **Agreement hierarchies**: **Hierarchy** icon → **Select File** for Parent/Child documents (max **6 document levels**; requires admin-enabled Party Management). Remove via Edit icon → Delete.
- **Document relationships**: Related Documents → **Attach** → choose docs → **Attach** (a doc already related elsewhere errors; choose to disassociate).
- **Reminders**: Reminders section → `+` → Reminder Name, Date/Time, "Send reminder to" email, optional subject/body → **Save**. Cannot send to email outside your Docusign environment.
- **PDF editing**: **Edit > Extract** (pages into new file(s): Start/End Page, New File Name, Save To, Create Another File), **Edit > Rotate** (Start/End Page, Page Rotation: right 90°, left -90°, 180°; saved as new version), **Edit > Remove** (Start/End Page; saved as new version). Admins can disable these actions.

## AI-Assisted Discovery of Agreement Attributes (Docusign Iris)
- Surfaces key agreement data as attribute suggestions in Document Review's Attributes tab; requires admin **Account Settings > Enable attribute suggestions** and Document Review as default.
- Availability: CLM accounts get suggestions for ~12 standard fields (Agreement Type, Annual/Total Contract Value, Effective/Execution/Expiration Date, Governing Law, Initial Term Length, Jurisdiction and Venue, Language, Party, Title). CLM+ / AI Extension / IAM-plan accounts get all standard fields (+ custom fields if IAM extraction set up).
- Not for CLM.CM, CLM Essentials, IL4 sites. Limits: 100 MB / 500 pages / OCR first 100 pages; only DOC, DOCX, HTML, JPEG, PDF, PNG, PPSX, PPT, PPTX, RTF, TIF, XLS, XLSB, XLSX; languages EN/FR/DE/JA/PT/ES. No AI for cascading sets, auto number, dynamic dropdown, number, read-only, users/groups.
- **Use**: open doc → Attributes icon → expand **Attribute Suggestions** (AI icon marks discovered values; select to see highlighted source area) → for IAM accounts also review **Groups** → edit group → **Accept** / step through values / edit manually → **Save**.

## Agreement Summary (AI-generated)
- Uses Generative AI to summarize key agreement parts in Document Review; for CLM+ or AI Extension customers (CLM.DS only). Enabled by default with AI Extension; for CLM+, admin checks **Admin → Account Settings → Enable Agreement Summarization** (AI Settings) and sets **Default Document Viewing Format = Document Reviewer**.
- **Validate**: open doc → View mode → AI-generated summary (tagged **AI-Generated**) → **Edit Summary** → read → **Accept** (or type your own) → **Save**. CLM removes the tag and writes the validated summary to the version record. Word/PDF (non-image) in English only.

## Bookmarks
- Documents → navigate to folder → **File > Create > New Bookmark** → Name this link, This link's URL, optional Link Description + attribute groups → **Save**. Opens inline/new window/new tab. Attributes make bookmarks searchable/reportable.

## Folders
- Documents → navigate to location → **File > Create > New Folder** → name, optional description → **Save**. Create subfolder hierarchies as needed.

## External Review
- Send docs to external parties for review/correction; revised docs resubmitted via email reply or upload, matched and ingested as new versions.
- Limits: combined file size **25 MB**; email submission only for **PDF and DOCX**; workflow step max **10 docs**.
- **Send**: select doc → **Send > For External Review** → Add Documents (optional) → recipient email (+ **Also Notify**) → subject/message/due date → customize template → **Preview** → **Send**.
- **Complete via email reply**: reply to the original email with the revised document attached (or no attachment if no changes). Requires admin account setting **Enable External Review Completion by Email** (not default). Success → "Your review is complete" email.
- **Complete via upload**: open email → **Review Document** link → secure page → **Start Review** → **Download** each doc → make changes → **Select a File** → choose corresponding document → **OK** → comments → **Complete**.
- **Review/match returned docs**: open "You have documents to compare and match" email → **Match Documents** → per doc: choose matching replacement (newer version), **Save as new file**, or **Delete** → **Next File** → **Review Changes** → (optional add files: replace or Save as new) → message → **Complete**. Unmatched docs email the original sender. Essentials users must tag a party when adding docs.

## Docusign eSignature Integration
- Send CLM-managed documents for eSignature. Doc is **checked out** while out for signature; signed Docusign-verified PDF is **checked in** (individually) as a new version. Certificate of completion can be uploaded.
- **Send**: Documents → select doc → **Send > For Signature** → complete wizard.
- **Preview and Edit Signature Fields**: before sending, add signature tags, two-factor auth, custom tags.
- **Signing Order**: requires admin **Admin > Integrations > Electronic Signature Settings** enable. Check **Set Signing Order** on Recipients tab → reorder numbers. Supports mixed signer order. (Delimited email lists in one workflow variable all get the envelope simultaneously — split into own variables for ordering.)
- **In-Person Signer**: Recipient Type = **In Person Signer**; signer uses the Host's device; Host receives the emailed doc and owns the eSignature account. Host email/name entered in Signer Settings; auth: SMS / KBA / None.
- **Expiration**: expiration day = last signable day (default **3 days** incl. weekends); after expiry the workflow fails unless a failure path exists; manual sends must be resent.
- **Troubleshooting** ("Designated Sender fails" / USER_AUTHENTICATION_FAILED with SSO): admin → **Profile > Go to Admin > Users** → select user → **Security** → **Login Policy = Identity Provider or Username/Password** so the designated sender can authenticate.
- **Third-party/physical signatures**: Send for Signature supports physical signing — a barcoded cover page is appended; signed fax returned is versioned as PDF. Recipients need not be CLM users.

## Reports
- **Reports** tab lists available reports; permission-based (view/create/edit/export/delete). See the "docusign-clm-reporting" skill.

## Contacts and Mailing Lists
- Contact management disabled by default (admin must enable). Contacts = address book individuals for sending docs; contacts are **not** shared automatically.
- **Create**: Contacts → **New Contact > New Contact** → **Shared Contact** Yes/No, optional Group Memberships, profile info → **Save**.
- **Edit**: Contacts → select contact → change fields → **Save**.
- **Share**: Contacts → select contact → **Shared Contact = Yes** → **Save** (visible to all users).
- **Mailing list**: Contacts → **New Contact > New Mailing List** → name, description, **Add List Members** (filter by role/contacts/groups/mailing lists; selecting a group adds all members) → **Apply** → **Save**.
- **Edit mailing list**: Mailing Lists tab → select list → add/remove members, change name/description → **Save**.
- **Send to mailing list**: Documents → select docs → **Send > Email** → Reply-To (optional), **To** field (filter by permission profiles/contacts/groups/users/mailing lists), subject/message, attachments (add more via **Select Items**), format (**Native / PDF/TIFF / Link**) → **Send**.

## Party Management
- **Parties** tab (if enabled by admin) → view/upload contracts, capture data, manage agreements per party. See the "docusign-clm-parties-agreements" skill.

## Task Management
- **Tasks** nav = central inbox. Requires admin **Account Settings > Enable updated task management page** for the modern layout.
- **Customize columns**: Tasks → gear icon → toggle switches (blue/right = visible) → **Apply** (drag to reorder). Users control their own columns.
- **Reassign**: select task → **Reassign** → choose user or task group → **Select**.
- **Unassign**: select task → **Unassign** → confirm → **Unassign**.
- **Claim**: select task → **Claim**.
- **Managed users**: users whose profile **Managed By** = your login → **Managed Tasks** view → Claim / Reassign / Unassign for them.
- **Other task-group members**: open a member's task directly (select task name) and complete it (e.g., cover for vacation).
- **Unassigned view**: **Select Task View > Unassigned** (number shows count; only for task-group members, only if unassigned tasks exist) → **Claim** or **Assign** to another member. Comment-created tasks must be managed inside the document, not here.
- **Unified task view**: cross-app (CLM + eSignature) task management; **Tasks** nav. Enabled by default for new customers; existing customers enable **Account Settings > Enable unified task management page**. Not for FedRAMP/IL4/CLM.CM/CLM Essentials. Don't set Tasks as the homepage (navigation issues).
