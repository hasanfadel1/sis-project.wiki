# Week 1 Progress Report (25/11/2026 – 02/12/2026)

## Overview
Successfully completed the initial setup and repository structure for the individual **Student Information System (SIS)** term project. The project is a C++ CLI application integrated with PostgreSQL and managed through Bash scripts and Docker containers.

## Completed Tasks
* Created GitHub and Docker Hub accounts using my official university email address.
* Initialized the `sis-project` repository with `main` and `develop` branches, along with `.gitignore`, `LICENSE`, and `README.md` files.
* Prepared the local Ubuntu (WSL2) development environment by installing Git, Docker, the C++ compiler (`g++`), CMake, `libpqxx`, PostgreSQL client tools, and `shellcheck`.
* Created the initial GitHub Issues covering Docker/Bash orchestration, C++ CRUD operations using `libpqxx`, testing, CI, and documentation.
* Set up the GitHub Projects board and added the created issues.
* Prepared the initial project files, including `Dockerfile`, `scripts/start.sh`, and `scripts/stop.sh`, using separate `feature/*` branches and Pull Requests that were successfully merged into `develop`.

## Plan for Week 2 (02/12/2026 – 09/12/2026)
* Set up PostgreSQL container persistence with a named Docker volume and a private bridge network.
* Develop idempotent Bash scripts (`start.sh`, `stop.sh`, `status.sh`, `reset.sh`, and `push.sh`) using `set -euo pipefail`, `pg_isready`, and `.env` / `.env.example` files, without relying on Docker Compose.
* Build the first version of the application Docker image and publish it to Docker Hub.
