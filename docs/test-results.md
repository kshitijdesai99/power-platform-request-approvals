# Acceptance Test Results

- **Date:** 7 December 2026
- **Environment:** Microsoft 365 Education tenant (`Default` environment), Standard connectors (`SharePoint`, `Approvals`, `Office 365 Outlook`)
- **Overall Classification:** **Functional demo with access-control validation incomplete** (6 of 6 single-account tests passed live; 2 multi-user permission tests are **Blocked** pending a second tenant account).

## Test Matrix

| # | Test Case | Status | Observed Result & Evidence |
|---|---|---|---|
| 1 | **Submit valid request and approve** | **Passed** | Submitted `Test 1 - Desk Monitor Dock` (`REQ-20261207-022259-de46fe`, Category `IT Support`). Approved in Approvals Center (`ApprovalReference = 88988228-09cf-4d65-a824-10596eb9f7bc`) with comment `Approved for MVP verification`. Verified in `My Requests` and SharePoint: `Status = Approved`, `DecisionAt = 07 Dec 2026 02:28`, `NotificationStatus = Sent`, `LastError = None`. |
| 2 | **Reject a request** | **Passed** | Submitted `Test 2 - Sandbox Access` (`REQ-20261207-022417-18dd92`, Category `Access Request`). Rejected in Approvals Center (`ApprovalReference = e7b32782-fc70-4fae-8539-724d8459911b`) with comment `Rejected - missing cost center`. Verified in `My Requests` and SharePoint: `Status = Rejected`, `DecisionAt = 07 Dec 2026 02:31`, `NotificationStatus = Sent`, `LastError = None`. |
| 3 | **Leave required fields blank** | **Passed** | Clicked `Submit Request` with empty Title, Category, and Description. Red validation banner displayed (`Please complete Title, Category, and Description before submitting.`), form stayed intact, and no SharePoint item or approval was created. |
| 4 | **Repeated click / duplicate `RequestID`** | **Passed** | Button locks via `varIsSubmitting` + `AutoDisableOnSelect` during save; app checks `LookUp` on `RequestID`. Additionally tested flow-level guard by inserting `Test 4 - Duplicate Guard` with Test 1's `RequestID` (`REQ-20261207-022259-de46fe`). Flow set `LastError = Duplicate RequestID or already-processed status detected; skipped approval.` and created **0** additional approvals. |
| 5 | **Missing / invalid approver configuration** | **Passed** | Temporarily set `varApproverEmail = invalid-approver` and submitted `Test 5 - Invalid Approver` (`REQ-20261207-TEST5-APPROVER`). Flow set `Status = Error`, `LastError = Validation or approver configuration error: missing required fields or invalid AssignedApprover.`, and created **0** approvals. Restored valid approver afterward. |
| 6 | **Simulated notification failure** | **Passed** | Created `Test 6 - Notification Failure` (`REQ-20261207-TEST6-NOTIF`) with invalid `RequesterEmail = not-an-email-address`. Approved task `737f9b0b-1621-47ea-90e9-10175ebf3bf9` with comment `Approved - testing notification failure`. Verified `Status = Approved` was **retained**, `NotificationStatus = Failed`, and `LastError = Notification delivery failed; final approval decision retained.` |
| 7 | **Different requester identity** | **Blocked** | **Prerequisite:** A second licensed user account in the same tenant. SharePoint Item-level Permissions (*Read/Edit items created by the user*) and app-level `Filter(RequesterEmail = User().Email)` are configured, but direct cross-user read isolation was not verified with a second login. |
| 8 | **Unauthorised approval attempt** | **Blocked** | **Prerequisite:** A second licensed user account in the same tenant. Native Power Automate Approvals enforces assignee-only responses on the service side, but an unauthorized decision attempt from a different identity was not executed. |

## Visual Evidence

### 1. SharePoint List Schema (`Business Requests`)
![SharePoint List Schema](screenshots/01-sharepoint-list-schema.png)

### 2. Power Apps Canvas App (`scrNewRequest`)
![Canvas App New Request](screenshots/02-canvas-app-new-request.png)

### 3. Power Automate Flow (`Process Business Request Approval`)
![Power Automate Flow Designer](screenshots/03-power-automate-flow.png)

### 4. Solution Packaging (All 6 Components Published)
![Solution Components](screenshots/04-solution-components.png)

### 5. Live App Verification (`My Requests` — Approved Test 1)
![My Requests Approved](screenshots/05-app-my-requests-approved.png)

### 6. Live SharePoint Records (Tests 1, 2, 4 & 6)
![SharePoint Test Records](screenshots/06-sharepoint-test-records.png)

### 7. Solution Export (`BusinessRequestApprovals_1_0_0_1.zip`)
![Solution Export Success](screenshots/07-solution-export-success.png)
