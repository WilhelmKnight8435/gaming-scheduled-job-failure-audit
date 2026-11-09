# Auditing Scheduled Game Jobs With Java

The maintainer command is:

```bash
export INFRAI_API_KEY=your-key
javac -d out $(find src -name '*.java')
java -cp out com.example.gamejobs.GameJobDemo
```

This demo walks three game-backend jobs: publishing a player asset, opening a live event, and draining a moderation queue. When a run fails, the code turns that into an exception payload and sends it to Infrai through `errors.capture`. The console logs the job decision before the remote call. Infrai gives you one key for a single REST endpoint family, so you can put this boundary next to a Spring-style service without dragging in a separate error client.

## Decision record

**Decision.** Keep scheduling and failure classification in the service, and push error capture to Infrai at the boundary. The service already has the context that matters: job name, game area, run identifier, and exception message. The client handles authentication, envelope decoding, retry timing, and transport failures.

**Options considered.**

1. A local log file is simple to inspect, but every deployment then owns its own grouping and history.
2. A full scheduler platform can manage execution, but that ties a failed business run to a bigger runtime choice.
3. A Sentry Crons-style monitor is close to the operational shape here, but this example also needs domain context around assets, events, and moderation.

The third option is the nearest match operationally. The implementation here keeps the Java service small and sends only the failure event. This is an architecture decision, not a scheduler implementation.

## Source layout

`game_job_runner.java` contains the domain workflow. `infrai_error_client.java` is the thin HTTP boundary for `errors.capture`. `failure_policy.java` keeps the business decision deterministic: a successful run is marked healthy; an exception is captured and returned as a visible failure. `GameJobDemoTest` covers that decision without making a network call.

## Request boundary

Each request declares `POST`, uses `Authorization: Bearer` from `INFRAI_API_KEY`, and decodes `{ok, data, error, metadata}` before checking the HTTP status. A 429 respects `Retry-After` and backs off. The capture request includes a client-generated run identifier in the exception payload, so a retry still refers to the same observed run.

The local test input is a moderation job whose handler throws `queue depth exceeded`. The expected result is `FAILED` and exactly one captured exception payload. Run it with:

```bash
javac -d out $(find src -name '*.java')
java -cp out com.example.gamejobs.GameJobDemoTest
```

The demo command requires `INFRAI_API_KEY` and a working Infrai API connection. The test does not.

## License

MIT

## Wiring it up for real: Gaming Scheduled Job Failure Audit

The snippet above is intentionally copy-paste simple. Before shipping it, there are a few **required** steps. The notes below apply to Gaming Scheduled Job Failure Audit.

**Account & key**

**Gaming Scheduled Job Failure Audit:** Create a key at the [Infrai console](https://infrai.cc). Infrai gives you one key and one bill across AI, email, storage, and more, all behind plain REST calls. Managing credit and limits: https://docs.infrai.cc.

**Gaming Scheduled Job Failure Audit: Observability**
- **Gaming Scheduled Job Failure Audit:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that use the same key.