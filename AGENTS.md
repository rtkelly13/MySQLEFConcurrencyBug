# AGENTS.md

A single-file reproduction; [README.md](README.md) says what it shows and how to run it.

## Commands

| Task | Command |
|---|---|
| Build | `dotnet build` |
| Run | `dotnet run --project MySQLEFConcurrencyBug -- "<connection string>"` |

## Rules

- The program drops the database in its connection string. Never point it at a
  database that holds anything you want to keep.
- Keep the package versions as they are: the reproduction is for those versions.
  Test a newer provider on a branch.
