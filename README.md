# Power Platform Business Request Approvals (MVP)

A minimal, deterministic business request intake and approval workflow built natively on **Microsoft Power Apps**, **Power Automate**, and **SharePoint Lists** (Microsoft Lists).

> **Project status:** Functional demo verified end-to-end across all core single-user approval, rejection, validation, duplicate-guard, invalid-approver, and notification-failure paths; multi-user access-control tests remain **Blocked** pending a second tenant identity (see [docs/test-results.md](docs/test-results.md)). Personal demonstration project — independent of any employer or production tenant.

## What Was Built

| Component | Name | Purpose |
|---|---|---|
| **Data Source** | `Business Requests` (SharePoint List) | Stores request records, status transitions, approval reference, comments, timestamps, notification status, and support diagnostics. Configured with item-level permissions (*Read/Edit items created by the user*). |
| **Canvas App** | `Business Request Portal` (Tablet, 2 screens) | **New Request** (`scrNewRequest`) with required-field validation, read-only authenticated requester (`User()`), stable `RequestID` retry protection, and submit lock. **My Requests** (`scrMyRequests`) with refresh and read-only detail pane. |
| **Cloud Flow** | `Process Business Request Approval` | Triggers on item creation only (`When an item is created`), validates fields and approver config, guards against duplicate `RequestID`s, creates & waits on native Power Automate Approvals, records the decision, and sends email notifications without resetting the final decision on delivery failure. |
| **Solution Package** | `Business Request Approvals` (`v1.0.0.1`, Unmanaged) | Packages the Canvas App, Cloud Flow, `Assigned Approver Email` environment variable, and 3 Standard connection references (`SharePoint`, `Approvals`, `Office 365 Outlook`). |

### Why SharePoint Lists Instead of Dataverse?

In the target M365 environment (`Default` environment), custom Dataverse table creation was restricted by environment privileges and the Dataverse connector required a Premium licence. SharePoint Lists (Microsoft Lists) is included as a **Standard** connector alongside **Approvals** and **Office 365 Outlook**, and supports native **Item-level Permissions** (`Read items that were created by the user` / `Create and edit items that were created by the user`).

## Workflow & App Preview

### Power Automate Cloud Flow (`Process Business Request Approval`)
![Power Automate Cloud Flow — Process Business Request Approval](docs/screenshots/03-power-automate-flow.png)

### Power Apps Canvas App (`Business Request Portal` — Live Approved Record)
![Power Apps Canvas App — My Requests](docs/screenshots/05-app-my-requests-approved.png)

## Repository Layout

```text
├── README.md                                  # Overview & reproduction guide
├── exports/
│   └── BusinessRequestApprovals_1_0_0_1.zip   # Real unmanaged Power Platform solution export
├── src/
│   ├── solution/                              # Unpacked solution XML, flow JSON, env variable
│   └── canvas-app/                            # Unpacked .msapp source, controls & AppChecker SARIF
└── docs/
    ├── workflow.md                            # Lifecycle, deduplication, permissions & recovery
    ├── test-results.md                        # Observed live test results & blocked items
    ├── demo.md                                # 3-minute interview walkthrough
    └── screenshots/                           # Real build & test screenshots (synthetic data)
```

## Reproduction Steps

### Prerequisites
- Microsoft 365 work or school account with Power Apps, Power Automate, SharePoint / Microsoft Lists, and Exchange Online (all **Standard** connectors — no Premium licences required).
- Three active connections in your target Power Platform environment: **SharePoint**, **Approvals** (*Standard approvals*), and **Office 365 Outlook**.

### Step 1 — Create the SharePoint List
Create a blank list named **`Business Requests`** on your SharePoint site / personal Lists site with these exact columns:

| Column | Type | Required | Options / Default |
|---|---|---|---|
| `Title` | Single line of text | Yes | Built-in |
| `RequestID` | Single line of text | Yes | Plain text (*Enforce unique values = No* — required for item-level permissions; see [docs/workflow.md](docs/workflow.md)) |
| `Category` | Choice | Yes | `IT Support`, `Access Request`, `General` |
| `Description` | Multiple lines of text | Yes | Plain text |
| `RequesterEmail` | Single line of text | Yes | Authenticated email from `User().Email` |
| `RequesterName` | Single line of text | No | Authenticated name from `User().FullName` |
| `SubmittedAt` | Date and time | No | Include time = Yes |
| `Status` | Choice | Yes | `Submitted`, `Pending Approval`, `Approved`, `Rejected`, `Error` (Default: `Submitted`) |
| `AssignedApprover` | Single line of text | No | Set by flow only |
| `ApprovalReference` | Single line of text | No | Power Automate Approval ID |
| `DecisionComments` | Multiple lines of text | No | Plain text |
| `DecisionAt` | Date and time | No | Include time = Yes |
| `NotificationStatus` | Choice | No | `Not Sent`, `Sent`, `Failed` (Default: `Not Sent`) |
| `LastError` | Multiple lines of text | No | Plain text (no secrets/payloads) |

Then open **List Settings -> Advanced settings -> Item-level Permissions**:
- **Read access:** *Read items that were created by the user*
- **Create and Edit access:** *Create items and edit items that were created by the user*

### Step 2 — Import the Solution
1. Open [Power Apps](https://make.powerapps.com) -> **Solutions** -> **Import solution**.
2. Upload [`exports/BusinessRequestApprovals_1_0_0_1.zip`](exports/BusinessRequestApprovals_1_0_0_1.zip).
3. Rebind the 3 **Connection References** (`SharePoint`, `Standard approvals`, `Office 365 Outlook`) to your own connections.
4. Set the **`Assigned Approver Email`** (`new_AssignedApproverEmail`) environment variable to your designated test approver email.

### Step 3 — Rebind Site/List & Approver Value
Because SharePoint site URLs and list GUIDs are tenant-specific:
1. Open **`Business Request Portal`** in Power Apps Studio -> remove the old `Business Requests` data source -> add your new `Business Requests` list -> **Save & Publish**.
2. Open **`Process Business Request Approval`** in Power Automate -> update `Site Address` and `List Name` (`Business Requests`) on the trigger, `Get items`, and `Update item` actions -> verify `Init Approver Email` (`varApproverEmail`) points to your designated approver email (or environment variable) -> **Save** and ensure the flow is **On**.

> **Import verification note:** The solution package was exported directly from the live build (`v1.0.0.1`), and its contents were verified locally by unpacking `exports/BusinessRequestApprovals_1_0_0_1.zip`. A clean re-import into a second isolated environment was not executed because only one `Default` environment is available in this tenant.

## Quick Verification (Demo)
See [docs/demo.md](docs/demo.md) for the 3-minute walkthrough, and [docs/test-results.md](docs/test-results.md) for all observed test runs and screenshots.

## Known Limitations
- **Multi-user permission tests unverified:** Only one tenant identity was available; SharePoint item-level permissions and native Approvals assignee checks are configured, but cross-user read and unauthorized-approval tests remain **Blocked**.
- **At-least-once / partial failure window:** If a failure occurs between `Create an approval` succeeding and `Mark Pending Approval` saving `ApprovalReference`, an orphaned approval may exist; manual recovery must check Approvals Center before retrying.
- **MVP scope exclusions:** No attachments, editing/cancellation after submission, multi-stage approvals, reminders, or LLM components.
