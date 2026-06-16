# Server Orchestration

E2E tests only mean something when the real servers are up. This file covers how to figure out
which servers a feature needs, check whether they're already running, start the ones that aren't,
and confirm they're actually ready before testing.

## 1. Determine the required servers

From the Phase-1 system map, list every process the feature's flow depends on end to end:

- the **frontend** dev/preview server,
- each **backend** the flow calls (directly or transitively),
- shared **infra** the backends need to boot: database, cache, message broker, mock auth, etc.

Only include what this feature actually exercises. A backend the feature never calls doesn't need
to be up.

## 2. Discover how each server starts and on what port

Look, in this order, for the authoritative answer:

1. `docker-compose.yml` / `compose.yaml` — often the fastest way to bring up everything (DB +
   backends) consistently. `docker compose up -d` then wait on health.
2. `README` / `CONTRIBUTING` / docs — usually states the run command and port.
3. `package.json` `scripts` (`dev`, `start`, `serve`), `Makefile`, `Procfile`, `justfile`.
4. Framework defaults: Vite 5173, CRA/React 3000, Next 3000, Vue 8080, Angular 4200,
   Spring Boot 8080, Express varies, FastAPI/uvicorn 8000, Django 8000, Flask 5000, Go varies.
5. `.env` / `.env.example` for `PORT`, `BASE_URL`, DB connection strings, and inter-service URLs.

Record for each server: working directory, install command (if deps not installed), start command,
host:port, and health signal (see below). Honor `.nvmrc`/`.tool-versions`/`engines` and the
dependency manager actually used (npm vs pnpm vs yarn; pip vs poetry vs uv; maven vs gradle).

## 3. Check whether it's already running

Don't start what's already up. Probe the port / health endpoint first:

```bash
# is something listening on the port?
(curl -sf -o /dev/null "http://localhost:8080/health" && echo UP) || echo DOWN
# or, port-only check:
(nc -z localhost 8080 && echo PORT_OPEN) || echo PORT_CLOSED
```

If a server is already healthy, reuse it and note that the skill did not start it (so you won't
shut down something the user was running).

## 4. Start the missing servers

Start backends and their infra **before** the frontend (the frontend often probes the API on
boot). Start each as a non-blocking background process and capture logs for diagnosis:

```bash
# example: a backend
cd /path/to/backend
nohup <start-command> > /tmp/sdd-backend.log 2>&1 &
echo $! > /tmp/sdd-backend.pid
```

Install dependencies first only if needed (`node_modules` missing, venv not created, etc.).
Keep one log file per server — you'll read these in the self-heal loop when tests fail.

## 5. Wait for readiness (poll — don't sleep-and-hope)

A start command returning does not mean the server is ready. Poll the health signal until it
answers or you time out:

```bash
wait_for() {  # wait_for <url> <name> [timeout_seconds]
  local url="$1" name="$2" timeout="${3:-60}" start=$SECONDS
  until curl -sf -o /dev/null "$url"; do
    if (( SECONDS - start > timeout )); then
      echo "TIMEOUT waiting for $name ($url)"; tail -n 40 /tmp/sdd-*.log; return 1
    fi
    sleep 1
  done
  echo "$name READY"
}
wait_for "http://localhost:8080/health" backend 90
wait_for "http://localhost:5173"        frontend 60
```

Health signal preference: a real health/readiness endpoint > any 200/legitimate HTTP response on
the base URL > raw TCP port open. For databases, use the proper client check (`pg_isready`,
`mysqladmin ping`, `redis-cli ping`) rather than a port probe.

Playwright's own `webServer` config can also start and wait on servers (see the testing
reference). Use it for the frontend when a single command suffices; use this manual orchestration
when multiple backends/infra must come up in order.

## 6. Track and clean up

Keep a small table of {server, started-by-skill?, pid, log path, url}. Report it in the final
report. Shut down only the servers the skill started, and only if the user wants a clean exit —
leave pre-existing servers alone. Kill via the saved PID:

```bash
kill "$(cat /tmp/sdd-backend.pid)" 2>/dev/null || true
```

## Failure tips

- Port already in use but unhealthy → a stale process; identify with `lsof -i :PORT` and decide
  whether to reuse or restart.
- Backend boots then exits → read its log; almost always a missing env var, DB not ready, or a
  migration not run. Bring up infra and run migrations/seed first.
- Frontend can't reach backend → check the frontend's API base URL/proxy config matches the
  backend's actual port; CORS may also need the test origin allowed.
