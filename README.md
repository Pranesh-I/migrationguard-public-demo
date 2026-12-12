# MigrationGuard public demo

This repository contains synthetic PostgreSQL fixtures for demonstrating the MigrationGuard compatibility check. The baseline models an empty customers table. The migration files are fixtures for analysis.

## Review a pull request

1. Open **Checks** and find **MigrationGuard / compatibility** from the installed MigrationGuard App. Confirm the result belongs to the latest commit shown on the PR.
2. A failure means the compatibility gate prevents merging into main. A green docs-only check means MigrationGuard verified that the pull request changes no SQL under the configured migration directory.
3. Use the check summary for the public demo result. Full report access belongs to the local MigrationGuard test environment.
