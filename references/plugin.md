# Plugin Development

webman has two plugin types — do not mix them up:

| Type | Shape | Purpose | Location |
|---|---|---|---|
| Library plugin | Composer package | Shared components (SDK, middleware, queue driver) | `vendor/` + `config/plugin/` |
| Application plugin | Mini-app | Installable feature modules (shop, user center) | `plugin/` directory |

## Library plugins

### Using

```bash
composer require webman/redis-queue
```

Config is copied to `config/plugin/{vendor}/{name}/` and read via
`config('plugin.webman.redis-queue.redis.default')`. Toggle with `enable` in
that plugin's `app.php`.

### Developing

```bash
composer require webman/console
php webman plugin:create --name=foo/my-plugin
```

Generated layout:

```
vendor/foo/my-plugin/          # often a symlink or separate repo during development
├── composer.json
└── src/
    ├── Install.php            # install/uninstall (copies config into host project)
    └── config/plugin/foo/my-plugin/
        ├── app.php            # ['enable' => true]
        ├── bootstrap.php      # init classes on worker start
        ├── middleware.php     # plugin middleware
        ├── process.php        # plugin processes
        └── route.php          # plugin routes
```

Key `composer.json` bits:

```json
{
    "name": "foo/my-plugin",
    "type": "library",
    "require": { "webman/framework": "^1.5 || ^2.0" },
    "autoload": {
        "psr-4": { "Foo\\MyPlugin\\": "src" }
    },
    "scripts": {
        "post-package-install": ["Foo\\MyPlugin\\Install::install"],
        "pre-package-uninstall": ["Foo\\MyPlugin\\Install::uninstall"]
    }
}
```

Publish: `php webman plugin:export --name=foo/my-plugin`, then push to
Packagist.

## Application plugins

Live under the host project's `plugin/` directory — a scaled-down webman app:

```
plugin/cms/
├── app/
│   ├── controller/
│   ├── middleware/
│   └── model/
├── config/          # own config (app, route, middleware, database, …)
├── public/          # static assets via /app/cms/...
└── api/             # interfaces exposed to other plugins / host (convention)
```

- URL pattern: `/app/{plugin}/{controller}/{action}`, e.g.
  `/app/cms/article/list`.
- Plugin config: `config('plugin.cms.app.debug')` (also uses the `plugin.`
  prefix; no vendor segment for app plugins).
- DB, Redis, and processes can be defined in the plugin's own `config/` and
  are merged automatically.
- Scaffold: `php webman app-plugin:create cms` (needs `webman/console`).
- App plugins can ship as zip via the webman-admin marketplace; use
  `install.sql` / `Install.php` for schema setup.

## Choosing

- Shared capability (SMS SDK wrapper, rate-limit middleware) → library plugin.
- Full module with pages, routes, and tables → application plugin.
- Code only for this project → keep it in `app/`; do not over-pluginize.
