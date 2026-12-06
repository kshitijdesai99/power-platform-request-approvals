# 3-Minute Interview Walkthrough

## 0:00 – 0:30 | Problem & Architecture
- **Problem:** Ad-hoc business requests over email/chat lack required fields, an explicit decision trail, and clear failure handling.
- **Choice of tools:** Deterministic low-code workflow using **Power Apps** (2-screen canvas app), **Power Automate** (cloud flow + standard Approvals + Outlook), and **SharePoint Lists** (all Standard connectors — no Premium Dataverse licence needed). No LLM was used because the workflow is deterministic.

## 0:30 – 1:15 | Live Submission & Validation (`scrNewRequest`)
1. Open **`Business Request Portal`** -> point out that **Requester** is read-only from `User()` and **Submission ID** (`REQ-...`) is pre-generated.
2. Click **Submit Request** with blank fields -> show client-side validation preserving entered values.
3. Enter a synthetic request (Title, Category, Description) and submit -> explain that the button locks while saving, checks `LookUp` on `RequestID` before `Patch`, and only resets the form and rotates `varRequestId` after storage succeeds.

## 1:15 – 2:00 | Approval & Status Tracking (`Process Business Request Approval`)
1. Open **Power Automate -> Approvals -> Received** -> approve or reject with a comment.
2. Return to **My Requests -> Refresh** -> show the read-only detail pane updated with `Status`, `Approval Ref`, `Decision At`, `Decision Comments`, and `Notification Status = Sent`.

## 2:00 – 2:45 | Reliability, Permissions & Trade-Offs
- **No infinite trigger loop:** Flow uses `When an item is created` (not on updates).
- **No permanent `Pending Approval`:** Uses `Create an approval` -> `Mark Pending Approval` (saving `ApprovalReference`) -> `Wait for an approval`, with an explicit `Run after: Has failed / Has timed out` error branch.
- **Fault-isolated notifications:** If `Send an email (V2)` fails, `Mark Notification Failed` records `NotificationStatus = Failed` while retaining the `Approved`/`Rejected` business decision.
- **SharePoint trade-off:** Prioritized SharePoint **Item-level Permissions** (*Read/Edit items created by the user*) over column-level `Enforce unique values` (which SharePoint disallows together), enforcing duplicate protection in both Power Apps and Power Automate.

## 2:45 – 3:00 | Limitations & Next Steps
- Multi-user permission tests (second requester + unauthorized approver) are currently documented as **Blocked** pending a second tenant account.
- Next step for a multi-user environment: run the two blocked identity tests and test importing `exports/BusinessRequestApprovals_1_0_0_1.zip` into a clean target environment.
