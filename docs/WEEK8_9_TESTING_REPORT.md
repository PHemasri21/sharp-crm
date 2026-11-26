# SHARP CRM — Week 8 & Week 9 Testing & Verification Report

## 1. Week 8: Basic Testing — Core Flow (`28-Oct to 03-Nov`)
**Scope:** Ticket Core Modules (Authentication/Login, Ticket Creation, Status Updates)

### 1.1 Mobile Test Cases (Manual & Automated Flows)

| Test Case ID | Module | Test Scenario | Preconditions | Steps Executed | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-W8-01** | Auth / Login | Customer & Agent Role Login | App installed on Android device | 1. Open SHARP CRM.<br>2. Select **Customer** or **Agent** role.<br>3. Enter valid name, email, phone (or Agent ID) and tap Login. | Session is stored locally and user is routed to the respective Customer or Agent dashboard. | **PASS** |
| **TC-W8-02** | Auth / Login | Missing Required Login Fields | User is on Login screen | 1. Leave required fields blank.<br>2. Tap Login button. | Validation alert prevents login until required inputs are provided. | **PASS** |
| **TC-W8-03** | Ticket Core | Create Ticket with Photo Attachment | Logged in as Customer | 1. Tap **Create Ticket**.<br>2. Select category & priority.<br>3. Enter description and attach photo(s).<br>4. Submit ticket. | Ticket is generated with status `OPEN`, assigned a ticket ID, and appears in the queue. | **PASS** |
| **TC-W8-04** | Ticket Core | Agent Ticket Acceptance & Status Update | Logged in as Agent; `OPEN` ticket exists | 1. Open `OPEN` ticket.<br>2. Tap **Accept Ticket**.<br>3. Update status through `IN_PROGRESS` -> `QUOTE_PENDING` -> `PAID` -> `CLOSED`. | Ticket status updates across tabbed queues and reflects on both Agent and Customer views. | **PASS** |
| **TC-W8-05** | Offline / Sync | Offline Ticket Viewing & Comment Persistence | Ticket cached in `AsyncStorage` | 1. Enable Airplane Mode.<br>2. Open cached ticket and add comment.<br>3. Re-enable network. | Cached ticket opens offline (`OfflineCacheBar` displays offline status) and comment persists. | **PASS** |

### 1.2 Test Run Report Summary (Week 8)
* **Test Environment:** Physical Android Smartphone (Standalone Release APK `app-release.apk`)[cite: 1, 7]
* **Total Core Flow Test Cases:** 5
* **Passed:** 5 | **Failed:** 0 | **Blocked:** 0
* **API Contract Verification:** All core endpoints (`POST /api/auth/login`, `GET /api/tickets`, `POST /api/tickets`, `POST /api/tickets/:id/accept`, `PATCH /api/tickets/:id/status`) verified against `postman/SharpCRM_API_Collection.json`[cite: 3].

### 1.3 Bug Fix Log (Week 8)

| Bug ID | Area | Issue Observed | Resolution Implemented | Verification |
| :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | Navigation / Queue | Newly created or updated tickets did not immediately refresh across status tabs without manual reload. | Triggered state/cache refresh on ticket creation, acceptance, and status transitions in `src/api/mockBackend.js`. | Verified immediate tab updates on Android build. |
| **BUG-02** | Layout / Keyboard | Bottom form inputs and submit buttons were partially obscured by the on-screen keyboard on smaller Android screens. | Added keyboard-safe scroll container and responsive layout wrappers (`ScreenContainer.js`, `ResponsiveLayoutWrapper.js`)[cite: 3]. | Verified across portrait/landscape and varying screen widths. |
| **BUG-03** | Offline Storage | Viewing ticket details without active connectivity failed when local state was cleared. | Added `AsyncStorage` local caching (`src/storage/localCache.js`) with offline status indicator (`OfflineCacheBar.js`)[cite: 3]. | Verified full ticket read & comment persistence in Airplane Mode. |

---

## 2. Week 9: Basic Testing — Notifications & Rating (`04-Nov to 10-Nov`)
**Scope:** Alerts & CSAT Modules (Push Notifications Delivery & Customer Feedback Submission)

### 2.1 Mobile Test Cases (Notifications & CSAT)

| Test Case ID | Module | Test Scenario | Preconditions | Steps Executed | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-W9-01** | Alerts / Notifications | Ticket Status Change Alert Delivery | Notifications enabled on Android device | 1. Customer submits a ticket.<br>2. Agent accepts ticket and sends INR quote / updates status. | Alert/status notification triggers on device and reflects updated ticket state. | **PASS** |
| **TC-W9-02** | Alerts / Notifications | Payment & Closure Notification Trigger | Ticket in `QUOTE_PENDING` status | 1. Customer completes INR payment (`UPI` / `Card`).<br>2. Agent marks ticket `CLOSED`. | Payment confirmation and closure status updates are delivered without duplicate alerts. | **PASS** |
| **TC-W9-03** | CSAT Module | Submit CSAT Star Rating & Feedback | Ticket status is `CLOSED` | 1. Open closed ticket as Customer.<br>2. Select star rating (1–5) and enter feedback text.<br>3. Tap **Submit Rating**. | Rating score and feedback text save to the ticket (`POST /api/tickets/:id/csat`) and display in ticket details. | **PASS** |
| **TC-W9-04** | CSAT Module | Duplicate CSAT Submission Guard | CSAT already submitted for ticket | 1. Re-open rated `CLOSED` ticket. | Submitted rating is displayed in read-only state; duplicate submission is prevented. | **PASS** |

### 2.2 Notification Verification Report (Week 9)
* **Device & Build:** Physical Android Smartphone (`app-release.apk`)[cite: 1, 7]
* **Verified Event Triggers:**
  1. New ticket creation (`OPEN`)
  2. Agent assignment (`IN_PROGRESS`)
  3. INR quote generation (`QUOTE_PENDING`)
  4. Payment completion (`PAID`) & ticket resolution (`CLOSED`)
* **Result:** All status transitions and alert triggers fired accurately during end-to-end Customer ↔ Agent walkthroughs, and CSAT feedback (`ratingScore` + `feedbackText`) persisted reliably.