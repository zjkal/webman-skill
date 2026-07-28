# Lifecycle, Memory Leaks, and State Pollution

## Lifecycle model

| Object | Lifetime |
|---|---|
| Worker process | Resident until stop/restart (graceful rebuild on reload) |
| Controller instance | `controller_reuse=false` (default): per request; `true`: process-resident |
| Middleware instance | Process-resident (singleton) |
| Static properties / globals | Process-resident |
| Locals / `$request` dynamic attrs | Request-scoped; destroyed after the request |
| `support\Context` | Request-scoped (coroutine-safe); auto-cleared |

`config/server.php` `max_package_size` and ordinary business exceptions do not
exit the process. `exit` / `die` and fatal errors do (supervisor may respawn;
all connections on that process drop).

## Four typical leak sources

```php
// 1. Unbounded static/global arrays
class Cache
{
    public static array $data = [];          // write-only → leak
    public static function set($k, $v) { static::$data[$k] = $v; }
}

// 2. Accumulating controller properties when controller_reuse=true
class FooController
{
    public array $log = [];
    public function index(Request $request)
    {
        $this->log[] = $request->path();     // +1 per request, never freed
        return response('ok');
    }
}

// 3. Timers/listeners registered per request and never removed
public function index(Request $request)
{
    Timer::add(60, fn () => doSomething()); // one leaked timer per request
}

// 4. Singletons holding large object graphs (closures capturing $this, cycles)
```

## Prevention

- Cache only **bounded** data at process scope: LRU, fixed-size truncate, or
  Redis/APCu.

```php
class LocalCache
{
    private static array $data = [];
    private const MAX = 1000;

    public static function set(string $k, mixed $v): void
    {
        if (count(static::$data) >= self::MAX) {
            array_shift(static::$data);   // simple FIFO eviction
        }
        static::$data[$k] = $v;
    }
}
```

- Three valid homes for request data: locals, `$request` dynamic attributes
  (middleware → controller), `support\Context`.
- Register timers only in `onWorkerStart`. If you must add dynamically, keep
  the timer id and `Timer::del($timerId)` when done.
- Singletons (e.g. php-di defaults) must not grow mutable arrays; if needed,
  provide cleanup.

## State pollution (subtler than leaks)

Leftover data from the previous request is read by the next:

```php
// Anti-pattern: "current user" on a static
class Auth
{
    public static ?User $current = null;
    public static function login(User $u): void { static::$current = $u; }
}
// After A logs in, B may see A's user without logging in → authz bug

// Correct: attach to $request or Context
$request->user = $user;                 // in middleware
Context::set('user', $user);            // coroutine / shared style
```

How to audit: search for `static` and `global`, and classify each mutable
static as "process config" vs "mistaken request state".

## Memory debugging

```bash
php start.php status        # watch the memory column per process
```

- Steady climb without recovery → binary-search by commenting business code.
- workerman may call `gc_collect_cycles()` after requests (version-dependent);
  normal jitter is fine; only monotonic growth is a leak.
- Safety net: there is no `max_request` like PHP-FPM; a crontab that runs
  `php start.php reload` can rebuild processes (symptom relief — still fix the
  root cause).

## What reload covers

| Change | reload | restart |
|---|---|---|
| `app/` business code, `config/route.php` | ✅ | ✅ |
| `config/process.php`, `start.php` | ❌ | ✅ |
| Timers/connections already created in `onWorkerStart` | ❌ (old process dies, new rebuilds; watch `reloadable=false`) | ✅ |
| New Composer dependencies | ❌ (prefer restart) | ✅ |

For debugging: foreground `php start.php start` with `'debug' => true` in
`config/app.php`. `var_dump` goes to the terminal, not the browser; send
browser output via return values or `Log`.
