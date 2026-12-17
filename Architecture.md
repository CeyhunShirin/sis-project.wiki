# Architecture

```
 host (Windows, Git Bash)
   |  ./scripts/start.sh, ./sis ...
   v
 Docker private bridge network  "sis-net"
   +-- container sis-db   (postgres:16)  -- named volume sis-pgdata
   +-- container sis-app  (own image)    -- named volume sis-logs
```

Layers inside the C++ program:

| Part | Files | Job |
|------|-------|-----|
| CLI | `cli.hpp/.cpp`, `main.cpp` | parse arguments, call the repository, print results, choose exit code |
| Validation | `validator.hpp/.cpp` | check every field, no I/O |
| Repository | `repository.hpp/.cpp` | all SQL with libpqxx, transactions |
| Config | `config.hpp/.cpp` | read DB settings from environment variables |
| Logger | `logger.hpp/.cpp` | write log lines to the log volume |

Data flow: `./sis add ...` -> `docker exec sis-app sis add ...` -> parse -> validate -> repository -> PostgreSQL on `sis-db`.

The database port is not published to the host. Only the application container can reach it.
