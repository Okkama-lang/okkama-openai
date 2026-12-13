# openai

A typed client of the [OpenAI Responses API](https://platform.openai.com/docs/api-reference/responses) for Okkama:
whole and streamed responses, function tools and their outputs, token usage, and distinct states for completed,
incomplete and failed responses and for each kind of HTTP failure. Pure Okkama over std's HTTP client and its
server-sent events reader (0.7.5 or later).

```typescript
let openai = OpenAI(key: Environment().text("OPENAI_API_KEY"));
let answer = await openai.response(ResponseRequest(model: "gpt-4.1-mini", input: [InputMessage(speaker: "user", text: "Hi")]));
Stdout().writeln(answer.text());
```

## Installation

```toml
[dependencies]
openai = { path = "../okkama-openai", version = "0.1.0" }
```

with this repository checked out beside your project; `blade sync` installs it into `pkg/openai`.

## Requests

`ResponseRequest(model:, input:, instructions:, tools:, max_output_tokens:, previous_response_id:)`. The input items
are `InputMessage(speaker:, text:)` (`user`, `assistant`, `system` or `developer`) and
`InputFunctionOutput(call_id:, output:)` for a tool's result. A `FunctionTool(name:, description:, parameters:)`
describes a function with its parameters' JSON Schema.

## Responses

`openai.response(request)` answers an `OpenAIResponse`:

- `state()`: `completed`, `incomplete` (`reason()`: `max_output_tokens`, `content_filter`, …), `failed` (`error()` as
  `code: message`) or `running`;
- `text()`: all output text in order;
- `calls()`: the `FunctionCall`s (`call_id()`, `name()`, `arguments()` parsed as JSON);
- `usage()`: `input()`, `output()` and `total()` tokens;
- `id()`, for `previous_response_id`.

A tool round trip: send the request with tools, run each call, and send the outputs back as
`InputFunctionOutput` items with `previous_response_id: answer.id()`.

## Streaming

`openai.stream(request)` answers a `ResponseStream`; `event()` gives the next `StreamEvent` and throws
`ResponseStreamEnded` after the last. An event's `kind()` is `text_delta` and `arguments_delta` (`text()`, `index()`),
`item_done` (`item()`), `completed`, `incomplete` and `failed` (`response()`), `error` (`text()` is the message) or
`other` for every type this package does not read (`type()` names it): new event types never break a stream.
The stream keeps its client and HTTP response, so it stays readable after the `OpenAI` object is gone; `close()`
stops reading and closes the connection. To bound a stream, wrap `event()` in std's `Within` and `close()` on
`TimedOut`.

## Failures

`OpenAIFailure`, each with the response's `x-request-id`:

- `rate_limited(retry_after, request_id)`: HTTP 429, with the seconds of `Retry-After` (0 when absent); back off;
- `unauthorized(request_id)`: HTTP 401;
- `api(status, kind, code, message, request_id)`: any other failed status, with the API's error type, code and message;
- `malformed(reason)`: an answer that is not what the API documents.

The key goes only in the `Authorization` header, never in a failure.

## Quickstart

`examples/quickstart.ok` streams the answer to a prompt and prints the tokens used:

```sh
OPENAI_API_KEY=sk-… blade run -- "Say hello in five words."
```

`OPENAI_MODEL` picks the model and `OPENAI_BASE_URL` another endpoint; the tests use the latter against the fake.

## Tests

```sh
scripts/okkama-tests.sh
```

A clean Blade project with a copy of this repository: the quickstart against the fake Responses API of
`tests/fake.ok` (served by `tools/fake_server.ok` on 127.0.0.1), output compared, then the suites: whole responses,
rate limits, a wrong key and API errors, a stream cut through lines and fields with unknown event types, an error
inside a stream, and a stalled stream cancelled by a deadline. No real key and no network beyond 127.0.0.1.

A live smoke is opt in: run the quickstart with a key of a test project, never a production one.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this package by you,
as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
