# Design decisions

1. **No docker-compose.** The assignment forbids it, so the scripts create the network, volumes and containers with plain `docker` commands. CI fails if a compose file appears.
2. **Parameterised SQL only** (`exec_params`). User input is never joined into a query string.
3. **Validation separate from the database.** It can be unit-tested without PostgreSQL.
4. **All-or-nothing CSV import** in one transaction.
5. **Different exit codes** for usage errors (1) and database errors (2) so scripts can tell them apart.
6. **Named volumes** for data and logs, so `stop.sh` keeps the data and only `reset.sh --yes` deletes it.
7. **Non-root runtime image** (uid 10001).
8. **`postgres:16` instead of `postgres:latest`** to keep the database version stable. It can be changed with `POSTGRES_IMAGE` in `.env`.
9. **Secrets** live only in `.env` (ignored by Git) and in GitHub repository secrets for CI.
