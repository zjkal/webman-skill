# Middleware

## Structure (onion model)

Middleware implements `Webman\MiddlewareInterface`. Code before
`$handler($request)` is the request phase; code after is the response phase:

```php
<?php

declare(strict_types=1);

namespace app\middleware;

use Webman\MiddlewareInterface;
use Webman\Http\Request;
use Webman\Http\Response;

class RequestTimer implements MiddlewareInterface
{
    public function process(Request $request, callable $handler): Response
    {
        $start = microtime(true);
        $response = $handler($request);          // continue inward
        $cost = round((microtime(true) - $start) * 1000, 2);
        return $response->withHeader('X-Cost-Ms', (string)$cost);
    }
}
```

**Note**: middleware instances are process-resident singletons. Do not store
request-related state on middleware properties.

## Registration (`config/middleware.php`)

```php
return [
    // Global: all apps
    '' => [
        app\middleware\RequestTimer::class,
    ],
    // Main app only (app/)
    'app' => [
        app\middleware\AuthMiddleware::class,
    ],
    // Multi-app: register by app name, e.g. 'admin' => [...]
];
```

Order: global → app → route middleware. Earlier registrations sit on the outer
onion layer.

## Short-circuiting (auth example)

```php
class AuthMiddleware implements MiddlewareInterface
{
    public function process(Request $request, callable $handler): Response
    {
        $token = $request->header('Authorization', '');
        $user = AuthService::parseToken($token);
        if (!$user) {
            return json(['code' => 401, 'msg' => 'unauthorized'])->withStatus(401);
        }
        // Pass data forward on $request dynamic attributes (destroyed with the request)
        $request->user = $user;
        return $handler($request);
    }
}
```

Controllers read `$request->user`. This is the recommended request-scoped
data-passing pattern in webman.

## CORS

```php
class CorsMiddleware implements MiddlewareInterface
{
    public function process(Request $request, callable $handler): Response
    {
        // OPTIONS preflight: return immediately, skip business logic
        $response = $request->method() === 'OPTIONS'
            ? response('')
            : $handler($request);

        return $response->withHeaders([
            'Access-Control-Allow-Origin' => $request->header('Origin', '*'),
            'Access-Control-Allow-Methods' => 'GET,POST,PUT,DELETE,OPTIONS',
            'Access-Control-Allow-Headers' => 'Content-Type,Authorization,X-Requested-With',
            'Access-Control-Allow-Credentials' => 'true',
        ]);
    }
}
```

Register as global middleware. If `Allow-Credentials: true`, `Allow-Origin`
must not be `*`; echo a validated Origin whitelist instead.

## Route middleware and parameters

```php
// config/route.php
Route::group('/admin', function () {
    // ...
})->middleware([app\middleware\RateLimiter::class]);
```

When middleware needs parameters, use a constructor and pass an instance at
the route (or read config):

```php
class RateLimiter implements MiddlewareInterface
{
    public function __construct(private int $maxPerMinute = 60) {}
    // ...
}

Route::get('/api/search', [SearchController::class, 'index'])
    ->middleware([new app\middleware\RateLimiter(30)]); // instances supported in v1.5+
```

## Route and controller info

```php
public function process(Request $request, callable $handler): Response
{
    $route = $request->route;          // Webman\Route\Route or null (default route)
    $controller = $request->controller; // class name string
    $action = $request->action;

    if ($route) {
        $params = $request->route->param(); // route params
    }
    return $handler($request);
}
```

Common use: attribute-based auth via reflection on `$request->controller`.
