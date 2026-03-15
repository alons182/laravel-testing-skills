---
name: laravel-inertia-testing
description: "Generates controller, action, and command tests following project conventions for Laravel + Inertia + Pest + Spatie Permission. Activates when creating controller tests, action tests, command tests, CRUD tests, testing Inertia pages, authentication, authorization, or validation."
---

# Laravel + Inertia Testing Conventions

This skill codifies the project's testing patterns for controllers, actions, and commands. Follow these conventions exactly when generating tests.

## When to Apply

- Creating or modifying tests for controllers, actions, or Artisan commands
- User asks for CRUD tests, Inertia page tests, authentication/authorization tests, or validation tests
- Keywords: controller test, action test, command test, CRUD test, validation test, authorization test

## Prerequisites — Auto-Setup

Before generating any test, verify that these two infrastructure pieces exist. **If they are missing, create them first.**

### 1. `createUser()` helper in `tests/Pest.php`

**Check:** Read `tests/Pest.php` and look for `function createUser`.

**If missing**, append the following helper function at the end of `tests/Pest.php` (before any closing comment or after the last function):

```php
function createUser($role): User {
    $user = User::factory()->create();
    $role = Role::where('name', $role)->first() ?? Role::create(['name' => $role]);
    $user->assignRole($role);
    $user->save();
    return $user;
}
```

Also ensure these imports exist at the top of the file:

```php
use App\Models\User;
use Spatie\Permission\Models\Role;
```

### 2. `TestingServiceProvider` with Inertia macros

**Check:** Look for `app/Providers/TestingServiceProvider.php`.

**If missing**, create it with the following content:

```php
<?php

namespace App\Providers;

use Illuminate\Http\Resources\Json\JsonResource;
use Illuminate\Http\Resources\Json\ResourceCollection;
use Illuminate\Support\ServiceProvider;
use Illuminate\Testing\TestResponse;
use Inertia\Testing\AssertableInertia;

class TestingServiceProvider extends ServiceProvider
{
    public function register(): void
    {

    }

    public function boot(): void
    {
        if (! $this->app->runningUnitTests()) {
            return;
        }

        AssertableInertia::macro('hasResource', function (string $key, JsonResource $resource) {
            $this->has($key);
            expect($this->prop($key))->toEqual($resource->response()->getData(true));

            return $this;
        });

        AssertableInertia::macro('hasPaginatedResource', function (string $key, ResourceCollection $resource) {
            $this->hasResource("{$key}.data", $resource);
            expect($this->prop($key))->toHaveKeys(['data', 'links', 'meta']);

            return $this;
        });

        TestResponse::macro('assertHasResource', function (string $key, JsonResource $resource) {
            return $this->assertInertia(fn (AssertableInertia $inertia) => $inertia->hasResource($key, $resource));
        });

        TestResponse::macro('assertHasPaginatedResource', function (string $key, ResourceCollection $resource) {
            return $this->assertInertia(fn (AssertableInertia $inertia) => $inertia->hasPaginatedResource($key, $resource));
        });

        TestResponse::macro('assertComponent', function (string $component) {
            return $this->assertInertia(fn (AssertableInertia $inertia) => $inertia->component($component, true));
        });
    }
}
```

**Then register it** in `bootstrap/providers.php` — add `App\Providers\TestingServiceProvider::class` to the providers array if not already present.

### Available macros (reference)

Once the provider is in place, tests can use:

- `assertComponent(string $component)` — Asserts the Inertia component rendered (with exact match)
- `assertHasResource(string $key, JsonResource $resource)` — Asserts a single resource prop matches
- `assertHasPaginatedResource(string $key, ResourceCollection $resource)` — Asserts a paginated resource prop with `data`, `links`, `meta` keys

## File Organization

```
tests/Feature/Controllers/{ControllerName}/{Action}Test.php
tests/Feature/Actions/{ActionName}Test.php
tests/Feature/Commands/{CommandName}Test.php
```

Each controller action gets its **own test file**. Do NOT combine multiple actions in one file.

## Controller Test Templates

### Imports Convention

Always use Pest's function imports:

```php
use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;
use function Pest\Laravel\post;
use function Pest\Laravel\put;
use function Pest\Laravel\delete;
```

### Index Action

```php
<?php

use App\Http\Resources\{Model}Resource;
use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;

it('requires authentication', function () {
    get(route('{route.name}.index'))->assertRedirect(route('login'));
});

it('should return the correct component', function () {
    actingAs(createUser('{role}'))
        ->get(route('{route.name}.index'))
        ->assertComponent('{PageFolder}/Index');
});

it('passes {models} to the view', function () {
    $models = {Model}::factory(3)->create();

    actingAs(createUser('{role}'))
        ->get(route('{route.name}.index'))
        ->assertHasPaginatedResource('{models}', {Model}Resource::collection($models->reverse()));
});
```

### Create Action

```php
<?php

use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;

it('requires authentication', function () {
    get(route('{route.name}.create'))->assertRedirect(route('login'));
});

it('returns the correct component', function () {
    actingAs(createUser('{role}'))
        ->get(route('{route.name}.create'))
        ->assertComponent('{PageFolder}/Create');
});

// If the page needs props (e.g., related models for dropdowns):
it('passes {relatedModels} to the view', function () {
    $related = {RelatedModel}::factory(2)->create();
    $user = createUser('{role}');

    actingAs($user)
        ->get(route('{route.name}.create'))
        ->assertHasResource('{relatedModels}', {RelatedModel}Resource::collection($related));
});
```

### Store Action

```php
<?php

use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;

beforeEach(function () {
    // Set up any required roles, related models, and valid data
    $this->validData = [
        'field' => 'value',
        // ... all required fields
    ];
});

it('requires authentication', function () {
    get(route('{route.name}.store'))->assertRedirect(route('login'));
});

it('stores a {model}', function () {
    actingAs(createUser('{role}'))
        ->post(route('{route.name}.store'), $this->validData);

    $this->assertDatabaseHas('{table}', [
        'field' => $this->validData['field'],
    ]);
});

it('redirect to index page', function () {
    $response = actingAs(createUser('{role}'))
        ->post(route('{route.name}.store'), $this->validData);

    $response->assertRedirect(route('{route.name}.index'));
});

it('requires valid data', function (array $badData, array|string $errors) {
    actingAs(createUser('{role}'))
        ->post(route('{route.name}.store'), [...$this->validData, ...$badData])
        ->assertInvalid($errors);
})->with([
    [['field' => null], 'field'],
    [['field' => true], 'field'],
    [['field' => 1], 'field'],
    // ... cover each validation rule
]);
```

### Edit Action

```php
<?php

use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;

beforeEach(function () {
    $this->admin = createUser('{role}');
});

it('requires authentication', function () {
    $model = {Model}::factory()->create();
    get(route('{route.name}.edit', $model))->assertRedirect(route('login'));
});

it('returns the correct component', function () {
    $model = {Model}::factory()->create();
    actingAs($this->admin)
        ->get(route('{route.name}.edit', $model))
        ->assertComponent('{PageFolder}/Create'); // Often reuses Create component
});

// If the page needs props:
it('passes {resource} to the view', function () {
    $model = {Model}::factory()->create();
    actingAs($this->admin)
        ->get(route('{route.name}.edit', $model))
        ->assertHasResource('{resource}', new {Model}Resource($model));
});
```

### Update Action

```php
<?php

use function Pest\Laravel\actingAs;
use function Pest\Laravel\put;

beforeEach(function () {
    $this->admin = createUser('{role}');
    $this->validData = [
        'field' => 'updated value',
    ];
});

it('requires authentication', function () {
    $model = {Model}::factory()->create();
    put(route('{route.name}.update', $model))->assertRedirect(route('login'));
});

it('updates a {model}', function () {
    $model = {Model}::factory()->create();

    // Assert original state
    $this->assertDatabaseHas('{table}', [
        'field' => $model->field,
    ]);

    actingAs($this->admin)
        ->put(route('{route.name}.update', $model), $this->validData);

    // Assert updated state
    $this->assertDatabaseHas('{table}', [
        'field' => $this->validData['field'],
    ]);
});

it('redirect to index page', function () {
    $model = {Model}::factory()->create();

    $response = actingAs($this->admin)
        ->put(route('{route.name}.update', $model), $this->validData);

    $response->assertRedirect(route('{route.name}.index'));
});

it('requires valid data', function (array $badData, array|string $errors) {
    $model = {Model}::factory()->create();
    actingAs($this->admin)
        ->put(route('{route.name}.update', $model), [...$this->validData, ...$badData])
        ->assertInvalid($errors);
})->with([
    [['field' => null], 'field'],
    [['field' => true], 'field'],
    // ... cover each validation rule
]);
```

### Destroy Action

```php
<?php

use function Pest\Laravel\actingAs;

beforeEach(function () {
    $this->admin = createUser('{privileged_role}');
});

// If destroy requires a higher role than other actions:
it('requires {privileged_role} role', function () {
    $model = {Model}::factory()->create();
    actingAs(createUser('{lower_role}'))
        ->delete(route('{route.name}.destroy', $model))
        ->assertForbidden();
});

it('deletes a {model}', function () {
    $model = {Model}::factory()->create();

    actingAs($this->admin)
        ->delete(route('{route.name}.destroy', $model));

    $this->assertModelMissing($model);
});

it('redirect to index page', function () {
    $model = {Model}::factory()->create();

    actingAs($this->admin)
        ->from(route('{route.name}.index'))
        ->delete(route('{route.name}.destroy', $model))
        ->assertRedirect(route('{route.name}.index'));
});

// If the model has relationships that should NOT be cascade-deleted:
it('does not delete associated {related}', function () {
    $model = {Model}::factory()->create();
    $related = {Related}::factory()->create();
    $model->{relationship}()->attach($related);

    actingAs($this->admin)
        ->delete(route('{route.name}.destroy', $model));

    $this->assertModelExists($related);
});
```

## Action Test Template

Actions are tested by resolving from the container and calling `handle()`:

```php
<?php

use App\Actions\{ActionName};

beforeEach(function () {
    // Set up required state (settings, factories, etc.)
});

it('{describes what the action does}', function () {
    // Arrange
    $this->assertDatabaseCount('{table}', 0);

    // Act
    app({ActionName}::class)->handle($params);

    // Assert
    $this->assertDatabaseCount('{table}', 1);

    expect({Model}::first()->field)->toEqual($expectedValue)
        ->and({Model}::first()->other_field)->toEqual($otherExpected);
});

it('{describes negative case}', function () {
    // Arrange edge case
    app({ActionName}::class)->handle($params);

    $this->assertDatabaseCount('{table}', 0);
});
```

## Command Test Template

Commands are tested with `$this->artisan()` and often use datasets for multiple input scenarios:

```php
<?php

use Illuminate\Support\Carbon;

beforeEach(function () {
    // Set up required state
});

it('can {describe command behavior}', function ($inputParam) {
    $this->assertDatabaseCount('{table}', 0);

    $this->artisan('{command:signature}', ['argument' => $inputParam])
        ->assertExitCode(0);

    $this->assertDatabaseCount('{table}', 1);
})->with([
    fn () => $this->someValue,
    null, // test default value
]);
```

## Validation Dataset Convention

Validation tests use the `[badData, errors]` tuple pattern with `->with()`:

```php
it('requires valid data', function (array $badData, array|string $errors) {
    actingAs(createUser('{role}'))
        ->post(route('{route.name}.store'), [...$this->validData, ...$badData])
        ->assertInvalid($errors);
})->with([
    // null — catches 'required'
    [['field' => null], 'field'],
    // wrong types — catches 'string', 'integer', 'array', etc.
    [['field' => true], 'field'],
    [['field' => 1], 'field'],
    [['field' => 1.5], 'field'],
    // boundary — catches 'max:255'
    [['field' => str_repeat('a', 256)], 'field'],
    // invalid reference — catches 'exists:table,id'
    [['related_id' => 999], 'related_id'],
]);
```

**Key rules:**
- `$this->validData` is defined in `beforeEach` with ALL required fields
- Each dataset entry overrides ONE field at a time via spread: `[...$this->validData, ...$badData]`
- The `$errors` value is the field name (string) or array of field names
- Cover: `null`, wrong types (`true`, `1`, `1.5`, `'string'`), boundary values (`str_repeat`)

## Common Patterns

### Role Testing

- Use `createUser('admin')` or `createUser('super admin')` depending on required access level
- For authorization tests, authenticate with a LOWER role and `->assertForbidden()`
- Check existing controller middleware/policies to determine which role to use

### Resource Assertions

- `assertComponent('Folder/Page')` — exact Inertia component match
- `assertHasResource('key', $resource)` — single resource prop
- `assertHasPaginatedResource('key', $collection)` — paginated list with `data`, `links`, `meta`
- When asserting paginated resources, order matters: use `->reverse()` or the query's order

### Before Writing a Test

1. Check the controller to understand the route names, HTTP methods, and middleware
2. Check the Form Request for validation rules (to build the validation dataset)
3. Check existing sibling test files for the same controller to match style
4. Check the model's factory for available states and default values
