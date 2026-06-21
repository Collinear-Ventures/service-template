# service-template

A GitHub **template repository** for standalone, secret-less services deployed on Railway.
Captures the shared pattern behind `keldova/Dockerfile.log-mcp` and `session_fit/Dockerfile.mcp`:
single-stage build, no embedded secrets, port 8080, a `/health` probe, and a non-root user.

## Why a dedicated Dockerfile per service

Railway ignores Dockerfile build targets and builds only the last stage. An isolated
service therefore needs its own single-purpose Dockerfile instead of a `--target` into a
shared multi-stage build. Select it per service with `RAILWAY_DOCKERFILE_PATH=Dockerfile.<service>`.

## Variants

| File | Use for |
|---|---|
| `Dockerfile.python` | Python services using `uv` (e.g. keldova log-mcp) |
| `Dockerfile.dotnet` | .NET / ASP.NET Core services (e.g. session_fit mcp) |

## Use

1. Copy the matching variant into your repo, renamed `Dockerfile.<service>`.
2. Replace the `__PLACEHOLDERS__`:
   - Python: `__EXTRA__` (optional-deps extra; remove the flags if none), `__APP_MODULE__`.
   - .NET: `__PROJECT_DIR__`, `__PROJECT__`, optional `__ROLE_ENV__`; remove the
     `Directory.*.props` COPY line if the repo has no central package management.
3. On Railway set `RAILWAY_DOCKERFILE_PATH=Dockerfile.<service>` for the service.
4. Ensure the app serves `GET /health` on port 8080 and reads only its own env vars.

## Contract

- **Port:** 8080 (`EXPOSE 8080`; Python reads `$PORT`, .NET sets `ASPNETCORE_URLS`).
- **Health:** `GET /health` returns 200; wired to `HEALTHCHECK`.
- **Secret-less:** never copy or set the main app/PHI database connection or keys.
- **Non-root:** Python uses a dedicated `app` user; .NET uses `$APP_UID`.
