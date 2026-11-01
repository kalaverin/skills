---
name: structlog-skill
description: "MANDATORY reference for structlog (structured logging for Python) in any project that imports or configures structlog. Use when writing, editing, or reviewing code with `import structlog`, `structlog.configure`, processors, `structlog.contextvars`, `ProcessorFormatter`, `ConsoleRenderer`, `capture_logs`, or any structlog API. Teaches correct configuration for development console output and production JSON through stdlib integration, request-scoped contextvars, exception rendering, testing helpers, typing, and performance. Version-targeted at structlog 26.1.x; check the project's installed version before applying 26.1-specific notes."
triggers:
  request: "structlog, структлог, structured logging python, structlog configure/processors/contextvars, ProcessorFormatter, ConsoleRenderer, merge_contextvars, bind_contextvars, capture_logs, structlog testing, structlog typing, zx.lib.structlog, zx structlog configure, kalib"
  reason: "Project source imports or configures structlog; all structlog API usage must follow this reference."
runtime: true
requires:
  - python-lang
version: 0.1.0
---

# SKILL: structlog Structured Logging Reference

[ref: #structlog-skill]

This skill governs every use of the `structlog` library in project code. It is grounded in the structlog 26.1.0 source; where web documentation disagrees with the installed source, the source wins (see §12). General Python style stays with `python-lang`; this skill owns structlog-specific API and configuration decisions.

## 1. Core Model

[ref: #structlog-core-model]

- Everything is functions that take and return an **event dict**; a processor chain transforms the dict, and the final processor returns the rendered output (string/bytes) or `(args, kwargs)` for stdlib.
- A **bound logger** (`structlog.get_logger()`) is an immutable context carrier: `bind(**kw)` returns a new logger with merged context; `unbind(*keys)` raises `KeyError` on missing keys; `try_unbind(*keys)` ignores missing keys; `new(**kw)` clears context and binds fresh (use for per-task loggers).
- `structlog.configure(processors, wrapper_class, context_class, logger_factory, cache_logger_on_first_use)` is global and repeatable; `None` arguments leave the setting unchanged. `configure_once(...)` warns `RuntimeWarning` on repeated calls; `reset_defaults()` restores builtins; `is_configured()` / `get_config()` introspect.
- `get_logger(*args, **initial_values)` returns a lazy proxy that assembles the real bound logger on first use.
- Builtin defaults (no configuration at all): `merge_contextvars`, `add_log_level`, `StackInfoRenderer()`, `set_exc_info`, `TimeStamper`, `ConsoleRenderer` with auto color detection, writing to stdout via `PrintLoggerFactory`.

## 2. Canonical Development Configuration

[ref: #structlog-dev-config]

Goal: colorful, aligned, human-readable console output with rich tracebacks.

```python
import structlog

structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="%Y-%m-%d %H:%M:%S", utc=False),
        structlog.dev.ConsoleRenderer(),
    ],
    logger_factory=structlog.PrintLoggerFactory(),
    wrapper_class=structlog.make_filtering_bound_logger("DEBUG"),
)
```

- Shortcut for stdlib-backed defaults: `structlog.stdlib.recreate_defaults(log_level=logging.NOTSET)`.
- With `rich` installed, `ConsoleRenderer` pretty-prints exceptions automatically; do NOT put `format_exc_info` in a dev chain that uses `ConsoleRenderer` — it conflicts with pretty printing.
- Prefer one configuration switch driven by env (e.g. `APP_ENV`): dev chain above in development, §3 chain in production. Form settings once at startup, never per module.

## 3. Canonical Production Configuration (stdlib Integration)

[ref: #structlog-prod-config]

Goal: JSON lines on stdout/stderr, one pipeline for structlog events and foreign stdlib log records, rendering owned by `logging`.

```python
import logging.config

import structlog

shared_processors: list[structlog.typing.Processor] = [
    structlog.contextvars.merge_contextvars,
    structlog.stdlib.add_log_level,
    structlog.stdlib.add_logger_name,
    structlog.processors.TimeStamper(fmt="iso", utc=True),
    structlog.processors.StackInfoRenderer(),
    structlog.processors.format_exc_info,
    structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
]

structlog.configure(
    processors=shared_processors,
    wrapper_class=structlog.stdlib.BoundLogger,
    logger_factory=structlog.stdlib.LoggerFactory(),
    cache_logger_on_first_use=True,
)

logging.config.dictConfig(
    {
        "version": 1,
        "formatters": {
            "json": {
                "()": structlog.stdlib.ProcessorFormatter,
                "processors": [structlog.processors.JSONRenderer()],
                "foreign_pre_chain": shared_processors[:-1],
            },
        },
        "handlers": {
            "default": {
                "class": "logging.StreamHandler",
                "formatter": "json",
            },
        },
        "loggers": {"": {"handlers": ["default"], "level": "INFO"}},
    }
)
```

- `ProcessorFormatter.wrap_for_formatter` MUST be the final structlog processor; omitting it causes `TypeError`/puzzling stdlib errors.
- Render via `ProcessorFormatter(processors=[...])`, never put `JSONRenderer` directly into `structlog.configure` when stdlib integration is active.
- `foreign_pre_chain` decorates records from third-party stdlib loggers (timestamps, level) so they render identically.
- For orjson speed: `JSONRenderer(serializer=orjson.dumps)` paired with `structlog.BytesLoggerFactory()`; keep the stdlib formatter path unless the pipeline is fully structlog-native.
- Configure `logging` levels for third-party packages only; the app's own entries go through structlog.

## 4. zx Ecosystem Integration

[ref: #structlog-zx-ecosystem]

In projects built on the `zx` library ecosystem (namespace package `zx.lib`, e.g. the `kalib` library), structlog MUST be configured exclusively through the ecosystem entry point — never call `structlog.configure` directly:

```python
from zx.lib.structlog import configure

configure()  # production JSON by default
```

- Detection: project source imports `zx.lib` or `kalib`.
- The wrapper owns the whole logging pipeline for zx-based services; verified against `zx/lib/structlog.py`:
  - Signature: `configure(level="info", is_textual=False, descriptor=sys.stdout, processors=DEFAULT_PROCESSORS, ignore_files=None, ignore_modules=None, static_fields=None)`.
  - `is_textual=False` (default, production): orjson-based `JSONRenderer` via `zx.lib.serial.dumps`, appends `dict_tracebacks`. `is_textual=True` (development): `ConsoleRenderer(colors=True)` with `RichTracebackFormatter` (theme from `PYGMENTS_THEME`, default `vim`) plus callsite `FILENAME`/`FUNC_NAME`/`LINENO`.
  - Default processor chain: `merge_contextvars`, `ExtraAdder()`, `PositionalArgumentsFormatter()`, `StackInfoRenderer()`, `TimeStamper(fmt="iso")`, `UnicodeDecoder()`, `add_logger_name`, `add_log_level`; `static_fields` appends a setdefault-processor.
  - It takes over ALL loggers: clears their handlers, attaches one `StreamHandler`, sets the level, `propagate=False`, and replaces `logging.config.dictConfig` with a no-op — reconfiguration after `configure()` is impossible by design.
  - Env-based spam suppression: `LOGGING_IGNORE_FILES` / `LOGGING_IGNORE_MODULES` (glob-style patterns), plus per-call `ignore_files`/`ignore_modules`.
- Everything else in this skill (processors, contextvars, exceptions, testing) applies unchanged below the zx configuration layer; the service calls `configure()` once at startup and `from zx.lib.structlog import get_logger` afterwards.

## 5. Processors Reference

[ref: #structlog-processors]

| Processor | Role |
|---|---|
| `add_log_level` | Sets `level` key from method name (`warn`→`warning`, `exception`→`error`). |
| `stdlib.add_log_level_number` | Adds numeric `level_number`. |
| `stdlib.add_logger_name` | Adds `logger` from the wrapped logger's name. |
| `TimeStamper(fmt=None, utc=True, key="timestamp")` | `fmt=None` → UNIX time; `"iso"` → ISO 8601 with `Z`; else strftime. |
| `MaybeTimeStamper` | Like `TimeStamper`, stamps only if key absent. |
| `StackInfoRenderer()` | `stack_info=True` → adds `stack` with formatted app stack. |
| `format_exc_info` | Moves `exc_info` into a string `exception` key (uses `traceback.print_exception`; handles exception groups natively on Python 3.11+). |
| `dict_tracebacks` | Like `format_exc_info`, but renders structured dicts via `ExceptionDictTransformer` (group-aware: `is_group`/`exceptions`). |
| `ExceptionRenderer(exception_formatter)` | Configurable variant; accepts a `BaseException`, a 3-tuple, or truthy `exc_info`. |
| `ExceptionPrettyPrinter(file=None)` | Prints exception to a file and removes it from the event dict. |
| `JSONRenderer(serializer=json.dumps, **dumps_kw)` | Final renderer; default fallback handles `_ThreadLocalDictWrapper` and the `__structlog__()` protocol, else `repr`. |
| `KeyValueRenderer(sort_keys=False, key_order=None)` | Development `k=v` rendering. |
| `LogfmtRenderer(bool_as_flag=True)` | logfmt output; `ValueError` on keys with non-printable characters. |
| `CallsiteParameterAdder(parameters, additional_ignores=None)` | Adds callsite fields: `pathname`, `filename`, `module`, `qual_module` (26.1.0), `func_name`, `qual_name`, `lineno`, `thread`, `thread_name`, `process`, `process_name`. |
| `EventRenamer(to, replace_by=None)` | Renames the `event` key. |
| `UnicodeEncoder` / `UnicodeDecoder` | Encode/decode str values at the wire edge. |
| `stdlib.ExtraAdder(allow=None)` | Copies non-standard `LogRecord` attributes (`extra=...`) into the event dict. |
| `stdlib.PositionalArgumentsFormatter(remove_positional_args=True)` | Formats `%s` positional args into the event string. |
| `stdlib.filter_by_level` | Raises `DropEvent` below the logger's effective level. |

## 6. Request-Scoped Context with contextvars

[ref: #structlog-contextvars]

Use `structlog.contextvars` for asyncio request/task-scoped fields (request id, user id); logger `bind()` alone does not cross task boundaries.

```python
import uuid

import structlog
from structlog.contextvars import bind_contextvars, clear_contextvars, merge_contextvars

structlog.configure(processors=[merge_contextvars, ...])  # early in the chain

async def handle_request(request_id: uuid.UUID) -> None:
    clear_contextvars()  # start clean; prevents leaks from previous tasks
    bind_contextvars(request_id=str(request_id))
    structlog.get_logger().info("request_started")
```

- Chain position: `merge_contextvars` early; it uses `setdefault` semantics — keys already in the event dict win over contextvars.
- `clear_contextvars()` at every request/task entry; `unbind_contextvars(*keys)` for best-effort removal; `reset_contextvars(**tokens)` restores using tokens returned by `bind_contextvars`.
- `bound_contextvars(**kw)` is a context manager/decorator that binds and restores on exit — the safest option inside frameworks (e.g. FastAPI dependencies).
- `get_contextvars()` returns a copy of bound structlog contextvars; `get_merged_contextvars(bound_logger)` merges them with a logger's bound context.
- Do NOT use the thread-local module (`structlog.threadlocal`) for new code.

## 7. Exceptions

[ref: #structlog-exceptions]

- `log.exception("event")` sets `exc_info=True` by default and logs at error level; pass `exc_info=False` to suppress inside an except block, or `exc_info=(type, value, tb)` explicitly.
- Production JSON chains: keep `format_exc_info` (string `exception` key) or use `dict_tracebacks` for structured, group-aware dicts.
- Exception groups (`ExceptionGroup`, Python 3.11+): `format_exc_info` handles them via stdlib `traceback`; `dict_tracebacks` exposes `is_group`/`exceptions` structure.
- Dev chains with `ConsoleRenderer`: remove `format_exc_info`; with `rich` installed, tracebacks render pretty automatically. In 26.1.0, `colors=False` automatically selects the monochrome rich formatter.
- `ExceptionPrettyPrinter` is for stdout-style debugging only, never for production pipelines.

## 8. Testing

[ref: #structlog-testing]

```python
import structlog
from structlog.testing import capture_logs

def test_logs() -> None:
    with capture_logs() as cap:
        structlog.get_logger().bind(x="y").info("hello")
    assert cap == [{"x": "y", "event": "hello", "log_level": "info"}]
```

- `capture_logs(processors=())` captures event dicts, appending `log_level` (not thread-safe; fine in tests). It temporarily rewrites the live processor list, so bound loggers keep working inside the block.
- `LogCapture` — the underlying processor collecting into `.entries`, raising `DropEvent`; use for a pytest fixture with `structlog.configure(processors=[log_output])`.
- `CapturingLogger` / `CapturingLoggerFactory` — low-level capture of `(method_name, args, kwargs)` calls (`CapturedCall`); best for unit tests of components that receive a logger.
- Do not assert on rendered strings (JSON) in unit tests — assert on captured event dicts.
- Reset configuration between tests when a test calls `structlog.configure`: use `structlog.reset_defaults()` or `capture_logs` which restores on exit.

## 9. Typing

[ref: #structlog-typing]

- Use `structlog.stdlib.get_logger()` (not bare `structlog.get_logger()`) for correct type hints with stdlib integration.
- Annotate module loggers as `structlog.stdlib.BoundLogger`; the protocol surface is `structlog.typing.FilteringBoundLogger` for filtering loggers.
- Useful aliases from `structlog.typing`: `EventDict`, `Processor`, `WrappedLogger`, `ExcInfo`, `BindableLogger`.
- Never import from `structlog.types` — deprecated alias module. (The zx ecosystem wrapper itself still carries this import; the ban governs service code, not the wrapper's internals.)
- Filtering loggers expose `is_enabled_for(level)` / `get_effective_level()` (26.1.0), matching the stdlib `BoundLogger` snake_case aliases.

## 10. Performance

[ref: #structlog-performance]

- `cache_logger_on_first_use=True` in production: logger factory and class assembly run exactly once per proxy.
- `make_filtering_bound_logger(level)` short-circuits below-level calls completely — no context copy, no processors run; level can be `int` or case-insensitive string (`"INFO"`).
- `stdlib.filter_by_level` drops events before rendering when stdlib levels are in charge.
- For high-volume JSON: `JSONRenderer(serializer=orjson.dumps)` + `BytesLoggerFactory()`.
- Keep the processor chain short; `CallsiteParameterAdder` walks frames and costs per event — include only needed parameters.
- `DropEvent` derives from `BaseException`, not `Exception` — never write `except Exception` around a log call expecting to catch it.

## 11. Bound Logger API Quick Reference

[ref: #structlog-bound-logger]

- Levels per logger: `debug/info/warning/error/critical/exception/log(level, ...)` plus async `adebug/ainfo/.../alog` (run in the default executor).
- Aliases: `warn`→`warning` and `fatal`→`critical` exist on both logger flavors (plus async variants); `msg`→`info` exists only on the native filtering logger — `stdlib.BoundLogger` has no `msg`/`amsg`; `err`→`error` does not exist anywhere.
- Event string `%`-interpolation happens only on the native filtering logger path (one mapping arg → `event % mapping`, else `event % args`); stdlib and generic bound loggers pack positional args into `positional_args` — interpolation requires `PositionalArgumentsFormatter` in the chain (omitted from the §3 production chain by design).
- `stdlib.BoundLogger` pass-throughs: `isEnabledFor`, `setLevel`, `addHandler`, `getChild`, `name`, `level`, `handlers`, `propagate`, `disabled` — use these instead of reaching for the wrapped stdlib logger.
- Final processor return contract: `str`/`bytes` → passed as message; `tuple` → `(args, kwargs)`; `dict` → keyword args; anything else → `ValueError`.

## 12. Version Notes and Gotchas (26.1.0)

[ref: #structlog-26-1-gotchas]

- `ProcessorFormatter.wrap_for_formatter` is a **static method on the class**; module-level `structlog.stdlib.wrap_for_formatter` does not exist in 26.1.0 — snippets using it break.
- `ConsoleRenderer(pad_event=...)` is deprecated (use `pad_event_to`); `better-exceptions` support is deprecated with `DeprecationWarning`; `ProcessorFormatter(processor=...)` singular is deprecated since 21.3.0 (use `processors=[...]`).
- `stdlib.AsyncBoundLogger` is deprecated since 23.1.0 — use the async methods on the regular bound logger.
- Python 3.14 quirk: `stdlib.filter_by_level` cannot use `logger.isEnabledFor()` mid-flight; it checks `logger.disabled` and `getEffectiveLevel()` directly.
- 26.1.0 additions: `CallsiteParameter.QUAL_MODULE`, `stdlib.BoundLogger.is_enabled_for()`/`get_effective_level()`, `BytesLogger.name`, `rich_monochrome_traceback`, `RichTracebackFormatter(color_system=None)`.
- `structlog.__version__` resolves lazily via `importlib.metadata` — there is no `__version__` constant in source.

## 13. Source vs Documentation Conflicts

[ref: #structlog-source-vs-docs]

Observed stale documentation patterns; the installed source is authoritative:

- Old snippets call `structlog.stdlib.wrap_for_formatter` — call `structlog.stdlib.ProcessorFormatter.wrap_for_formatter` instead.
- Docs naming `ConsoleRenderer(max_width=...)` or `colorsystem` are stale — 26.1.0 has no such arguments.
- Exception-group support is 25.4.0 (`tracebacks.py`), not 26.1.0; 26.1.0's genuinely new items are listed in §12.
- When unsure about any API, verify against the installed package source or the Dash structlog docset before answering.

## 14. Violation Protocol

[ref: #structlog-violation]

If structlog API usage is written from training-data assumptions without checking this reference or the installed source, halt, discard the offending code, verify the API against §4–§12 or the package source, and redo. Record repeated violations in Serena memory under `bugs/<entity>/structlog_skill_bypass`.

## 15. Recipes and Migration References

[ref: #structlog-recipes-routing]

- `references/recipes.md` — usage recipes: binding and passing loggers, correlation ids, context layering, lazy values, event vocabulary, extra fields, module loggers, exception context, conditional logging, testing patterns, framework middleware, zx ecosystem. Load when the task is "how do I do X with structlog".
- `references/stdlib_migration.md` — idiom-by-idiom migration from stdlib `logging` to structlog (was/now pairs). Load when migrating default-logger code or comparing approaches.
- Route through the lazy-load funnel: `subject` line → `index` cards → bounded section extraction per `frontmatter-protocol` `[ref: #lazy-load-routing]`.
