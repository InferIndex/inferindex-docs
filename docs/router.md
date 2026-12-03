# InferIndex router

The router sends each request to the cheapest verified offer among the providers whose keys you connected. It speaks the OpenAI API: point an OpenAI-compatible client at it and change nothing else. You pay each provider directly, with your own key.

Base URL: `https://api.inferindex.dev/router/v1`

## Quick start

1. **Create an account.** Sign in at https://inferindex.dev/account/en/router with your email address, GitHub or Google. The account must be verified.
2. **Add a provider key.** On the router page, paste the key of a provider you already use: DeepInfra, OpenRouter, Vercel AI Gateway, Hugging Face, NanoGPT, Cloudflare Workers AI (account ID and API token), AtlasCloud, Avian, Venice, Z.ai, OpenAI, Anthropic or Google AI Studio. The free plan connects 3 providers; Pro has no limit.
3. **Generate your router key.** Click Generate. The key starts with `ii_r_` and is shown once: copy it. A new key replaces the previous one at once.
4. **Point your client at the router.**

```bash
curl https://api.inferindex.dev/router/v1/chat/completions \
  -H "Authorization: Bearer ii_r_..." \
  -H "Content-Type: application/json" \
  -d '{"model":"<model id from GET /models>","messages":[{"role":"user","content":"Hello"}]}'
```

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.inferindex.dev/router/v1", api_key="ii_r_...")
r = client.chat.completions.create(model="<model id from GET /models>", messages=[{"role": "user", "content": "Hello"}])
print(r.choices[0].message.content)
```

`GET /models` lists the models the router can serve with the keys you connected.

## How a request is routed

- The router takes the offers for the model you asked for, from the cheapest verified one up, keeps those of the providers you connected, and skips an offer that lacks a feature your request uses (tools, images, JSON mode). Free offers we track come after the paid ones, unless you turn on the Free offers first setting.
- It tries up to 3 offers. For a streamed request, each offer has 20 seconds to start answering and the request has 60 seconds in all; without streaming, 5 minutes in all. A provider that fails or refuses is set aside for a while (up to an hour) and the next offer is tried.
- Once a provider has started a successful answer, the router never retries: the stream is passed through as it comes. If the provider cuts the stream, you get an error event and the request is not repeated.
- A 400 from a provider is returned as it is, without trying another offer.
- A request body over 1 MB gets one attempt only. Bodies over 8 MB are refused.

## Smart routing

Set `model` to `auto` and the router picks the model for each request, among the models your connected providers serve. It sorts the request by category (text, code, reasoning, image) and level (small, medium, strong), then sends it to the cheapest ranked model at that level or above, with the same fallback as any other request. `auto` is listed by `GET /models` when Smart routing is available.

```bash
curl https://api.inferindex.dev/router/v1/chat/completions \
  -H "Authorization: Bearer ii_r_..." \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hello"}]}'
```

The answer carries `X-InferIndex-Auto-Model`, `X-InferIndex-Auto-Level` and `X-InferIndex-Auto-Category`. Each account has a daily allowance of AI sorting; past it, requests are still served, sorted by rules alone, and the answer carries `X-InferIndex-Auto-Sorter: account-cap`.

## Endpoints

All paths are under `https://api.inferindex.dev/router/v1`. Send `Authorization: Bearer ii_r_...` on every call.

| Endpoint | Method | What it does |
|---|---|---|
| `/chat/completions` | POST | OpenAI chat completions, with streaming. `model` and `messages` are required. Cheapest offer and fallback. |
| `/responses` | POST | OpenAI Responses API, translated to chat completions. Send the whole conversation in `input`: nothing is stored, so `previous_response_id`, `conversation`, `background`, stored prompts, `item_reference`, file inputs and hosted tools (web search, file search, code interpreter, computer use, MCP, image generation) are refused with a 400. Same routing as chat completions. |
| `/messages` | POST | Anthropic Messages format, with streaming. Send the router key in `x-api-key` or `Authorization: Bearer`. Same routing as chat completions. Errors use the Anthropic shape. |
| `/messages/count_tokens` | POST | An estimate of the input tokens (4 characters per token). Does not count toward the request limits. |
| `/models`, `/models/{id}` | GET | The models you can reach with your connected keys. Does not count toward the request limits. |
| `/embeddings` | POST | Passed through to one provider: DeepInfra, OpenAI or Google. |
| `/images/generations` | POST | Passed through to one provider: DeepInfra, OpenAI or Google. |
| `/audio/speech` | POST | Passed through to one provider: DeepInfra or OpenAI. The audio comes back as it is. |
| `/audio/transcriptions` | POST | Passed through to one provider: DeepInfra or OpenAI. `multipart/form-data`, 25 MB at most. |
| `/audio/translations` | POST | Passed through to OpenAI. `multipart/form-data`, 25 MB at most. |

On `/messages`, Anthropic hosted tools, documents and PDFs, `mcp_servers` and `container` are refused with a 400 unless the request goes to a provider that serves the Anthropic format itself (Anthropic, or Vercel AI Gateway for `anthropic/` models).

**Passed-through endpoints** (embeddings, images, audio) do not pick the cheapest offer and have no fallback: one try, one provider. Name the provider with the `X-InferIndex-Provider` header (`openai`, `deepinfra`, `google`) or with a prefix on the model (`openai/text-embedding-3-small`; the prefix is removed before sending). Tokens and cost are not measured for these calls.

**Not supported** (answered with a 501): the Realtime API (`/realtime`), the Batch API (`/batches`) and message batches (`/messages/batches`), the Files and Uploads APIs (`/files`, `/uploads`), and reading, cancelling or deleting a stored response (`/responses/{id}`).

### Sending a key without storing it

Add `X-Provider-Keys` to a request: a JSON object that maps a provider to its key, for example `{"openai":"sk-..."}`. Cloudflare takes `"<account ID>:<token>"`. When the header is present, only these keys are used for that request, and they are not stored. Providers: `deepinfra`, `openrouter`, `vercel`, `huggingface`, `nanogpt`, `cloudflare`, `atlascloud`, `avian`, `venice`, `zai`, `openai`, `anthropic`, `google`.

## Headers returned

| Header | Meaning |
|---|---|
| `X-InferIndex-Request-Id` | Identifier of the request. Give it to us if you write about a problem. |
| `X-InferIndex-Provider` | The provider that answered. |
| `X-InferIndex-Model-Served` | The model name sent to that provider (chat completions, responses and messages). |
| `X-InferIndex-Attempts` | How many providers were tried (chat completions, responses and messages). |
| `X-InferIndex-Fallback` | Present only if an offer was set aside before the one that answered: `provider:cause`, separated by commas, for example `openrouter:rate_limited,deepinfra:balance`. |
| `Retry-After` | Seconds until the next UTC day on a `daily_limit_reached` error, until the 1st of the next UTC month on a `monthly_limit_reached` error. |

Causes in `X-InferIndex-Fallback`:

| Cause | Meaning | What to do |
|---|---|---|
| `network`, `timeout` | The provider did not answer in time. | Nothing: the next offer was tried. |
| `server_error` | The provider answered with a 5xx. | Nothing. |
| `rate_limited` | The provider answered 429. | Nothing; that provider is set aside for the time it asked (10 minutes at most). |
| `balance` | The provider says your balance is too low. | Top up at that provider. |
| `key_invalid` | The provider refused your key (401 or 403). | Paste a new key. |
| `model_gone` | The provider no longer serves that model. | Nothing. |
| `unsupported` | The provider refused a feature of your request (tools, images, JSON mode). | Nothing: the next offer was tried. |

## Errors

Errors on the OpenAI endpoints use the OpenAI shape: `{"error":{"message":"…","type":"…","code":"…"}}`. On `/messages` they use the Anthropic shape: `{"type":"error","error":{"type":"…","message":"…"}}`.

| Status | `code` | Meaning |
|---|---|---|
| 400 | `invalid_json`, `missing_model`, `missing_messages` | The body is not a JSON object, or `model` or `messages` is missing. |
| 400 | `missing_user_message` | `model: "auto"` needs at least one user message. |
| 400 | `capability_unavailable` | `model: "auto"`: no connected provider serves a ranked model that supports what the request uses. |
| 400 | `invalid_provider_keys` | `X-Provider-Keys` is not a JSON object that maps a supported provider to a key. |
| 400 | `provider_required`, `unknown_provider`, `unsupported_endpoint` | Passed-through endpoints: name a provider that serves this endpoint. |
| 400 | `multipart_required`, `invalid_multipart` | Audio transcriptions and translations take `multipart/form-data`. |
| 400 | `previous_response_not_supported`, `conversation_not_supported`, `background_not_supported`, `file_inputs_not_supported`, `unsupported_tool_type` and similar | `/responses`: the request asks for something the router does not do (see Endpoints). |
| 401 | `invalid_api_key` | Missing or invalid router key. If the answer carries `X-InferIndex-Provider`, the 401 comes from that provider instead: your key there was refused. |
| 403 | `provider_limit` | The free plan uses at most 3 providers; `X-Provider-Keys` names more. |
| 404 | `no_route` | None of your connected providers serves this model (with `auto`: a ranked model). |
| 404 | `model_not_found` | `GET /models/{id}`: no connected provider serves it. |
| 404 | `not_found` | Unknown router path. |
| 405 | `method_not_allowed` | Use POST (or GET for `/models`). |
| 413 | `request_too_large` | Body over 8 MB (25 MB for audio). |
| 429 | `daily_limit_reached` | The free plan allows 300 router requests per UTC day. See `Retry-After`. |
| 429 | `monthly_limit_reached` | The account used its 1,000,000 router requests for the UTC month. Nothing extra is billed; requests resume on the 1st. See `Retry-After`. |
| 501 | `realtime_not_supported`, `batches_not_supported`, `files_not_supported`, `response_storage_not_supported` | Endpoint the router does not serve. |
| 502 | `all_providers_failed` | No connected provider answered. |
| 502 | `upstream_interrupted`, `provider_unreachable` | The provider cut the connection, or did not answer. |
| 503 | `providers_unavailable` | Every connected provider for this model is set aside after recent errors. Try again later. |
| 503 | `auto_board_unavailable` | `model: "auto"` has no quality ranking to choose from today. Name a model. |
| 503 | `models_unavailable`, `router_not_ready`, `router_unavailable` | Temporary: try again. |

When a provider answers with an error the router does not move past (a 400, or the last of the offers tried), its status and body are returned as they are, with your keys removed.

## Limits

| | Free | Pro |
|---|---|---|
| Price | $0 | $25 per month |
| Providers connected | 3 | No limit |
| Requests | 300 per UTC day | 1,000,000 per UTC month |
| Request body | 8 MB (25 MB for audio uploads) | 8 MB (25 MB for audio uploads) |
| Attempts per request | 3, 60 seconds in all (5 minutes without streaming) | 3, 60 seconds in all (5 minutes without streaming) |

`GET /models` and `/messages/count_tokens` do not count. The daily and monthly counts are safeguards checked about once a minute: they can be exceeded slightly. Replacing the key of a provider you already connected does not count as a new provider.
