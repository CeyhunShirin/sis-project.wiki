# Student Information System (System Programming term project)

A C++ command-line student record system. It stores data in PostgreSQL and runs in two Docker containers (the official postgres image and our own application image) on a private bridge network. Bash scripts start, stop, reset and check everything.

Author: Jeyhun Shirin, student no. 230304112.

## Pages
- [Week 1 Progress](Week-1-Progress)
- [Week 2 Progress](Week-2-Progress)
- [Week 3 Progress](Week-3-Progress)
- [Architecture](Architecture)
- [Design Decisions](Design-Decisions)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)
- [Demo Script](Demo-Script)
- [Git Workflow](Git-Workflow)
- [Release Notes v1.0](Release-Notes-v1.0)

## Quick start
Copy `.env.example` to `.env`, set `DB_PASSWORD`, then run `./scripts/start.sh`. See INSTALL.md and MANUAL.md in the repository.
