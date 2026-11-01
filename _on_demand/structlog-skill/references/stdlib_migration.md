---
subject: "Migration idioms from default Python stdlib logging to structlog for application code; `getLogger` module acquisition, percent formatting, extra dictionaries, LoggerAdapter context injection, basicConfig and dictConfig setup, assertLogs testing, exception method, f-string message concatenation, equivalent structlog calls, processor chain, bound context, captured event dicts."
index:
  - anchor: stdlib-migration-get-logger
    what: "`structlog.stdlib.get_logger()` replacing `logging.getLogger(__name__)`, with callsite processors recovering emitter identity that stdlib took from logger names."
    problem: "Codebases migrating from stdlib loggers expect per-module logger acquisition, so direct structlog adoption loses emitter naming conventions and aggregated output lacks module attribution; factory sprawl, handle decay, anonymous stream entries, filtering impossibility, origin blindness, operator confusion, dashboard noise."
    use_when: "Migration starts at logger acquisition sites; emitter identity must survive in aggregated JSON; stdlib naming stays meaningful for operators."
    avoid_when: "Greenfield structlog design without stdlib heritage; emitter identity carries no value for log consumers."
    expected: "Every migrated call site obtains a typed logger and events keep a module field."
  - anchor: stdlib-migration-percent-format
    what: "Keyword-value pairs on the log call instead of positional percent arguments, with `PositionalArgumentsFormatter` bridging legacy shapes during transition."
    problem: "Legacy call sites pass positional percent arguments that structlog treats as separate payload, so migrated code misformats events or drops values silently; string bloat, interpolation drift, field confusion, silent truncation, upgrade friction, rendering surprises, schema breakage."
    use_when: "Call sites rely on `%s` interpolation; gradual migration keeps legacy shapes alive; foreign stdlib records carry positional args."
    avoid_when: "New code writes keyword pairs exclusively; no legacy shapes remain in the migrated surface."
    expected: "Legacy sites keep working during migration while new sites emit structured fields."
  - anchor: stdlib-migration-extra
    what: "Keyword arguments or bound context replacing `extra` dictionaries, with `ExtraAdder` importing foreign stdlib extras into structlog events."
    problem: "Migration from stdlib extra dictionaries leaves engineers stuffing fields through unsupported paths, so custom data vanishes from rendered events or collides with existing keys; attribute evaporation, sink blindness, schema collisions, dropped payloads, integration gaps, merge friction."
    use_when: "Custom record fields migrate to structlog; third-party stdlib records carry extras; the JSON sink must show every field."
    avoid_when: "No custom fields exist in the migrated surface."
    expected: "Former extra fields appear as top-level event keys in rendered output."
  - anchor: stdlib-migration-adapter
    what: "`bind` and contextvars replacing `LoggerAdapter` context injection, eliminating wrapper classes entirely."
    problem: "LoggerAdapter subclasses carry context by wrapping loggers, so migration multiplies wrapper classes that bound context makes unnecessary; subclass proliferation, boilerplate inheritance, hidden coupling, indirection fatigue, ceremony overhead, maintenance drag, test friction, onboarding cost."
    use_when: "Adapters inject request or component context; context varies per operation; wrapper classes exist across the codebase."
    avoid_when: "Context is truly static and global; adapters do more than field injection."
    expected: "Adapter classes disappear and context travels through bound loggers or contextvars."
  - anchor: stdlib-migration-basicconfig
    what: "`structlog.configure` with `ProcessorFormatter` replacing `basicConfig` and dictConfig rendering, aligning both pipelines around one formatter."
    problem: "Setups tuned around stdlib formatters hit rendering mismatches after migration, so both pipelines must be re-aligned around one formatter to keep output uniform; dual sink chaos, divergent schemas, operator confusion, aggregation breakage, config sprawl."
    use_when: "Migration reaches configuration code; stdlib handlers must keep serving third-party records; JSON output is the target."
    avoid_when: "Only structlog-native output matters with no foreign records in the process."
    expected: "One formatter path renders both structlog events and foreign records identically."
  - anchor: stdlib-migration-assertlogs
    what: "`capture_logs` or `LogCapture` fixtures replacing `assertLogs`, asserting on captured event dicts directly."
    problem: "Tests built on assertLogs depend on stdlib capture that structlog pipelines bypass, so log assertions silently stop seeing application events; assertion blindness, suite greenfall, verification decay, coverage illusion, regression latency, trust erosion, debug nightmare."
    use_when: "Existing tests assert emitted log records; the suite runs on pytest; event content matters more than rendering."
    avoid_when: "Only stdlib-foreign records are asserted; no behavioral log assertions exist."
    expected: "Log assertions observe application events again through captured dicts."
  - anchor: stdlib-migration-exception
    what: "The same `exception` call migrating intact, with `exc_info` semantics preserved and context added as keyword pairs."
    problem: "Migration rewrites except-block logging, so traceback capture gets lost or doubled when both call and block set exc_info; stack loss, failure forensics, incident blindness, duplicate payload, oncall confusion, root-cause hunting, triage slowdown."
    use_when: "An except block migrates to structlog; traceback capture must survive; surrounding context should accompany failures."
    avoid_when: "Development console rendering owns traceback display through rich."
    expected: "Failure events keep tracebacks exactly once plus migrated context fields."
  - anchor: stdlib-migration-fstring
    what: "Stable event names with keyword pairs replacing f-string concatenation, keeping values as searchable fields instead of baked-in text."
    problem: "Messages built by f-string concatenation bake data into text, so fields become unqueryable and identical events fail to group in aggregation; search impossibility, dashboard blindness, alert brittleness, cardinality explosion, forensic pain, log storms, query friction, value burial."
    use_when: "Messages embed variable values; aggregation or alerting consumes the logs; event identity should outlive wording."
    avoid_when: "Output never leaves the developer console."
    expected: "Values become fields and identical occurrences share one event name."
---

# Reference: From stdlib Logging to structlog

Was/Now pairs per idiom; each section states the stdlib habit and its structlog replacement.

## Module Logger Acquisition

[ref: #stdlib-migration-get-logger]

Was:

```python
import logging

logger = logging.getLogger(__name__)
logger.info("order received")
```

Now:

```python
import structlog

logger = structlog.stdlib.get_logger(__name__)

logger.info("order_received", order_id=order_id)
```

Why: `structlog.stdlib.get_logger()` returns a fully typed bound logger; emitter identity comes from `add_logger_name` or `CallsiteParameterAdder` in the processor chain. Pass `__name__` like with stdlib — without a name, `add_logger_name` yields `root` for every module.

## Percent-Style Formatting

[ref: #stdlib-migration-percent-format]

Was:

```python
logger.info("order %s received for %s", order_id, user_id)
```

Now:

```python
logger.info("order_received", order_id=order_id, user_id=user_id)
```

Why: keyword pairs become queryable fields. During gradual migration, `structlog.stdlib.PositionalArgumentsFormatter()` keeps legacy percent call sites rendering correctly inside a structlog chain.

## Extra Dictionaries

[ref: #stdlib-migration-extra]

Was:

```python
logger.info("payment settled", extra={"amount": amount, "currency": "EUR"})
```

Now:

```python
logger.info("payment_settled", amount=amount, currency="EUR")
```

Why: keyword arguments land as top-level event keys in JSON output. For records still emitted by third-party stdlib loggers, `structlog.stdlib.ExtraAdder()` copies their `extra` attributes into the event dict.

## LoggerAdapter for Context

[ref: #stdlib-migration-adapter]

Was:

```python
class RequestAdapter(logging.LoggerAdapter):
    def process(self, msg, kwargs):
        kwargs["extra"] = {"request_id": self.extra["request_id"]}
        return msg, kwargs

log = RequestAdapter(logger, {"request_id": request_id})
```

Now:

```python
log = logger.bind(request_id=request_id)
```

For request-scoped context crossing async boundaries:

```python
from structlog.contextvars import bound_contextvars

with bound_contextvars(request_id=request_id):
    ...
```

Why: `bind` carries context immutably without wrapper classes; contextvars carry it across tasks where adapters never could.

## basicConfig and dictConfig

[ref: #stdlib-migration-basicconfig]

Was:

```python
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(name)s %(levelname)s %(message)s")
```

Now:

```python
import logging.config

import structlog

shared = [
    structlog.stdlib.add_log_level,
    structlog.processors.TimeStamper(fmt="iso", utc=True),
    structlog.processors.format_exc_info,
    structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
]
structlog.configure(processors=shared, logger_factory=structlog.stdlib.LoggerFactory(), cache_logger_on_first_use=True)
logging.config.dictConfig({
    "version": 1,
    "formatters": {"json": {"()": structlog.stdlib.ProcessorFormatter, "processors": [structlog.processors.JSONRenderer()]}},
    "handlers": {"default": {"class": "logging.StreamHandler", "formatter": "json"}},
    "loggers": {"": {"handlers": ["default"], "level": "INFO"}},
})
```

Why: rendering moves into `ProcessorFormatter`, so structlog events and foreign stdlib records share one JSON pipeline; the SKILL.md production section carries the full recipe.

## assertLogs in Tests

[ref: #stdlib-migration-assertlogs]

Was:

```python
with self.assertLogs("myapp", level="INFO") as cm:
    do_something()
assert "something done" in cm.output[0]
```

Now:

```python
from structlog.testing import capture_logs

with capture_logs() as cap:
    do_something()
assert {"event": "something_done", "log_level": "info"} in cap
```

Why: `capture_logs` sees structlog event dicts directly, so assertions check fields instead of rendered text and survive formatter changes.

## Exception Logging

[ref: #stdlib-migration-exception]

Was:

```python
try:
    settle(payment)
except SettlementError:
    logger.exception("settlement failed for %s", payment.id)
```

Now:

```python
try:
    settle(payment)
except SettlementError:
    logger.exception("payment_settlement_failed", payment_id=payment.id)
```

Why: the call shape survives migration; `exception` already sets `exc_info`, and keyword pairs attach context. `format_exc_info` or `dict_tracebacks` in the chain renders the traceback for JSON sinks.

## f-String Message Building

[ref: #stdlib-migration-fstring]

Was:

```python
logger.info(f"User {user.id} registered with plan {user.plan}")
```

Now:

```python
logger.info("user_registered", user_id=user.id, plan=user.plan)
```

Why: values become searchable fields and the event name stays stable for aggregation; the f-string version bakes data into text and breaks grouping.
