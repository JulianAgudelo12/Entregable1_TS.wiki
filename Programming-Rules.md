# 🧠 Programming Rules

To maintain a clean, efficient, and scalable codebase, the following programming rules must be followed throughout the project. These are organized by category for clarity and team alignment.

---

## 📂 Controllers

- Every controller file must start with:
  ```php
  /* Developed by [Your Name] */
  ```
- Controllers must be stored in `app/Http/Controllers`.
- Never use `echo`, `var_dump()` or `dd()` in controllers.
- Controller methods must follow **RESTful naming conventions** (e.g., `index`, `store`, `update`, `destroy`).
- Controllers should **only coordinate** logic — never include business logic or direct model manipulation.
- Always return views using a single `$viewData` associative array.
- Controller methods must include **return type declarations**.

```php
/* Developed by Julian Agudelo Cifuentes */

namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\View\View;

class ProductController extends Controller
{
  public function index(): View
  {
    $viewData = [];
    $viewData["title"] = __("Product List");
    $viewData["products"] = Product::all();

    return view("product.index")->with("viewData", $viewData);
  }
}
```

### ⚠️ What NOT to do in Controllers
- ❌ Do not write business logic directly in controllers — delegate it to services or models.
- ❌ Do not return views with multiple arrays — always use `$viewData`.
- ❌ Do not access models directly from views or inside routes.

---

## 📦 Models

- Models must be placed in `app/Models`, use **PascalCase** and be **singular**.
- Define all Eloquent relationships clearly using Laravel conventions:

```php
public function orders(): HasMany
{
  return $this->hasMany(Order::class);
}
```

- Use accessors and mutators (getters/setters) to format or transform data.
- Never access `$this->attributes[...]` directly from outside the model.
- Always define **typed return values** and method parameters.

```php
// Accessor (Getter)
public function getFullNameAttribute(): string
{
  return $this->first_name . ' ' . $this->last_name;
}

// Mutator (Setter)
public function setPriceAttribute(float $price): void {
  $this->attributes['price'] = round($price, 2);
}
```

### ⚠️ What NOT to do in Models
- ❌ Do not store presentation logic or view rendering inside models.
- ❌ Do not manipulate raw attributes without accessors/mutators.
- ❌ Do not define relationships without proper return types.

---

## 🖼️ Views (Blade Templates)

- All views must be `.blade.php` files and located in `resources/views`.
- All views must extend a main layout like `layouts.app`.
- Do not use raw PHP (`<?php ?>`) inside views — always use Blade syntax.
- Avoid logic in views. Keep them strictly for presentation.
- Use localization with `__()` for all texts.

```blade
@extends('layouts.app')

@section('content')
  <h1>{{ __($viewData["title"]) }}</h1>
  @foreach ($viewData["products"] as $product)
    <p>{{ $product->getName() }}</p>
  @endforeach
@endsection
```

- All dynamic content must be passed using the `$viewData` array.

### ⚠️ What NOT to do in Views
- ❌ Do not use inline PHP (`<?php ?>`).
- ❌ Do not access data outside of `$viewData`.
- ❌ Do not place conditionals, loops, or queries inside views that should exist in controllers.
- ❌ Do not use hardcoded text — always use the `__()` helper.

---

## 🛣️ Routes

- Define routes in `routes/web.php` or `routes/api.php`.
- Never use closures — always refer to controller methods using a **string path**.
- Use route groups and middleware for organization and access control.
- Route names must be descriptive and consistent.

```php
use Illuminate\Support\Facades\Route;

$HomeControllerPath = 'App\\Http\\Controllers\\HomeController';

Route::get('/', "$HomeControllerPath@index")->name('home.index');

Route::middleware('admin')->group(function () {
  $AdminDashboardControllerPath = 'App\\Http\\Controllers\\Admin\\AdminDashboardController';
  $AdminUserControllerPath = 'App\\Http\\Controllers\\Admin\\AdminUserController';

  Route::get('/admin', "$AdminDashboardControllerPath@index")->name('admin.dashboard.index');
  Route::get('/admin/users', "$AdminUserControllerPath@index")->name('admin.users.index');
});
```

### ⚠️ What NOT to do in Routes
- ❌ Do not use anonymous functions (closures) inside route definitions.
- ❌ Do not repeat routes — group them logically.
- ❌ Do not define logic inside the route file.

---

## 🧼 General Project Rules

- Each file must start with:
  ```php
  /* Developed by [Your Name] */
  ```

- Format all code with **Laravel Pint** before pushing to GitHub.
- Use **Laravel Migrations** for database changes — no raw SQL.
- Use **Seeders** and **Factories** to populate fake/test data.
- Follow the **DRY** (Don’t Repeat Yourself) and **ETC** (Easy to Change) principles.
- Do not hardcode strings — use the `__('text')` helper for localization.
- Always define return types and parameter types in functions and methods.
- Always use accessors and mutators to handle model attributes instead of direct access.

### ⚠️ What NOT to do in General Rules
- ❌ Do not skip formatting with Pint.
- ❌ Do not leave raw SQL in migration files.
- ❌ Do not push code without defining return/parameter types.
- ❌ Do not leave author comments out of source files.

---

> ⚠️ Failure to follow these rules may result in rejected commits or pull requests. Follow these practices at all times during development.

