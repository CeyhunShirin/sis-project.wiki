# Student Information System (System Programming term project)

A C++ command-line student record system. It stores data in PostgreSQL and runs in two Docker containers (the official postgres image and our own application image) on a private bridge network. Bash scripts start, stop, reset and check everything.

Author: Jeyhun Shirin, student no. 230304112.

Pages: Weekly progress (Week 1, Week 2, Week 3), Architecture, Design decisions, Testing, Troubleshooting, Demo script.

Quick start: copy .env.example to .env, set DB_PASSWORD, then run ./scripts/start.sh. See INSTALL.md and MANUAL.md in the repository.