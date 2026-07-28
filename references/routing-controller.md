# Routing, Controllers, and Request/Response

## Route definitions (`config/route.php`)

```php
<?php
use Webman\Route;
use app\controller\UserController;
use app\middleware\AuthMiddleware;

// Basic routes
Route::get('/user/{id}', [UserController::class, 'show']);
Route::post('/user', [UserController::class, 'create']);
Route::put('/user/{id}', [UserController::class, 'update']);
Route::delete('/user/{id}', [UserController::class, 'destroy']);
Route::any('/ping', fn () => response('pong'));

// Optional params (method args need defaults)
Route::get('/blog/{id}[/{page}]', [BlogController::class, 'show']);

// Param regex constraints
Route::get('/order/{id:\d+}', [OrderController::class, 'show']);

// Groups: shared prefix + group middleware
Route::group('/api/v1', function () {
    Route::get('/users', [UserController::class, 'index']);
    Route::group('/admin', function () {
        Route::get('/stats', [AdminController::class, 'stats']);
    });
})->middleware([AuthMiddleware::class]);

// Per-route middleware
Route::get('/profile', [UserController::class, 'profile'])
    ->middleware([AuthMiddleware::class]);

// Named routes and URL generation
Route::get('/user/{id}', [UserController::class, 'show'])->name('user.show');
// route('user.show', ['id' => 1]) === '/user/1'

// Fallback (404)
Route::fallback(function () {
    return json(['code' => 404, 'msg' => 'not found'])->withStatus(404);
});

// Disable default /controller/action mapping (recommended in production)
Route::disableDefaultRoute();
```

Route params are injected by matching controller argument names:

```php
public function show(Request $request, int $id): Response
{
    return json(['id' => $id]);
}
```

## Controllers

```php
<?php

declare(strict_types=1);

namespace app\controller;

use support\Request;
use support\Response;

class UserController
{
    public function index(Request $request): Response
    {
        return json(['code' => 0, 'data' => []]);
    }
}
```

- Default `controller_reuse => false` (`config/app.php`): new instance per
  request, like traditional frameworks.
- If `true`: instance is process-resident; **properties are shared across
  requests** — never store request state on them.
- Controller suffix is controlled by `controller_suffix` in `config/app.php`
  (skeleton often has none; some templates use `Controller`). Follow the
  project convention.

## Request API (common)

```php
$request->get();                    // all GET params
$request->get('name', 'default');   // single GET param
$request->post('age');              // POST param
$request->all();                    // GET + POST
$request->input('key', 'default');  // mixed GET/POST (v2)
$request->rawBody();                // raw body (JSON APIs)
$request->header('content-type');
$request->cookie('token');
$request->file('avatar');           // UploadFile
$request->method();                 // GET/POST/...
$request->path();                   // /user/1
$request->fullUrl();
$request->getRemoteIp();            // direct IP
$request->getRealIp(safeMode: true); // real IP behind proxy (trusted proxies only)
$request->expectsJson();
$request->session();                // Session object
```

File upload:

```php
public function upload(Request $request): Response
{
    $file = $request->file('avatar');
    if (!$file || !$file->isValid()) {
        return json(['code' => 1, 'msg' => 'upload failed']);
    }
    $ext = strtolower($file->getUploadExtension());
    if (!in_array($ext, ['jpg', 'png', 'webp'], true)) {
        return json(['code' => 1, 'msg' => 'invalid type']);
    }
    $file->move(public_path() . '/uploads/' . bin2hex(random_bytes(8)) . '.' . $ext);
    return json(['code' => 0]);
}
```

## Building responses

```php
return response('hello', 200, ['X-Foo' => 'bar']); // text
return json(['code' => 0, 'data' => $data]);       // JSON
return view('user/index', ['name' => 'webman']);   // view (native PHP by default; Twig/Blade/ThinkPHP optional)
return redirect('/login');
return xml($xmlString);

// Download / send file (kernel sendfile, large-file friendly)
return response()->download(public_path() . '/report.xlsx', 'report.xlsx');
return response()->file(public_path() . '/video.mp4'); // Range / resume support

// Fluent modifiers
return json($data)->withStatus(201)
    ->withHeaders(['X-Request-Id' => $id])
    ->cookie('token', $token, 3600, '/', '', false, true); // httponly
```

## Session

```php
$session = $request->session();
$session->set('user_id', 1);
$session->get('user_id');           // 1
$session->pull('flash');            // get and delete
$session->delete('user_id');
$session->flush();                  // clear (logout)
```

Session drivers are configured in `config/session.php` (file / redis /
redis_cluster). Multi-process or multi-host deployments must use Redis.

## Validation

webman has no built-in validator. Pick one of the common options (follow
existing project dependencies):

```php
// Option 1: workerman/validation (Respect\Validation wrapper)
use support\exception\BusinessException;
use Respect\Validation\Validator as v;

$data = v::input($request->post(), [
    'username' => v::alnum()->length(5, 64)->setName('username'),
    'password' => v::length(6, 64)->setName('password'),
]);

// Option 2: think-validate
$validate = new \think\Validate(['name' => 'require|max:25']);
if (!$validate->check($request->post())) {
    return json(['code' => 1, 'msg' => $validate->getError()]);
}
```

## Unified exception responses

Throw for business errors; let the handler registered in `config/exception.php`
convert to JSON. Avoid deep nested returns:

```php
<?php

declare(strict_types=1);

namespace app\exception;

use Throwable;
use Webman\Exception\ExceptionHandler;
use Webman\Http\Request;
use Webman\Http\Response;

class Handler extends ExceptionHandler
{
    public $dontReport = [\support\exception\BusinessException::class];

    public function render(Request $request, Throwable $e): Response
    {
        $code = $e->getCode() ?: 500;
        $msg = config('app.debug') ? $e->getMessage() : 'Server internal error';
        return json(['code' => $code, 'msg' => $msg])
            ->withStatus($e instanceof \support\exception\BusinessException ? 200 : 500);
    }
}
```
