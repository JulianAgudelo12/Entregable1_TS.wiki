# 🧠 Programming Rules

To maintain a clean, efficient, and scalable codebase, the following programming rules must be followed throughout the project. These are organized by category for clarity and team alignment.

---

## 📂 Controllers

- Never use `echo` or `dd()` in controllers (use proper responses or logging).
- All routes must point to a controller method (no logic in `web.php`).
- Controller methods should be **thin**: only coordinate logic, not handle business logic directly.
- Follow RESTful naming conventions (e.g., `index`, `store`, `update`, `destroy`, etc).
- Keep controllers focused — one controller per resource.

---

## 📦 Models

- Models should contain business logic and relationships only.
- Always define relationships clearly using Eloquent (e.g., `hasMany`, `belongsTo`, etc).
- Avoid placing validation logic in models (use Form Requests).
- Use **singular**, **PascalCase** model names (e.g., `User`, `OrderItem`).
- Use accessors and mutators for data formatting.

---

## 🖼️ Views (Blade Templates)

- All views must be `.blade.php` files.
- All views must extend from the main layout (`layouts.app`).
- Never open and close PHP tags (`<?php ?>`) inside views — use Blade syntax (`{{ }}` or `@directive`).
- Avoid placing logic in views; keep views as presentation-only.
- Use `@include` and `@component` to reuse layout fragments.

---

## 🛣️ Routes

- Every route must point to a **controller method**, not a closure.
- Group related routes using `Route::prefix()` and `Route::name()` where possible.
- Use route model binding instead of manual lookups.
- Protect admin routes with middleware like `auth` and `is_admin`.
- Keep the `web.php` and `api.php` files organized and clean.

---

## 🧼 General Project Rules

- Every file must start with a comment including the author's name.
- Run `pint` before pushing code to format your files.
- Use migrations to track database structure — no raw SQL changes.
- Use seeders and factories for test/fake data.
- Follow DRY (Don't Repeat Yourself) and ETC (Easy to Change) principles at all times.

---

Failure to follow these rules may result in the rejection of commits or pull requests. Refer back to this page whenever in doubt.
