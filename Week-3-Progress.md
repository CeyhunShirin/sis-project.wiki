# Week 3 - Application and delivery

Milestone: **Week 3 - App and delivery** (issues #8 to #13), pull requests #17 to #22.

Done:
- Input validation (id, name, surname, department, email) with unit tests.
- `StudentRepository` with CRUD, parameterised SQL and transactions; CSV import is all-or-nothing.
- Command-line interface with exit codes (1 = usage error, 2 = database error).
- GoogleTest suite: 30 tests, all passing.
- GitHub Actions: shellcheck, build + tests with a PostgreSQL service, image smoke test, Docker Hub push on version tags.
- README, INSTALL, MANUAL, demo script.
- Release pull request `develop` -> `main` (#22).
