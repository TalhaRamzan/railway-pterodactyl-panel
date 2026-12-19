# Test log

## 2026-12-17: Panel v2.0.0 (first build)

Local (Docker, docker-compose.yml):
- First boot: panel waited for MariaDB (3 retries), ran schema + migrations + seed, created `admin` (root_admin=1). PASS
- Login as admin in the browser, dashboard API `/api/client` 200. PASS
- Recreate panel container: `Nothing to migrate`, still 1 user (no duplicate admin). PASS
- Idle RAM: panel 112 MB, MariaDB 113 MB, Redis 9 MB.

Railway source project:
- Migrations, `Admin user created: admin`, php-fpm / nginx / queue-worker / scheduler RUNNING. PASS
- `/auth/login` 200 over HTTPS. PASS
- Generated template: 0 inputs without defaults, all secrets via `${{secret()}}`. PASS
- Template deploy test in an empty project: Panel/MariaDB/Redis SUCCESS, admin created, `/auth/login` 200 over HTTPS; test project deleted. PASS
- Published 2026-12-18 as `pterodactyl-panel-1`.
- Fresh-user test of the published template (2026-12-18): SUCCESS, admin created once, login 200; redeploy: "Nothing to migrate", no second admin, login 200. Test project deleted. PASS
- Deep check on Railway (2026-12-20, fresh marketplace deploy): login page assets are relative and all load 200
  over HTTPS (no mixed content); the shipped reCAPTCHA site key is accepted by Google for a `*.up.railway.app`
  origin (anchor check, no "invalid domain"); `/api/application/users` without a key -> 401 JSON; no errors in
  logs; admin created once; php-fpm, nginx, queue-worker, scheduler RUNNING. Test project deleted. PASS
