# 🧑‍💻 Coding Style Guide

This project follows a consistent and automated coding style to improve code readability, maintainability, and teamwork. To ensure our codebase remains clean and standardized, we use **Laravel Pint**, the official Laravel code style fixer.

## ✅ Why Laravel Pint?

Laravel Pint provides automated formatting for PHP files according to community standards and Laravel-specific conventions. It helps catch style issues early and keeps the code uniform across the team.

## 🚀 How to Run Pint

To automatically format your code, run the following command from the root of the project:

```bash
vendor/bin/pint
```

## 📌 Additional Style Guidelines

In addition to using Pint, we follow these practices:

- Use **PSR-12** as a base coding standard.
- Follow **Laravel naming conventions** for files, classes, and methods.
- Controllers should be named with the suffix `Controller` (e.g., `ProductController`).
- Model classes should be singular and start with an uppercase letter (e.g., `User`, `Product`).
- Use **camelCase** for variable and method names.
- Use **snake_case** for database columns and table names.
- Avoid inline PHP in Blade views (use Blade syntax instead).
- Each file must start with a comment stating the **author's name**.

## 🧪 Enforcing Style in Team Workflow

- Every team member must run Pint before pushing code.
- Pull Requests will not be approved if they contain unformatted code.
- The architect will review formatting as part of the commit validation process.






