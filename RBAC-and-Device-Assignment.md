# Role-Based Access Control (RBAC) & Recording Device Assignment

The platform implements a three-tier hierarchical access control model integrated with **Active Directory (LDAPS)** and **Cisco Unified Communications Manager (CUCM)**.

---

## 1. Roles & Responsibilities

| Role | System Name | User Provisioning (AD) | CUCM Recording Control | Device Assignment | Calls & Directory Visibility |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Administrator** | `admin` | Provisions and manages **Supervisors** and **Administrators**. | Enables/disables call recording on CUCM lines/devices (including lines without an assigned controller). | May assign/unassign controllers in exceptional cases. | Full access to all calls, employees, settings, and system/audit logs. |
| **Supervisor** | `supervisor` | Searches Active Directory and provisions/manages **their own Controllers**. | Views recording statuses across all lines (including unassigned lines enabled by an admin). | Assigns and unassigns recording devices to/from **their own** controllers. | Sees all employees, recording states, and assignments; manages their subordinate team. |
| **Controller** | `controller` | Does not manage platform users. | Read-only view of assigned lines. | Does not assign devices. | **Row-Level ACL:** restricted strictly to calls and employee profiles linked to their assigned devices (or departments/employees). |

---

## 2. Recording Device Lifecycle

### Step 1. Enabling Recording (Administrator)
1. An administrator navigates to **Employees & Recording** (`/employees`).
2. Selects the target CUCM devices/lines (`SEP...` / `CSF...`, Directory Number `DN`), chooses a `Recording Profile` and media source (`Phone BiB` or `Gateway`), and enables recording.
3. If no controller is assigned yet, the device displays the **`Unassigned (recorded)`** status badge so supervisors can immediately identify available recorded lines.

### Step 2. Building a Controller Team (Supervisor)
1. A supervisor opens **Users & Hierarchy (AD)** (`/admin/users`).
2. Looks up employees in Active Directory and provisions them — they are automatically assigned the `controller` role and bound to the supervisor (`supervisor_id`).
3. Supervisors see only themselves and their subordinate controllers, along with a counter of devices assigned to each controller.

### Step 3. Assigning Devices to Controllers (Supervisor)
1. In **Employees & Recording** (`/employees`), a supervisor uses the **`Recorded without controller`** filter to find all lines where recording has been enabled by an administrator.
2. Selects one or more devices, picks a controller from their team, and clicks **Assign controller**.
3. The **Supervisor — Controller / Date** column records the full assignment chain:
   * Assigner's full name and role (`John Doe (Supervisor)` or `Jane Smith (Admin)`)
   * Assigned controller (`Alex Brown`)
   * Exact assignment timestamp (`DD.MM.YYYY HH:MM`)

---

## 3. Security & Data Integrity Rules

* **Strict 1:1 Device-to-Controller Exclusivity:**
  * Enforced at the PostgreSQL layer via the partial unique index `idx_controller_targets_unique_endpoint` on `controller_targets(endpoint_id)`.
  * Attempting to assign an already-assigned device to another controller is rejected (`409 Conflict`) with a detailed alert showing the current controller and assigner.
  * Reassignment requires an **explicit unassignment** (`×`) from the current controller first.
* **Supervisor Team Isolation:**
  * Supervisors can only assign or unassign devices within their own branch of subordinate controllers (`supervisor_id = req.user.id`).
* **SQL Row-Level ACL Enforcement:**
  * `backend/modules/auth/accessQueries.js` automatically scopes queries on `calls` and `employees` for `controller` users to their assigned endpoints (`ct.endpoint_id`), employees, or departments.
* **Immutable Audit Trail (`audit_logs`):**
  * All user provisioning, account status changes, CUCM recording toggles, and device assignment/unassignment actions are recorded in the append-only `audit_logs` table.

---

## 4. Module Architecture

```text
db/modules/
 └── 06_rbac_and_audit.sql              # `users`, `controller_targets` (with `endpoint_id`), and `audit_logs` DDL

backend/modules/auth/
 ├── authMiddleware.js                  # JWT verification + per-request active status check in PostgreSQL
 ├── authService.js                     # Active Directory authentication and directory search (LDAP)
 ├── userManagementService.js           # User lifecycle and Admin -> Supervisor -> Controller hierarchy rules
 ├── authRoutes.js                      # REST API `/api/auth/*` and `/api/users/*`
 └── accessQueries.js                   # Row-level SQL ACL builders for the `controller` role

backend/modules/employees/
 ├── endpointAssignmentQueries.js       # Parameterized SQL queries for endpoint-to-controller bindings
 ├── endpointAssignmentGuards.js        # Supervisor hierarchy validation and 1:1 device exclusivity checks
 ├── endpointAssignmentService.js       # Transactional assignment/unassignment + audit log recording
 ├── employeesDirectoryQueries.js       # Employee & endpoint listing with assignment metadata and filters
 └── employeesRoutes.js                 # REST API `/api/employees*` and `/api/employees/endpoints/assign`
```
## 5. Hierarchy & Assignment Flow (Mermaid)

```mermaid
flowchart TD
    Admin[Administrator<br/>role: admin]
    Sup[Supervisor<br/>role: supervisor]
    Ctrl[Controller<br/>role: controller]
    CUCM[(CUCM 15 AXL<br/>Endpoints & Lines)]
    DB[(PostgreSQL<br/>controller_targets)]
    Calls[Call Archive & Active Calls<br/>Row-Level ACL]

    Admin -->|1. Provisions via AD| Sup
    Admin -->|2. Enables Recording<br/>rec_flag = 1 or 2| CUCM
    Sup -->|3. Provisions via AD<br/>supervisor_id = Sup.id| Ctrl
    Sup -->|4. Assigns Recorded Device<br/>Exclusive 1:1 Lock| DB
    Admin -.->|Exceptional Override<br/>or Unassign| DB
    CUCM --- DB
    DB -->|5. Scopes Visibility<br/>ct.endpoint_id| Ctrl
    Ctrl -->|6. Reviews Only Assigned<br/>Devices & Calls| Calls
```
