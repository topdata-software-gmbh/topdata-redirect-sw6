# AGENTS.md — topdata-redirect-sw6

Shopware 6.7 plugin (`shopware/core: 6.7.*`, PHP 8.2+). Plugin class: `Topdata\TopdataRedirectSW6\TopdataRedirectSW6`. Namespace root `Topdata\TopdataRedirectSW6\` → `src/`.

## Status
- **Current state**: Scaffold. Only example controllers, example command, example twig view, and minimal `config.xml` / `services.xml` / `routes.xml` exist. No domain logic, no entities, no DAL, no migrations.
- **Active plan**: `_ai/backlog/active/260701_1700__IMPLEMENTATION_PLAN__new-plugin-rebuild.md` describes the target architecture (Matcher pipeline with `RedirectMatcherPathMap`, `RedirectMatcherRegex`, `RedirectMatcherProductSuccessor`; decorates `Shopware\Core\Framework\Routing\CanonicalRedirectService`). Read it before adding new code.
- Backlog folder structure: `_ai/backlog/{active,archive,epics,reports,technical_decisions}` — do not put new code here.

## Layout
- `src/TopdataRedirectSW6.php` — plugin lifecycle (currently empty `Plugin` subclass)
- `src/Command/` — Symfony console commands (`#[AsCommand]`)
- `src/Controller/` — both admin API (`#[Route(defaults: ['_routeScope' => ['api']])]`) and storefront (`#[RouteScope(scopes: ['storefront'])]`)
- `src/Service/` — empty (`.gitkeep`)
- `src/Resources/config/{config.xml,routes.xml,services.xml,plugin.png}` — plugin config, attribute-route import (`../../Controller/**/*Controller*.php`), explicit `public="true"` services for controllers
- `src/Resources/views/storefront/` — Twig templates, referenced as `@TopdataRedirectSW6/storefront/...`
- `tests/` — empty (`.gitkeep`). PHPUnit 11.x is the planned test stack per the implementation plan.
- No CI, no linter config, no phpstan/psalm config, no `Makefile`, no `package.json`.

## Conventions
- Topdata foundation: `CliLogger`, constructor property promotion, PHP 8 attributes (no `services.yaml`, no annotations).
- Routes are attribute-based; `routes.xml` imports `src/Controller/**/*Controller*.php` automatically.
- Controllers that render storefront must be declared `public="true"` in `services.xml` with explicit `setContainer` call (see existing entries).
- Admin API controllers use `_routeScope => ['api']`; storefront controllers use `#[RouteScope(scopes: ['storefront'])]` and extend `Shopware\Storefront\Controller\StorefrontController` (note: `RouteScope` annotation, not Symfony Route defaults).
- `composer.json` `extra.shopware-plugin-class` MUST stay in sync with `src/TopdataRedirectSW6.php` FQCN.
- Gitignored: `src/Resources/public/administration/`, `src/Resources/app/storefront/dist/`, `vendor/`, `node_modules/`. All `.gitkeep` files must be preserved.

## Gotchas
- No vendor/ in repo. Plugin is consumed by a parent Shopware 6.7 installation; `composer install` is done there, not here.
- No `bin/` directory — no local `psalm`, `phpstan`, `phpunit`, `eslint`, `twigcs`, etc. To lint/typecheck/test, run from the host Shopware project that has this plugin installed.
- `tests/` is intentionally empty. Adding tests means adding `phpunit.xml` (or similar) — none is committed yet.
- Plugin name is `topdata/redirect-sw6` (composer) / `TopdataRedirectSW6` (Shopware label). Mismatch is intentional; don't "fix" it.
- The `Example*` files are scaffolding, not domain code. Don't extend them as-is for production features — replace with real implementations per the plan.