# Database, Redis, and Cache

## Database (illuminate/database, Laravel-style)

Install (not included in the skeleton by default):

```bash
composer require -W webman/database illuminate/pagination illuminate/events symfony/var-dumper
```

Configure `config/database.php` (multi-connection supported). Query builder:

```php
use support\Db;

$users = Db::table('users')->where('status', 1)->orderByDesc('id')->limit(10)->get();
$user  = Db::table('users')->find($id);
$id    = Db::table('users')->insertGetId(['name' => 'foo', 'created_at' => now()]);
Db::table('users')->where('id', $id)->update(['name' => 'bar']);
Db::table('users')->where('id', $id)->delete();

// Named connection
$data = Db::connection('report')->table('stats')->get();
```

## Eloquent models

Extend `support\Model`:

```php
<?php

declare(strict_types=1);

namespace app\model;

use support\Model;

class User extends Model
{
    protected $table = 'users';
    protected $primaryKey = 'id';
    public $timestamps = true;       // needs created_at / updated_at
    protected $fillable = ['name', 'email', 'status'];
    protected $casts = ['status' => 'integer', 'meta' => 'array'];

    public function orders()
    {
        return $this->hasMany(Order::class);
    }
}
```

```php
$user = User::query()->where('email', $email)->first();
$user = User::with('orders')->find($id);   // eager load, avoid N+1
User::create(['name' => 'foo', 'email' => 'a@b.c']);
```

## Transactions

```php
use support\Db;
use Throwable;

Db::transaction(function () use ($from, $to, $amount) {
    Db::table('wallet')->where('user_id', $from)->decrement('balance', $amount);
    Db::table('wallet')->where('user_id', $to)->increment('balance', $amount);
});

// Manual control
Db::beginTransaction();
try {
    // ...
    Db::commit();
} catch (Throwable $e) {
    Db::rollBack();
    throw $e;
}
```

## Pagination

```php
// requires illuminate/pagination
$paginator = Db::table('users')->paginate(15);
return json([
    'total' => $paginator->total(),
    'data'  => $paginator->items(),
    'page'  => $paginator->currentPage(),
]);
```

## think-orm (optional alternative)

Some projects use think-orm (`composer require -W webman/think-orm`) with
ThinkPHP-style APIs:

```php
use think\facade\Db;

$users = Db::table('users')->where('status', 1)->select();
```

Follow the project's existing choice; do not mix both ORMs.

## Redis

```bash
composer require -W webman/redis
```

Configure `config/redis.php` (multi-connection, pool options). API matches
Laravel Redis:

```php
use support\Redis;

Redis::set('key', 'value', 'EX', 3600);
Redis::get('key');
Redis::incr('counter');
Redis::hSet('user:1', 'name', 'foo');
Redis::zAdd('rank', 100, 'user1');

// Named connection
Redis::connection('cache')->get('key');

// Simple distributed lock
$ok = Redis::set('lock:order:' . $id, '1', 'EX', 10, 'NX');
if (!$ok) {
    return json(['code' => 1, 'msg' => 'busy']);
}
try {
    // business logic
} finally {
    Redis::del('lock:order:' . $id);
}
```

## Cache (`support\Cache`)

```bash
composer require -W webman/cache   # symfony/cache; file/redis/array
```

```php
use support\Cache;

Cache::set('config:site', $data, 600);
$data = Cache::get('config:site');
Cache::delete('config:site');
```

## Connection management under resident memory

- Official Db/Redis components already **reconnect on disconnect**. Do not
  `new` long-lived PDO/Redis in business code.
- For custom connections in a process, initialize in `onWorkerStart` and
  handle reconnect; do not open a new connection per request/message.
- Under **v2 coroutines**, `pool` settings in `config/database.php` /
  `config/redis.php` (`max_connections`, etc.) take effect; components
  borrow/return automatically. Without coroutines, each process typically
  holds one connection.
- Slow queries, `sleep()`, and large loops block all requests on that process
  (non-coroutine mode). Offload heavy work to queues (`webman/redis-queue`,
  `webman/rabbitmq`) or a dedicated process.
