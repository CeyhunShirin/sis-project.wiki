# Release notes - v1.0

- Student CRUD (add, list, get, update, delete, count), CSV import and export via `list --format csv`.
- PostgreSQL 16 in a container, data in a named volume.
- Bash scripts: start, stop, reset, status, test, push.
- Docker image: `ceyhunsirin/sis-project-app:v1.0` on Docker Hub.
- 30 automated tests; CI with shellcheck, build, tests and image smoke test.
- Known limits: no user accounts or permissions; the CLI runs inside the container through `docker exec`.
