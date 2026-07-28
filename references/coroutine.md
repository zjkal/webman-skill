# Coroutines (webman v2)

webman v2 adds coroutines on workerman v5. Drivers: Swoole, Swow, or Fiber.
**Off by default**; enable per process.

## Enabling (`config/process.php`)

```php
return [
    'webman' => [
        'handler' => Http::class,
        'listen'  => 'http://0.0.0.0:8787',
        'count'   => cpu_count() * 2,
        // Pick one; leave empty for normal blocking mode
        'eventLoop' => Workerman\Events\Swoole::class,
        // 'eventLoop' => Workerman\Events\Swow::class,
        // 'eventLoop' => Workerman\Events\Fiber::class,   // needs revolt/event-loop
        // ...
    ],
];
```

You can mix modes in one app: one process with coroutines, another without,
listening on different ports.

Driver tips:

- **Swoole**: most mature; can auto-coroutine PDO/Redis/file IO (one-key hook).
- **Fiber (revolt)**: pure PHP, no extension; does **not** auto-hook blocking
  calls — blocking IO still blocks the process.
- With coroutines enabled, each request runs in its own coroutine; slow IO no
  longer blocks other requests on that process.

## Request-scoped data: `support\Context`

Under coroutines, requests interleave in one process. Statics/globals can be
overwritten across requests. Store request-scoped data in `support\Context`
(auto-cleared when the request ends):

```php
use support\Context;

// Write in middleware
Context::set('user', $user);
Context::set('request_id', bin2hex(random_bytes(8)));

// Read anywhere (service, model, …)
$user = Context::get('user');
$all  = Context::get();          // all keys
Context::has('user');
```

**Anti-pattern (broken under coroutines)**:

```php
class CurrentUser
{
    public static ?User $user = null;   // request B can see request A's user!
}
```

`Context` also works without coroutines (request-scoped storage). Prefer it in
shared code for safety.

## Concurrent execution

```php
use Workerman\Coroutine;
use Workerman\Coroutine\Barrier;
use Workerman\Coroutine\Parallel;

// Parallel: run concurrently and collect results
$parallel = new Parallel();
$parallel->add(fn () => UserService::profile($id));
$parallel->add(fn () => OrderService::recent($id));
$parallel->add(fn () => Http::get('https://api.example.com/x')->getBody());
[$profile, $orders, $ext] = array_values($parallel->wait());

// Barrier: wait for a set of coroutines
$barrier = Barrier::create();
foreach ($ids as $id) {
    Coroutine::create(function () use ($id) {
        NotifyService::push($id);
    });
}
Barrier::wait($barrier);
```

## Connection pools

One process may run many concurrent requests; a shared single DB/Redis
connection will interleave packets. Official components include pools — just
configure:

```php
// pool section per connection in config/database.php / config/redis.php
'pool' => [
    'max_connections' => 5,     // max per process
    'min_connections' => 1,
    'wait_timeout'    => 3,     // seconds waiting for a free connection
    'idle_timeout'    => 60,
    'heartbeat_interval' => 50,
],
```

Custom clients (HTTP SDKs, gRPC, etc.) must also be pooled or one instance per
coroutine. Never hold a raw connection on a singleton under coroutines.

## Coroutine guidelines

1. **Business code rarely needs rewrites**: controllers and ORM usage stay the
   same; pooling/context are handled in components.
2. Statics may hold **immutable** data only (config, maps); mutable request
   state goes in `Context`.
3. Under Swoole, `sleep()`, PDO, Redis, and file IO can be auto-coroutineized;
   under Fiber they remain blocking.
4. Avoid `flock` exclusive waits across coroutines (deadlock risk); use Redis
   locks.
5. Benchmark: CPU-bound or fast local queries may gain little; multi-process
   blocking is often enough.
