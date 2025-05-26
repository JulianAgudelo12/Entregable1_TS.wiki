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
- Controllers must serve as coordinators only:
  * Do not write business logic directly in controllers.
  * Use Services or Actions to encapsulate business logic.
- All public controller methods must include return type declarations, such as `View`, `RedirectResponse`, `JsonResponse`, etc.
- When returning a view, use a single associative array named `$viewData`.
- For other types of responses (e.g., redirects, JSON responses), use the appropriate format. The most used would be the `RedirectResponse`, here's an example of the return statement:
```
return redirect()->route('product.index')->with('success', ('Product created successfully.'));
```
### ✅ Example

```php
/* Developed by Julian Agudelo Cifuentes */

namespace App\Http\Controllers;

use App\Models\Product;
use App\Utilities\ProductValidator;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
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

  public function store(Request $request): RedirectResponse
  {
    // Using validation service to keep logic out of controllers.
    ProductValidator::validate($request);

    $newProduct = new Product
    $newProduct->save();

    return redirect()->route('admin.product.index')->with('success', 'Product created successfully!');
  }
}
```

### ⚠️ What NOT to do in Controllers
- ❌ Do not write business logic directly in controllers — delegate it to services or models.
- ❌ Do not return views with multiple arrays. Always consolidate into `$viewData`.
- ❌ Do not access models directly from views or inside routes.

---

## 📦 Models

- Models must be placed in `app/Models`, use **PascalCase** and be **singular**.
- Define all Eloquent relationships clearly using Laravel conventions like `hasOne`, `hasMany`, `belongsTo`, `belongsToMany`, `morphMany`.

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

- All views must be `.blade.php` files and stored inside the `resources/views` directory.
- Organize views by feature/domain, e.g., `views/product/index.blade.php` or `views/user/show.blade.php`.
- All views must extend a base layout, typically `layouts.app`, using Blade's `@extends` directive.
- Use Blade syntax **only** — never use raw PHP (`<?php ?>`).
- Avoid any business or control logic in views. Views are **strictly for presentation**.
- All dynamic data passed to views must be inside a single associative array named `$viewData`.
- Use the `__()` localization helper for all visible text content to ensure translation support.

#### ✅ Example:
```php
@extends('layouts.app')

@section('content')
  <h1>{{ __($viewData["title"]) }}</h1>
  @foreach ($viewData["products"] as $product)
    <p>{{ $product->getName() }}</p>
  @endforeach
@endsection
```

### ⚠️ What NOT to do in Views
- ❌ Do not use raw PHP blocks (<?php ?>) — always use Blade syntax.
- ❌ Do not access models or global variables directly — use only `$viewData`.
- ❌ Do not write loops, conditionals, or logic that should be handled in controllers.
- ❌ Do not use hardcoded text — always wrap visible strings with `__()` for localization.

---

## 🛣️ Routes

- All routes must be defined in `routes/web.php` (for web interfaces) or `routes/api.php` (for API endpoints).
- Do **not** use closures — always reference controller methods using a string path (`'Controller@method'`) to maintain testability and organization.
- Use route groups and middleware for organization and access control.
- All routes must be named using the `->name()` method and follow a **descriptive dot-notation** pattern, such as:
  - `admin.users.index`
  - `products.show`
  - `auth.login.submit`

#### ✅ Example:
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
- ❌ Do not define anonymous (closure) functions in route definitions — use controller references instead.
- ❌ Do not repeat routes — group them logically.
- ❌ Do not define logic or access models in route files — route files should only define routes, not behavior.
---

## 🧼 General Project Rules

- Each file must start with:
  ```php
  /* Developed by [Your Name] */
  ```

- Format all code with **Laravel Pint** before pushing to GitHub.
- Use Laravel Migrations for all database changes — never write raw SQL in migration files.
- Table names must be lowercase plural (e.g., products, users) to align with Eloquent conventions.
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

