# Multi-User Project & Workspace Management System (`prjcuoiki`)

A collaborative multi-user project management web application built with **PHP** and **MySQL (PDO)**, featuring a **two-tier Role-Based Access Control (RBAC)** system, granular per-member permission overrides, content moderation, audit logging, and database maintenance tools.

---

## ✨ Core Features

### User & Project Workspace
- **Authentication & Role Routing:** Account registration/login with complexity validation, `password_hash` / `password_verify` encryption, and automatic session redirection (`Admin` vs `User`).
- **Project Collaboration:** Create and manage `public` or `private` projects, search and invite members, and configure project settings.
- **Content & Discussions:** Post project content with moderation states (`pending` / `accept`), nested threaded comments via self-referencing `id_parent`, and author/owner edit & cascade delete.

### Two-Tier RBAC & Admin Panel
- **System-Level Roles:** Manage `Admin` and `User` accounts (`admin_users.php`, `admin_permissions.php`) with built-in safeguards preventing admin self-demotion.
- **Granular Per-Project Permission Overrides:** 4 project roles (`manager`, `contributor`, `commenter`, `viewer`) plus project `owner`, combined with real-time **AJAX JSON** per-member permission toggles (`project_role_permission` + `member_permission` audit trail tracking `granted_by`, `granted_at`, `revoked_at`).
- **System Audit Log (`admin_history.php`):** Tracks critical actions (`action_type`, `action_detail`, `ip_address`, `user_agent`, `created_at`) with filtering.
- **Database Maintenance (`admin_maintenance.php`):** Displays table row/size statistics, performs `.sql` backups (`mysqldump` with a pure-PHP `SHOW CREATE TABLE` + `INSERT` fallback), supports SQL restore (`FOREIGN_KEY_CHECKS`), and runs `OPTIMIZE TABLE`.

---

## 🔒 Security Practices

- **100% PDO Prepared Statements** (`utf8mb4`, `PDO::ERRMODE_EXCEPTION`) to prevent SQL Injection across all database queries.
- **Secure Password Storage:** Uses PHP's `password_hash(..., PASSWORD_DEFAULT)` and `password_verify()`.
- **Centralized Session Guards:** Protected routes enforce `requireLogin()` and `requireAdmin()` via `session.php`.

---

## 🗄️ Database Schema Overview

Core relational tables (MySQL):
- `user`, `role` — Accounts & system roles
- `project`, `member` — Workspaces, visibility & project membership
- `content` — Posts, moderation status & nested comments (`id_parent`)
- `project_role_permission`, `member_permission` — Default role matrix & per-member overrides
- `activity_log` — System audit trail

---

## 📂 Key Files

```text
├── connect.php / session.php        # PDO database connection & auth guards
├── dangky.php / dangnhap.php        # Registration, login & logout
├── khonggianuser.php                # User dashboard & workspace overview
├── project.php / create_project.php # Project listing & creation
├── project_detail.php               # Content posting, moderation & nested comments
├── project_settings.php             # Member roles & project configuration
├── trangadmin.php / admin_users.php # Admin dashboard & user management
├── admin_permissions.php            # System roles & AJAX granular RBAC controls
├── admin_history.php                # Activity audit logs
└── admin_maintenance.php            # DB stats, .sql backup/restore & OPTIMIZE TABLE
```

---

## 🚀 Local Setup (XAMPP / Laragon)

1. Clone this repository into your web server root (`htdocs/` or `www/`):
   ```bash
   git clone https://github.com/chuminh2005/prjcuoiki.git
   ```
2. Create a MySQL database and import the SQL schema *(update credentials in `connect.php` to match your local MySQL setup)*.
3. Start Apache & MySQL and visit `http://localhost/prjcuoiki/dangnhap.php`.

---

## 👥 Contributors
- **Chu Đình Minh** ([@chuminh2005](https://github.com/chuminh2005))
- **Nguyễn Tiến Đạt** ([@NguyenTienDat005](https://github.com/NguyenTienDat005))
