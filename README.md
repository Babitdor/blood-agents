<p align="center">
  <img src="icon.svg" alt="Blood agent icon" width="128" height="128">
</p>

# blood_agents

Provider-agnostic LLM agent SDK for [Blood](https://github.com/anomalyco/blood). One set of core types, six wire adapters, and a small tool-calling agent loop that runs on any supported provider.

## What is included

- **Core types** (`types.blood`): `Message`, `ToolCall` (including Gemini `thoughtSignature`), `Tool`, `ToolOutcome`, `Usage` (input, output, cache read/write, and reasoning tokens), `Completion`, `CompletionRequest`, `AgentError`, `StreamEvent`.
- **Provider registry** (`providers.blood`): 24 providers over 6 wire protocols, with defaults, environment-variable lookup, timeout configuration, and validation.
- **Wire adapters**: OpenAI-compatible chat completions (including Azure OpenAI), Anthropic Messages, Gemini generateContent, Ollama chat, Cohere v2 chat, and Bedrock Converse with AWS SigV4 signing (double-encoded canonical URI) and binary event-stream decoding with CRC and bounds checks.
- **Transport** (`transport.blood`): sends requests through the `http` package's `http.Client` service with a configurable timeout, bounded retries for transient network failures and retryable HTTP statuses (`408`/`425`/`429`/5xx including nonstandard 5xx such as 529), and `Retry-After` delta-seconds or HTTP-date support; non-2xx responses become `AgentError.Http` with the response body.
- **Agent loop** (`agent.blood`): runs model turns, executes tools, feeds results back, accumulates token usage, enforces `max_turns`, supports continuing a conversation with `run_messages`, and returns partial transcripts/usage through `AgentOutcome`.

## Providers and protocols

| Protocol | Providers |
|---|---|
| `OpenAiChat` | OpenAI, Azure OpenAI, Groq, Mistral, DeepSeek, OpenRouter, Together, Fireworks, Perplexity, xAI, Hugging Face, Cerebras, SambaNova, Nebius, Moonshot, Zhipu, Qwen, LM Studio, vLLM |
| `AnthropicMessages` | Anthropic |
| `GeminiGenerate` | Gemini |
| `OllamaChat` | Ollama |
| `CohereChat` | Cohere |
| `BedrockConverse` | Bedrock |

### Environment variables

`ProviderConfig.from_env(kind)` reads:

- API key from `api_key_env(kind)` (for example `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `COHERE_API_KEY`; Gemini also falls back to `GOOGLE_API_KEY`).
- Base URL from `base_url_env(kind)` (for example `OPENAI_BASE_URL`, `OLLAMA_HOST`, `AZURE_OPENAI_ENDPOINT`, `BEDROCK_BASE_URL`).
- Azure OpenAI: `AZURE_OPENAI_ENDPOINT` is required; `AZURE_OPENAI_API_VERSION` defaults to `2024-10-21`.
- Bedrock: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, optional `AWS_SESSION_TOKEN`, and `AWS_REGION` / `AWS_DEFAULT_REGION` (default `us-east-1`). The regional endpoint is derived when no base URL is set.
- Ollama: a host without a scheme is normalized to `http://...`. Ollama, LM Studio, and vLLM do not require an API key.

## Quick start

Inside a package that depends on `blood_agents`:

```blood
let cfg = blood_agents.ProviderConfig.new(blood_agents.ProviderKind.OpenAi)
    .with_api_key("sk-...")

let req = blood_agents.CompletionRequest {
    model: "gpt-4o-mini",
    messages: [blood_agents.Message.user("Say hello in five words.")],
}

provide { http.Client } {
    let res = blood_agents.complete(cfg, req)?
    dbg(res.text)
}
```

### Streaming

`complete_stream(cfg, req)` returns `Vec<StreamEvent>` with `.TextDelta`, `.ToolCallDelta` (including optional `signature` for Gemini thought signatures), and a final `.Done` event. Bedrock streams use the binary AWS event-stream format; the other protocols decode SSE or NDJSON text. Stream decoders surface provider error frames and reject truncated streams that end without the protocol's terminal marker (`finish_reason`, `message_stop`, `done: true`, `messageStop`, or `message-end`).

```blood
let events = blood_agents.complete_stream(cfg, req)?
for ev in events {
    match ev {
        .TextDelta { text } => print(text),
        .Done { finish_reason, usage } => print(usage.total()),
        _ => {}
    }
}
```

## Agents and tools

```blood
fn lookup(args: str) -> blood_agents.ToolOutcome {
    blood_agents.ToolOutcome.ok("result for " + args)
}

let agent = blood_agents.Agent.new(cfg, "gpt-4o-mini")
    .with_system_prompt("Use tools when needed.")
    .with_tools([blood_agents.Tool.new("lookup", "Find a record", lookup)])
    .with_max_turns(8)

provide { http.Client } {
    let result = agent.run("Find record 42")?
    dbg(result.text)
    dbg(result.turns)
}
```

Tool handlers are capture-free function values (`fn(str) -> ToolOutcome`). Arguments arrive as the JSON object text produced by the model. Unknown tool names and `ToolOutcome.error` results are sent back to the model with an error outcome instead of aborting the run. The loop stops with `AgentError.MaxTurns` when another model call is needed after `max_turns` calls, and it does not execute tools requested on the last allowed turn.

To continue a conversation or inspect partial work, use `agent.run_messages(messages)` or `agent.run_messages_outcome(messages)`. `run_messages_outcome` never loses a transcript or usage: it returns `AgentOutcome { result, error }`, where `result.messages`, `result.usage`, and `result.turns` reflect completed turns even when `error` is `.Some(...)`.

## Configuration and errors

`ProviderConfig` has fluent builders: `with_api_key`, `with_base_url`, `with_api_version`, `with_region`, `with_credentials(api_key, secret_key, session_token)`, and `with_timeout_ms` (default `60_000`). `resolve()` trims values, fills defaults, and fails with `AgentError.Config` when a required key or endpoint is missing. The transport delegates to `http.execute_with_retry` with three total attempts, exponential backoff, and `Retry-After` support for both delta-seconds and HTTP-date values (retry delays are clamped). Transient transport errors are retried, and nonstandard 5xx statuses such as Anthropic's `529` use an outer retry loop with exponential backoff. Because provider calls use `POST`, retries are explicitly enabled for POST and a request may be submitted more than once; completion requests are stateless but may be billed again.

`AgentError` variants:

- `Config { message }` — missing or invalid settings
- `Http { status, body }` — non-2xx provider response
- `Transport { message }` — request/network failure
- `Json { message }` — malformed JSON or streaming frame
- `Provider { message }` — error payload reported by the provider
- `MaxTurns { turns }` — agent loop limit reached

## Package layout

| File | Contents |
|---|---|
| `types.blood` | Core data types and constructors |
| `json_util.blood` | JSON parsing, field lookup, and error-message helpers |
| `providers.blood` | Provider kinds, protocols, defaults, env resolution |
| `wire_common.blood` | Shared header/request types, JSON quoting, SSE splitting, schema serialization |
| `wire_openai.blood` | OpenAI-compatible request/response/stream adapter |
| `wire_anthropic.blood` | Anthropic Messages adapter |
| `wire_gemini.blood` | Gemini generateContent adapter |
| `wire_ollama.blood` | Ollama `/api/chat` adapter |
| `wire_cohere.blood` | Cohere v2 `/chat` adapter |
| `wire_bedrock.blood` | Bedrock Converse, SigV4 signing, AWS event-stream parser |
| `transport.blood` | `http.Client` request execution and status checks |
| `client.blood` | `complete`, `complete_resolved`, `complete_stream`, protocol dispatch |
| `agent.blood` | Tool-using agent loop |
| `*_tests.blood` | Unit and stub end-to-end tests |

## Verification

```powershell
blood check
blood test
blood lint
```

The deterministic test suite uses `http.Client.Stub` and covers wire payload fixtures, all six protocol dispatchers, streaming decoders, transport retries (including HTTP-date `Retry-After` and transport failures), the agent loop, and provider environment resolution. It also checks Bedrock SigV4 signing against a signature vector independently generated with botocore 1.45.10. Live smoke checks were run separately against local Ollama (native `/api/chat` and its OpenAI-compatible `/v1/chat/completions` endpoint) for `complete` and `complete_stream`; those network-dependent checks are not part of the deterministic suite.

## Known limitations

- Live provider checks were limited to local Ollama (native `/api/chat` and OpenAI-compatible `/v1/chat/completions`) for `complete` and `complete_stream`. Cloud provider endpoints were reachable but returned HTTP 401/403 without credentials, so authenticated cloud calls remain unverified.
- Bedrock SigV4 signing matches an independently generated botocore 1.45.10 signature vector (including the double-encoded canonical URI), and the event-stream parser includes CRC/bounds/truncation checks; live AWS acceptance is unverified.
- `complete_stream` is not incremental: the transport buffers the entire HTTP response before decoding events into a `Vec<StreamEvent>`. The `http` package exposes `HttpStream` (`next_chunk`/`next_sse`) for incremental transports, but this library does not yet expose a streaming session API.
- Retries apply to POST as well as other methods, so a request may be submitted more than once and billed again. `http.execute_with_retry` handles standard retryable statuses and both `Retry-After` delta-seconds and HTTP-date; an outer loop additionally retries nonstandard 5xx statuses such as 529.
- Usage totals include cache read/write and reasoning tokens when providers report them; not every provider returns every usage field.
- Cohere v2 tool-message and tool-call streaming shapes are based on the v2 chat format and have not been checked against the live API.
- `blood build` requires a program entry point; this is a library package, so `blood check`, `blood test`, and `blood lint` are the build checks.
- `blood lint` currently reports advice-only findings (redundant clones passed to read-borrow parameters, and the 12-string-parameter `sigv4_headers` signature); there are no lint warnings or errors.
