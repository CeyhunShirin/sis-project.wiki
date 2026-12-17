# Testing

Run all tests inside Docker:

```
./scripts/test.sh
```

It builds the `test` stage of the Dockerfile and runs `sis_tests` against a temporary PostgreSQL container.

Result of the last run: 30 tests in 9 test suites, 30 passed.

| Area | File |
|------|------|
| Validation rules | `tests/test_validator.cpp` |
| Repository and transactions (needs PostgreSQL) | `tests/test_repository.cpp` |
| Command-line argument parsing | `tests/test_cli_args.cpp` |

Other checks:
- `shellcheck -x sis scripts/*.sh` (also runs in CI).
- Manual idempotency check: run `start.sh` twice, run `stop.sh` then `start.sh`, data must still be there.
- Manual reset check: `reset.sh --yes`, then `start.sh` creates everything again.
