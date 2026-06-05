Here is the content converted into a clean, professionally formatted `README.md` file. It includes a standard GitHub layout with badging, structured typography, code blocks, and clear visual hierarchy so it looks great on a repository or portfolio.

```markdown
# DDRTS (Document Distribution & Routing Tracking System)

[![Django Version](https://img.shields.io/badge/Backend-Django%20%2F%20Python-green.svg)](https://docs.djangoproject.com/)
[![Frontend](https://img.shields.io/badge/Frontend-Bootstrap%20%2F%20Tabler%20UI-blue.svg)](https://tabler.io/)
[![Database](https://img.shields.io/badge/Database-SQLite-lightgrey.svg)](https://www.sqlite.org/)

A Django-based workflow system that simulates real-world document routing inside organizations such as government offices or enterprise departments. The system allows documents to be created, routed, acknowledged, rejected, and tracked across departments with a full audit history.

---

## 🚀 Features

### 📥 Inbox System
The Inbox shows all documents currently assigned to the logged-in user’s department. Each document displays:
* **Current department:** The office currently holding the file.
* **Last action taken:** (e.g., `Route` / `Ack` / `Reject`).
* **Source department:** Where the document originated.
* **Destination department:** Where it was sent.
* **Last activity timestamp:** For real-time urgency tracking.

> 💡 **Impact:** This gives users a clear, unambiguous view of what documents they are currently responsible for.

### ⏳ Pending Actions
Shows documents that require urgent attention from the department. A document appears here *only* if:
1. It was routed to the department.
2. It has **NOT** been acknowledged yet.
3. It has **NOT** been rejected after being routed.

> 💡 **Impact:** This ensures users only see active tasks that require action, drastically reducing clutter and confusion.

### 📤 Sent Documents
The Sent view shows documents that were recently processed or forwarded by the user’s department. This is based on routing history rather than current ownership, allowing users to track:
* What they sent
* When it was sent
* Where it was forwarded

### 🔁 Document Routing
Documents can be seamlessly forwarded from one department to another. When routing a document:
* A routing record is created in `RoutingHistory`.
* The document’s current department status updates automatically.
* The action is logged with custom remarks and a timestamp.

### ✅ Acknowledge Action
Acknowledging a document signals: *"The department has received and accepted the document."*
* System validates that it was properly routed to the department first.
* A new history record is created (`ack`).
* The document remains tracked under the current department for internal action.

### ❌ Reject Action
Rejecting a document signals: *"The document is not accepted and should be returned."*
* System verifies routing validity before allowing a rejection.
* A `reject` record is logged in the history.
* The document is automatically returned to the previous department.

---

## 🧾 Routing History (Audit Trail)

Every action in the system is recorded in `RoutingHistory` to ensure total transparency. Each record includes:

| Field | Description |
| :--- | :--- |
| **Document Reference** | Unique identifier for the document track. |
| **From / To Department** | The origin and destination of the structural move. |
| **Action Type** | Logged as `route`, `ack`, or `reject`. |
| **User** | The exact user who performed the action. |
| **Timestamp & Remarks** | Precise time of the event and the user's justification text. |

---

## ⚙️ System Design & Safety Rules

### 👤 Department-Based Access
Users belong to specific departments through a custom `UserProfile` model. This structural logic enables:
* Department-specific inboxes.
* Department-based workflow control.
* Role separation per organizational unit.

### 🛡️ Workflow Safety Rules
The system enforces strict backend validation rules to prevent data corruption:
* **No False Approvals:** Cannot acknowledge a document not explicitly routed to your department.
* **No Floating Rejections:** Cannot reject a document without a valid, traceable routing history.
* **State Protection:** Cannot process invalid workflow states; all database operations are **transaction-safe** to ensure atomic consistency.

### 🧠 Core Architectural Models
The system is built around three core models using the **Service Layer Pattern**:
* `Document` → The main entity being processed.
* `Department` → The organizational unit.
* `RoutingHistory` → Full lifecycle tracking of document movement.

---

## 🖥️ Frontend & API Architecture

### Frontend Features
* **Dynamic Tables:** Clean, tabular displays for Inbox, Sent, and Pending status views.
* **AJAX-Based Actions:** Built using the native JavaScript **Fetch API** for instant UI updates without whole-page reloads.
* **Route Modal:** Includes an intuitive department selector.
* **Security:** Every request is strictly CSRF-protected.

### 📊 System URL Endpoints

```route
/                             → Inbox view
/pending                      → Pending actions
/sent                         → Sent documents
/documents/<id>/ack/          → Acknowledge action
/documents/<id>/reject/       → Reject action
/documents/<id>/route/        → Route action

```

---

## 🔌 Tech Stack

* **Backend:** Django (Python)
* **Database:** SQLite (development environment)
* **Frontend:** HTML5, Bootstrap with the **Tabler UI** dashboard kit, Vanilla JavaScript
* **Architecture:** Service Layer Pattern (separating views from business/routing logic)

---

## 📌 Key Highlights

* **Enterprise-Style Workflow:** Simulates complex, real-world multi-department routing.
* **Bulletproof Integrity:** Transaction-safe operations with an unalterable audit trail.
* **Modern UX:** Fast, real-time UI interactions using modern AJAX architectures.

