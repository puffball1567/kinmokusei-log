# kinmokusei-log

## Compiler compatibility

Requires Kinmokusei v0.4.7 or newer. CI tests v0.4.7, v0.4.12, and v0.4.15.

Text parameters, results, and collections use `bstring` to preserve the previous
byte-oriented behavior of Go strings. Scalar verified `string` arguments can still widen to
`bstring`; collections must be declared as `bstring[]` or copied explicitly.
Use checked `string(raw)` conversion when your application needs verified UTF-8.

`kinmokusei-log` is a structured logging library written for Kinmokusei. It
provides typed fields, text and JSON output, level filtering, persistent
context, explicit write errors, and concurrency-safe records without external
runtime dependencies.

## Requirements

- Kinmokusei v0.4.7 or later
- Go 1.23 or later

## Features

- Debug, info, warning, and error levels
- Minimum-level filtering before encoding or writing
- Human-readable text and machine-readable JSON output
- Text, integer, 64-bit integer, floating-point, boolean, and error fields
- Duration, UTC timestamp, and always-redacted secret convenience fields
- Nested structured groups
- Persistent fields through independent child loggers
- Optional UTC timestamps in RFC3339Nano format
- Complete-record locking for safe concurrent writes
- Writer, short-write, and JSON encoding errors returned as `Result<void>`
- Nil and typed-nil writers rejected at construction
- Portable field-name validation and duplicate-key rejection
- No implicit process exit for error-level logs

JSON records keep user fields under a `fields` object. This prevents a caller
field named `message`, `level`, or `time` from replacing record metadata.

Field names use `[A-Za-z_][A-Za-z0-9_.-]*`. A record returns an error before
writing when a field name is invalid or when persistent and record fields
contain the same name. Groups enforce the same rules for their children.
Filtered records intentionally skip validation, encoding, locking, and writer
access entirely.

## Installation

```sh
keika deps add github.com/puffball1567/kinmokusei-log@v0.2.2
```

```ts
import { Boolean, Level, Options, Text, json } from "kinmokusei-log";
```

## Example

```ts
import { Boolean, Integer, Level, Options, Secret, Text, json } from "kinmokusei-log";
import go fmt from "fmt";
import go os from "os";

function main(): void {
  const [logger, loggerError] = json(os.Stdout, Options {
    minimumLevel: Level.Info,
    includeTime: true,
  });
  if (loggerError !== nil) {
    fmt.Println("error:", loggerError.Error());
    return;
  }

  const [service, contextError] = logger.withFields([Text("service", "worker")]);
  if (contextError !== nil) {
    fmt.Println("error:", contextError.Error());
    return;
  }
  const [writeError] = service.info("job completed", [
    Integer("job_id", 42),
    Boolean("cached", false),
    Secret("api_token", "never emitted"),
  ]);
  if (writeError !== nil) {
    fmt.Println("error:", writeError.Error());
  }
}
```

The output is one JSON object per line:

```json
{"time":"2026-09-20T04:30:00Z","level":"INFO","message":"job completed","fields":{"service":"worker","job_id":42,"cached":false,"api_token":"[REDACTED]"}}
```

## Field groups

`Group` validates and snapshots its children when it is created. It returns a
`Result<Field>` because JSON cannot represent non-finite floating-point values.

```ts
const request = Group("request", [
  Text("method", "GET"),
  Integer("status", 200),
])?;

logger.info("request completed", [request])?;
```

Groups are nested JSON objects. In text output they use a compact
`request={method="GET" status=200}` representation.

## Logger behavior

- `enabled(level)` reports whether a record would pass the minimum level.
- `log(level, message, fields)` handles a dynamic level.
- `debug`, `info`, `warn`, and `error` are convenience methods.
- `withFields(fields)` validates all persistent fields immediately and returns
  an independent child logger as `Result<Logger>`. It shares the writer lock
  while keeping the parent context unchanged.
- `Duration` uses Go's canonical duration representation, `Timestamp`
  normalizes to UTC RFC3339Nano, and `Secret` discards its input immediately
  and stores only `[REDACTED]`.
- Filtered records are not encoded and do not touch the writer.
- Every emitted record is assembled before the lock is taken and written with
  one writer call. Multiple related loggers can therefore safely share output.
- Error-level logging does not terminate the process. Application lifecycle
  decisions stay with the application.

`stderr` returns a non-null logger. If the process's standard-error writer has
been removed, it throws an `Exception` instead of returning a failed result's
nil payload. Use `text` or `json` for a caller-provided writer and explicit
`Result<Logger>` error handling.

## Development

Run source checks, static analysis, the complete
level/field/group/writer/concurrency matrix, 100% source-mapped library statement
coverage, the race detector, four fuzz targets, both examples, and an
independent short-import consumer:

```sh
KEIKA=keika sh scripts/test.sh
```

The coverage gate requires every source-mapped library statement to execute.
Compiler runtime helpers and injected non-null panic paths are excluded; the
actual generated Go, including those checks, is used by all tests.

Generated Go is test output and is not maintained as source.

## License

Apache-2.0

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development, pull request,
release, and hotfix rules.
