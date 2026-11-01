---
subject: "Practical structlog usage recipes for Python services; `bind` and pass loggers through call layers, correlation tracing identifiers across async tasks, layered context ownership, lazy expensive values, stable event vocabulary, extra record fields, module logger identity, exception context, conditional level filtering, pytest capture fixtures, ASGI middleware integration, `zx.lib.structlog` configure entry point."
index:
  - anchor: recipes-bind-pass-down
    what: "Composition-root `bind` plus passing the bound logger as an explicit parameter, so one operation carries its context through every layer without per-call rebinding."
    problem: "Service layer functions instantiate loggers and rebind identical identifiers inside every call, so call sites drift apart and repeated bindings obscure which context is authoritative; churn, constructor noise, implicit globals, scattered ownership, plumbing duplication, review fatigue, wiring sprawl, hidden coupling."
    use_when: "One operation spans multiple functions or modules; context is known at operation start; the codebase already passes dependencies explicitly through constructors or handlers."
    avoid_when: "Single-function scripts where one module-level logger suffices; frameworks inject a fresh logger per request and own rebinding themselves."
    expected: "One binding per operation; every event in the operation carries identical context without repeated bind calls at inner call sites."
  - anchor: recipes-correlation-ids
    what: "`bound_contextvars` in request middleware merges tracing identifiers into every event via `merge_contextvars`, replacing manual identifier threading through inner layers."
    problem: "Handlers receive request or tracing identifiers but inner functions lack access, so engineers repeat identifier arguments through every layer or lose correlation entirely; token drilling, argument plumbing, broken causality, scattered metadata, span discontinuity, observability blindness."
    use_when: "An asyncio or ASGI server handles concurrent requests; the correlation id is known at request entry; events must join across layers without changing inner signatures."
    avoid_when: "Single-threaded batch tools with one global flow; an explicit context object already travels through every call."
    expected: "Every event emitted during the request carries the same correlation fields without an explicit bind at each log call."
  - anchor: recipes-context-layers
    what: "Layered context ownership: static module fields bound at import, operation fields via `bind`, request fields via contextvars, each key owned by exactly one layer."
    problem: "One key bound at module scope and again per request, so layers overwrite each other and events show inconsistent values depending on emission point; dual assignment, collisions, clobbering, value flip-flop, ownership ambiguity, shadowing, precedence fights, nondeterministic output."
    use_when: "Several binding scopes coexist in one process; each contextual fact has one natural owner layer; services mix component metadata with request metadata."
    avoid_when: "Only one binding scope exists; ad-hoc scripts without a request lifecycle."
    expected: "Each key appears once with a single authoritative value regardless of where the event is emitted."
  - anchor: recipes-lazy-values
    what: "`is_enabled_for` guards and filtering bound loggers keep expensive values unevaluated until an enabled level actually consumes them."
    problem: "Debug-only values cost database calls or serialization at every log site, so info-level production traffic pays for data nobody reads; eager evaluation, wasted serialization, per-event computation, debug cost on hot path, silent overhead, resource burn."
    use_when: "Computed values feed only debug or trace entries; construction cost dominates the log call; level filtering governs the output."
    avoid_when: "Values are cheap attribute reads; the entry always runs at the effective level."
    expected: "Below-level entries never trigger value computation or serialization."
  - anchor: recipes-event-vocabulary
    what: "Stable lowercase event names with keyword-value pairs, optionally renamed via `EventRenamer`, replacing interpolated sentences as the event payload."
    problem: "Log events are free-form interpolated sentences, so aggregators cannot group identical events and alerts depend on fragile substring matching; telemetry collapse, dashboard rot, query brittleness, alert flakiness, cardinality explosion, search noise, panel breakage."
    use_when: "Logs feed aggregation or alerting; event names must stay stable across code changes; exact-match searchability matters."
    avoid_when: "One-off local debugging output never leaving the developer machine."
    expected: "Identical occurrences group under one event name and queries match exactly regardless of field values."
  - anchor: recipes-extra-fields
    what: "Keyword arguments on the log call as structured fields, with `ExtraAdder` importing foreign stdlib extras into structlog events."
    problem: "Codebases migrating from stdlib logging expect custom record fields through extra dictionaries, so events lose data or duplicate it through manual merging after switching libraries; attribute evaporation, ad-hoc patching, key collision, silent vanishing, splice conflicts, sink blindness."
    use_when: "Custom fields accompany an event; third-party stdlib records carry extras; the JSON sink must show every field."
    avoid_when: "No custom fields exist in the logged surface; plain messages suffice for the consumer."
    expected: "Every custom field lands in the rendered event exactly once, visible in JSON output."
  - anchor: recipes-module-loggers
    what: "`structlog.stdlib.get_logger` with `add_logger_name` or `CallsiteParameterAdder` fields such as `QUAL_MODULE` recovering emitter identity without per-module ceremony."
    problem: "Emitted entries lose emitter identity once code moves off stdlib loggers, so operators cannot tell which module produced each line in aggregated output; anonymous events, attribution gap, blind aggregation, module filtering, origin tracing."
    use_when: "Multiple modules log into one stream; aggregated output must be filterable by emitter; stdlib naming conventions stay meaningful."
    avoid_when: "A single-module process where emitter identity is obvious."
    expected: "Each event carries an emitter field usable as an exact filter in aggregated logs."
  - anchor: recipes-exceptions-context
    what: "`exception` calls inside except blocks with contextual keyword pairs, relying on the default `exc_info` instead of capturing tracebacks by hand."
    problem: "Except blocks log bare messages or manually format tracebacks, so failures lose exception details or duplicate them across nested handlers; report noise, duplicated exc_info, stack loss, handler nesting, silent drops, root-cause burial, forensic gaps."
    use_when: "An except block reports a failure; surrounding context explains the failure; structured JSON is the sink."
    avoid_when: "Development console rendering owns traceback display through rich."
    expected: "Failure events contain the traceback and the explaining context under one searchable event."
  - anchor: recipes-conditional-logging
    what: "`filter_by_level` processor plus `is_enabled_for` guards around expensive diagnostic blocks, dropping disabled entries before any rendering cost."
    problem: "Verbose diagnostic blocks run even when their level is disabled, so production pays computation and serialization for entries that are thrown away; discarded entries, wasted computation, disabled-level overhead, hot-path drag, silent cost."
    use_when: "Diagnostic entries dominate volume; computation precedes the log call; stdlib levels govern output."
    avoid_when: "A filtering bound logger already short-circuits the level; entries are trivially cheap."
    expected: "Disabled-level diagnostics cost nothing beyond the level check."
  - anchor: recipes-testing-patterns
    what: "pytest fixtures wrapping `capture_logs` or `LogCapture`, asserting on captured event dicts instead of rendered strings."
    problem: "Tests assert on captured text or reconfigure logging inside every test, so assertions break on formatting changes and configuration leaks between tests; brittle assertions, formatter coupling, false failures, suite rot, order dependence, isolation breakdown, flakiness."
    use_when: "Behavioral tests verify emitted events; pytest is the runner; several tests share capture setup."
    avoid_when: "Only the rendering layer itself is under test; integration tests consume real log output."
    expected: "Event assertions survive renderer changes and each test sees an isolated configuration."
  - anchor: recipes-framework-middleware
    what: "ASGI middleware clearing contextvars at request start and binding request fields through `bound_contextvars`, restoring the previous context automatically on exit."
    problem: "Concurrent tasks share one process in long-running asyncio servers, so contextvars leak between requests and correlation data attaches to unrelated events; cross-request leakage, task interleaving, polluted context, wrong correlation, identifier bleed, event contamination."
    use_when: "An asyncio framework serves concurrent requests; request metadata must appear in all its events; middleware hooks exist at request boundaries."
    avoid_when: "One request per process; the framework already owns structured request logging."
    expected: "Each request emits events carrying only its own context, restored cleanly after completion."
  - anchor: recipes-zx-ecosystem
    what: "`zx.lib.structlog.configure` as the single configuration entry point in zx ecosystem services, wrapping the whole pipeline with ecosystem defaults and takeover."
    problem: "zx ecosystem services hand-configure structlog, so their log shape diverges from ecosystem defaults and centralized handler takeover stays bypassed; aggregation mismatch, duplicate bootstrapping, pipeline fork, startup divergence, drifted schema, siloed tuning, ops friction."
    use_when: "The project depends on zx ecosystem packages such as kalib; logging must match ecosystem-wide aggregation; service startup owns global configuration."
    avoid_when: "Plain structlog projects without zx dependencies; libraries that must not touch global logging state."
    expected: "All loggers emit through the ecosystem pipeline with identical field shape and suppressed reconfiguration."
---

# Reference: structlog Usage Recipes

Recipe-per-pattern HOW collection; selection criteria live in the frontmatter cards, bodies carry only the recipe.

## Bind Once and Pass Down

[ref: #recipes-bind-pass-down]

Bind at the operation boundary and pass the logger down; inner functions never rebind what is already bound:

```python
import structlog

def handle_order(order_id: str, logger: structlog.stdlib.BoundLogger) -> None:
    log = logger.bind(order_id=order_id)
    log.info("order_received")
    charge_order(log)  # charge_order logs with order_id already attached

def charge_order(log: structlog.stdlib.BoundLogger) -> None:
    log.info("order_charged")  # no bind here
```

- The bound logger is an explicit parameter like any dependency; it replaces implicit global state.
- Rebinding the same keys inside inner functions is parallel bookkeeping: one context, updated once.

## Correlation and Tracing Identifiers

[ref: #recipes-correlation-ids]

Inject the correlation id once per request in middleware; `merge_contextvars` attaches it to every event automatically:

```python
import uuid

from structlog.contextvars import bound_contextvars

async def middleware(request, call_next):
    request_id = str(uuid.uuid4())
    with bound_contextvars(request_id=request_id, path=request.url.path):
        return await call_next(request)
```

- `bound_contextvars` restores the previous context on exit, so concurrent tasks never see each other's identifiers.
- Manual binding of the same key at a second layer duplicates context ownership; keep one layer per key.

## Layered Context Ownership

[ref: #recipes-context-layers]

Assign each contextual fact to exactly one layer:

```python
import structlog

# layer 1: module import — static component identity
logger = structlog.get_logger(component="billing")

# layer 2: operation start — operation facts
log = logger.bind(order_id=order_id)

# layer 3: contextvars — request facts, bound by middleware
```

- Module-level `get_logger(**kw)` binds once at import; operation-level `bind` covers the operation; request facts live in contextvars.
- If a key must change mid-operation, rebind on a fresh logger variable instead of mutating shared state.

## Lazy and Expensive Values

[ref: #recipes-lazy-values]

Guard expensive computation with an explicit level check, or let a filtering bound logger skip it entirely:

```python
import logging

import structlog

logger = structlog.get_logger()

if logger.is_enabled_for(logging.DEBUG):
    logger.debug("cache_dump", snapshot=expensive_snapshot())
```

- `make_filtering_bound_logger("INFO")` short-circuits below-level calls before any processor runs — no context copy, no evaluation.
- An f-string in the event argument always evaluates, even when the entry is dropped.

## Stable Event Vocabulary

[ref: #recipes-event-vocabulary]

Use a stable lowercase event name plus keyword pairs; rename for the sink only when required:

```python
log.info("user_registered", user_id=user.id, plan=user.plan)
```

```python
import structlog

# rename 'event' to 'message' for a sink that expects it
structlog.processors.EventRenamer(to="message")
```

- One name per real-world occurrence: `user_registered`, never an interpolated sentence.
- Aggregations, alerts, and dashboards key on the event name; wording changes then stop breaking queries.

## Extra and Custom Fields

[ref: #recipes-extra-fields]

Pass custom fields as keyword arguments on the log call; pull foreign stdlib extras in with `ExtraAdder`:

```python
log.info("payment_settled", amount=amount, currency="EUR")
```

```python
import structlog

# foreign stdlib records keep their extra={...} fields in structlog events
structlog.stdlib.ExtraAdder()
```

- Keyword pairs land as top-level JSON keys in the rendered event.
- `ExtraAdder()` copies non-standard `LogRecord` attributes (or only an `allow` list) into the event dict.

## Module Logger Identity

[ref: #recipes-module-loggers]

Keep emitter identity through callsite parameters instead of per-module logger ceremony:

```python
import structlog

structlog.configure(
    processors=[
        structlog.stdlib.add_logger_name,
        structlog.processors.CallsiteParameterAdder(
            parameters=[structlog.processors.CallsiteParameter.QUAL_MODULE],
        ),
    ],
)
```

- `structlog.stdlib.get_logger(__name__)` keeps the stdlib habit and feeds `add_logger_name`; `QUAL_MODULE` (26.1.0) recovers the qualified module automatically even without naming.
- Use `CallsiteParameter.FILENAME` and `LINENO` in development chains where precision matters more than per-event cost.

## Exception Context

[ref: #recipes-exceptions-context]

Log failures inside the except block with context as keyword pairs; `exc_info` defaults to true on `exception`:

```python
try:
    settle(payment)
except SettlementError:
    log.exception("payment_settlement_failed", payment_id=payment.id)
```

- Pass `exc_info=False` inside an except block when the traceback is noise, or `exc_info=(type, value, tb)` to attach a different exception.
- Setting `exc_info=True` manually on an `exception` call is duplication — it is already the default.

## Conditional and Expensive Logging

[ref: #recipes-conditional-logging]

Drop disabled entries before rendering with `filter_by_level`, and guard multi-line diagnostic blocks:

```python
import structlog

structlog.configure(processors=[structlog.stdlib.filter_by_level, ...])
```

```python
if log.is_enabled_for(logging.DEBUG):
    for shard in shards:
        log.debug("shard_state", shard=shard.id, state=shard.state)
```

- `filter_by_level` raises `DropEvent` below the logger's effective level; on Python 3.14 it checks `logger.disabled` and `getEffectiveLevel()` directly.
- `DropEvent` derives from `BaseException` — `except Exception` never catches a dropped entry.

## Testing Patterns

[ref: #recipes-testing-patterns]

Capture event dicts through a fixture and assert on fields, not strings:

```python
import pytest
import structlog
from structlog.testing import capture_logs

@pytest.fixture(name="log_output")
def fixture_log_output():
    with capture_logs() as cap:
        yield cap

def test_emits_event(log_output):
    do_something()
    assert {"event": "something_done", "log_level": "info"} in log_output
```

- `capture_logs` restores the previous configuration on exit, keeping tests isolated.
- Use `LogCapture` directly when a custom processor chain is needed inside the capture.

## Framework Middleware Integration

[ref: #recipes-framework-middleware]

Clear context at request entry, bind request facts for the duration, restore on exit:

```python
import uuid

from structlog.contextvars import bound_contextvars, clear_contextvars

async def request_middleware(request, call_next):
    clear_contextvars()
    with bound_contextvars(
        request_id=str(uuid.uuid4()),
        method=request.method,
        path=request.url.path,
    ):
        response = await call_next(request)
    return response
```

- `clear_contextvars()` at entry prevents leakage from previous requests in pooled tasks.
- The decorator form `@bound_contextvars(**kw)` works the same for non-ASGI entry points.

## zx Ecosystem Configuration

[ref: #recipes-zx-ecosystem]

In zx ecosystem services, one startup call owns everything; no further logging configuration is possible afterwards:

```python
from zx.lib.structlog import configure, get_logger

configure(level="info")                     # production JSON
configure(level="debug", is_textual=True)   # development console

log = get_logger()
log.info("service_started")
```

- `is_textual=True` switches to the colored console renderer with rich tracebacks; the default renders orjson JSON with `dict_tracebacks`.
- `static_fields={"service": "billing"}` appends fields with setdefault semantics; `ignore_files` and `ignore_modules` suppress noisy sources (env: `LOGGING_IGNORE_FILES`, `LOGGING_IGNORE_MODULES`).
- Never combine with direct `structlog.configure` or `logging.config.dictConfig` — the wrapper no-ops the latter by design.
