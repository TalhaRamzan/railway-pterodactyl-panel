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

## 2026-12-26: fresh-user test + 1 GB (Trial) check

Template `pterodactyl-panel-1`: Panel v2.0.0, MariaDB 11.8.10, Redis 8.6.8 (all digest-pinned), 3 services, zero inputs.
- Deploy: all 3 SUCCESS in ~1 min; migrations + `Admin user created: admin` at first boot. PASS
- URL: `/auth/login` 200 over HTTPS. PASS
- Login: the login form has reCAPTCHA on (shipped key), so no scripted web login. Instead (MariaDB TCP proxy on the
  test project): exactly 1 user, `admin`, root_admin=1, and `ADMIN_PASSWORD` verifies against its bcrypt hash. PASS
- Record: location `fresh-1226` created (DB insert). PASS
- Restart (`railway redeploy` Panel): "Nothing to migrate", still 1 user, location still there, login 200,
  php-fpm/nginx/queue-worker/scheduler RUNNING. PASS
- Logs: no errors (only Redis overcommit warning, MariaDB io_uring warning, one "Aborted connection" when the old
  Panel container stopped). PASS
- 1 GB (Trial): all 3 at 1 GB / 2 vCPU + new deployments: SUCCESS, login 200 for 4 min, no OOM/restart. PASS
  Service count 3 (exactly Free's cap). RAM: Panel ~0.21 GB (peak 0.55 GB during redeploy), MariaDB ~0.15 GB, Redis ~0.01 GB.
- Test project deleted. PASS

## 2026-12-28: full re-test at 1 GB (Trial)

- Fresh deploy from `pterodactyl-panel-1`: all 3 SUCCESS. Then all at 1 GB / 2 vCPU + new deployments: SUCCESS.
- `/auth/login` 200. Via a MariaDB TCP proxy: exactly 1 user `admin`, root_admin=1, `ADMIN_PASSWORD` verifies against
  the stored hash (PHP password_verify). Location `retest-1228` created. PASS
- Redeploy Panel: login 200, still 1 user, location still there, no error lines in Panel logs. PASS
- Test project deleted.
