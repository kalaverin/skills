# structlog-skill

On-demand reference skill for the `structlog` structured logging library (Python), grounded in the structlog 26.1.0 source.

Activates when project source imports or configures structlog (`import structlog`, `from structlog ...`, `structlog.configure`) — presence in dependencies alone does not trigger it.

Contents of `SKILL.md`:

- Core model: event dict, processor chain, bound loggers.
- Canonical development (`ConsoleRenderer`) and production (stdlib `ProcessorFormatter` + `JSONRenderer`) configurations.
- Processors reference table.
- Request-scoped context via `structlog.contextvars`.
- Exception rendering, including exception groups.
- Testing helpers: `capture_logs`, `LogCapture`, `CapturingLogger`.
- Typing, performance, zx ecosystem integration (`zx.lib.structlog.configure`), 26.1.0 gotchas, source-vs-docs conflicts.
- `references/recipes.md` — 12 usage recipes (binding, correlation ids, context layers, lazy values, event vocabulary, extra fields, module loggers, exceptions, conditional logging, testing, middleware, zx).
- `references/stdlib_migration.md` — 8 was/now idioms migrating stdlib `logging` code to structlog.
