# Context for AI Assistants

The repository rules live in one place: [`docs/00-repo-contract.md`](docs/00-repo-contract.md).
Read it before any change and follow it.

Two rules for agents:

1. **Use `just` recipes** for every execution flow (validate, test, plan,
   deploy, destroy, output). Never call the underlying tools directly when a
   recipe exists.
2. **Never modify the system.** No sudo, no package installs, no service
   restarts. Work only inside the repository. If a dependency is missing, tell
   the user.