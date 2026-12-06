# Workflow Architecture, Permissions & Failure Handling

## 1. Request Lifecycle

```text
[Power Apps: scrNewRequest]
   │  Validates Title, Category, Description; checks LookUp(RequestID); locks button
   ▼
SharePoint Item Created (Status = Submitted, NotificationStatus = Not Sent)
   │  Triggers Power Automate: "When an item is created" (not on updates)
   ▼
[1. Validate Request & Approver Config]
   ├── Invalid / missing fields or approver lacks '@' ──► Status = Error + LastError ──► Terminate
   ▼
[2. Duplicate & State Guard (Get items by RequestID, ID asc)]
   ├── Status != Submitted OR Item ID != earliest ID for RequestID ──► Log LastError ──► Terminate
   ▼
[3. Create an approval (Standard Approvals — First to respond)]
   ├── Create fails / times out ──► Status = Error + LastError ──► Terminate (Failed)
   ▼
[4. Mark Pending Approval]
   │  Writes Status = Pending Approval, AssignedApprover, ApprovalReference (Approval ID)
   ▼
[5. Wait for an approval]
   ▼
[6. Record Final Decision]
   │  Writes Status = Approved | Rejected, DecisionComments, DecisionAt (UTC)
   ▼
[7. Send an email (V2) to RequesterEmail]
   ├── Succeeds ──► NotificationStatus = Sent (Status retained)
   └── Fails / times out ──► NotificationStatus = Failed + LastError (Status retained!)
```

## 2. Duplicate Protection & SharePoint Trade-Off

- **App layer (`scrNewRequest`):** Generates a stable `varRequestId` (`REQ-yyyyMMdd-HHmmss-<guid6>`). On validation or storage failure, inputs and `varRequestId` are preserved for safe retry. Before calling `Patch`, the app checks `LookUp('Business Requests', RequestID = varRequestId)` and locks `btnSubmit` via `varIsSubmitting`.
- **Flow layer (`Process Business Request Approval`):** Queries `Get items` filtered by `RequestID eq '<id>'` ordered by `ID asc`. If a second row shares the same `RequestID` (or status is no longer `Submitted`), the flow logs `Duplicate RequestID or already-processed status detected; skipped approval.` and terminates without creating a second approval.
- **SharePoint platform constraint:** Enabling SharePoint's *Enforce unique values* on `RequestID` conflicts with SharePoint *Item-level Permissions* (*"Cannot change item-level permissions because this list or document library contains a column that enforces unique values"*). Item-level permissions were prioritized so data-source access control is enforced at the platform layer, while deduplication is handled in both Power Apps and Power Automate.

## 3. Permissions Model

| Principle | Implementation |
|---|---|
| **Requester identity integrity** | Derived exclusively from `User().Email` and `User().FullName`; no editable email field in the form. |
| **Approver authority** | Configured by the maker (`varApproverEmail` / `Assigned Approver Email` environment variable), never supplied by the requester. |
| **Data-source isolation** | SharePoint List **Item-level Permissions** set to *Read items that were created by the user* and *Create and edit items that were created by the user*, complemented by `Filter('Business Requests', RequesterEmail = User().Email)` in `scrMyRequests`. |
| **Approval decision authority** | Enforced by Microsoft Power Automate Approvals service — only the assigned approver can submit a response on the approval task. |
| **Read-only post-submission** | `scrMyRequests` exposes no edit or delete controls. |

## 4. Failure Modes & Safe Manual Recovery

- **Validation or bad approver configuration:** Caught before approval creation; item is set to `Status = Error` with diagnostic text in `LastError` (no false `Pending Approval` or approval task created).
- **Approval creation failure:** Caught by a parallel `Run after: Has failed, Has timed out` branch (`Mark Approval Creation Error`); item is marked `Status = Error` rather than stuck in `Pending Approval`.
- **Notification delivery failure:** Caught by a parallel `Run after: Has failed, Has timed out` branch (`Mark Notification Failed`) that preserves the recorded `Approved`/`Rejected` status, sets `NotificationStatus = Failed`, and writes a clear diagnostic to `LastError`.
- **Remaining partial-failure limit (not exactly-once):** If Power Automate fails in the narrow window *after* `Create an approval` succeeds on the Approvals service but *before* `Mark Pending Approval` writes `ApprovalReference` to SharePoint, an approval task may exist without its reference saved. **Manual recovery procedure:** before resubmitting or re-running a failed flow, support must inspect **Power Automate -> Approvals -> Sent/History** and the flow's native **Run history** for the `RequestID` to verify no active approval already exists.
