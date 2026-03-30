# OpenAI and API keys integration in ChainForge

This document describes how **API keys** and **OpenAI-compatible model calls** are wired through the React app (`chainforge/react-server`). Use it when adding a provider, adding **agent** behavior (tools, multi-turn loops), or **replacing** the browser-side HTTP integration with a local or official SDK while keeping the rest of the app.

---

## 1. Architecture at a glance

| Layer | Role |
|--------|------|
| **UI / Zustand** (`store.tsx`) | Holds `apiKeys` and merges updates from Settings. Prompt nodes read `apiKeys` and pass them into `queryLLM`. |
| **`set_api_keys`** (`backend/utils.ts`) | Copies key strings from a dict into **module-level** variables (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, …). This is the single in-process “credential store” used by `call_*` functions. |
| **`queryLLM`** (`backend/backend.ts`) | Top-level entry: optional `api_keys` → `set_api_keys`, cache handling, per-LLM `extract_llm_provider` / `extract_llm_params`, then `PromptPipeline`. |
| **`PromptPipeline._prompt_llm`** (`backend/query.ts`) | Rate-limits via `RateLimiter`, then **`call_llm`**. |
| **`call_llm`** (`backend/utils.ts`) | Dispatches by `LLMProvider` to concrete `call_chatgpt`, `call_azure_openai`, `call_google_ai`, … |
| **`extract_responses`** (`backend/utils.ts`) | Normalizes each provider’s raw JSON into `LLMResponseData[]`. |

**Important:** There is **no** separate “OpenAI service” process. Calls run in the **browser** (or wherever the bundled JS runs), using the `openai` npm package’s generated client (`OpenAIApi` + `Configuration`), unless traffic is proxied through Flask (see §5).

---

## 2. API keys: where they come from and how they are named

### 2.1 In-memory mapping (`set_api_keys`)

`set_api_keys` in `backend/utils.ts` maps **UI / store key names** to internal module variables:

| Store / dict key | Internal variable / usage |
|------------------|---------------------------|
| `OpenAI` | `OPENAI_API_KEY` |
| `OpenAI_BaseURL` | `OPENAI_BASE_URL` (optional; OpenAI-compatible base path) |
| `Anthropic` | `ANTHROPIC_API_KEY` |
| `Google` | `GOOGLE_PALM_API_KEY` (env name `PALM_API_KEY` on server) |
| `Azure_OpenAI` | `AZURE_OPENAI_KEY` |
| `Azure_OpenAI_Endpoint` | `AZURE_OPENAI_ENDPOINT` |
| `HuggingFace` | `HUGGINGFACE_API_KEY` |
| `AlephAlpha` | `ALEPH_ALPHA_API_KEY` |
| `AlephAlpha_BaseURL` | `ALEPH_ALPHA_BASE_URL` |
| `AWS_Access_Key_ID`, `AWS_Secret_Access_Key`, `AWS_Session_Token`, `AWS_Region` | Bedrock |
| `Together` | `TOGETHER_API_KEY` |
| `DeepSeek` | `DEEPSEEK_API_KEY` |

Empty strings are ignored for most keys; `OpenAI_BaseURL` is special-cased so it can be cleared intentionally.

Initial values for these module variables also come from **`process.env`** at bundle time (e.g. `OPENAI_API_KEY`), via `get_environ` in the same file.

### 2.2 Zustand store (`store.tsx`)

- `apiKeys` starts as `{}` and is updated with `setAPIKeys`, which **merges** non-empty string values (and allows `OpenAI_BaseURL` even if empty in some flows).
- **`PromptNode`** (and similar) passes `apiKeys` into **`queryLLM(..., apiKeys)`** so each run refreshes `set_api_keys` before any HTTP call.

### 2.3 Settings UI (`GlobalSettingsModal.tsx`)

The form fields use the same names as the store (`OpenAI`, `OpenAI_BaseURL`, Azure fields, etc.). When running locally, settings can also be persisted via `saveGlobalConfig` (see that file for the full flow).

### 2.4 Local Flask: environment → front-end (`fetchEnvironAPIKeys`)

When the app detects **local** execution (`APP_IS_RUNNING_LOCALLY` in `backend/utils.ts`), `App.tsx` calls **`fetchEnvironAPIKeys()`** (`backend/backend.ts`), which POSTs to **`/app/fetchEnvironAPIKeys`**.

The Flask handler in `chainforge/flask_app.py` maps **OS environment variables** to the **same** front-end key names, for example:

- `OPENAI_API_KEY` → `OpenAI`
- `OPENAI_BASE_URL` → `OpenAI_BaseURL`
- `PALM_API_KEY` → `Google`
- … (see `keymap` in `fetchEnvironAPIKeys`)

Those values are merged into the store with `setAPIKeys`, so local dev can rely on `.env` or shell exports without pasting keys in the UI.

---

## 3. OpenAI integration (HTTP + `openai` package)

### 3.1 `call_chatgpt`

- **Guard:** throws if `OPENAI_API_KEY` is unset (after `set_api_keys`).
- **Client:** `OpenAIApi` from `openai`, with `Configuration` using:
  - `apiKey`: from `OPENAI_API_KEY` or optional overrides passed into the function (`API_KEY` parameter used by wrappers such as DeepSeek).
  - `basePath`: `OPENAI_BASE_URL` or override (`BASE_URL` parameter).
- **Browser quirk:** `delete configuration.baseOptions.headers["User-Agent"]` so the client does not send a User-Agent header that some environments reject.
- **Routing inside OpenAI:** `call_llm` chooses **`call_openai_image_gen`** for `dall-e*` / `gpt-image*` models and **`call_chatgpt`** for everything else (including chat and legacy completions logic inside `call_chatgpt`).

### 3.2 OpenAI-compatible providers (same client shape)

- **Together.ai** (`call_together`): OpenAI client with `basePath` `https://api.together.xyz/v1` and `together/` stripped from the model id.
- **DeepSeek** (`call_deepseek`): delegates to **`call_chatgpt`** with `BASE_URL` `https://api.deepseek.com` and `DEEPSEEK_API_KEY`.

So “OpenAI integration” in code terms is often **“OpenAI API shape + `OpenAIApi` client”**, not only `api.openai.com`.

### 3.3 Response parsing

- Chat: `_extract_openai_chat_choice_content` handles `content`, `refusal`, legacy `function_call`, and `tool_calls` (serialized as `[[FUNCTION]]` / `[[TOOLS]]` text).
- Completions: `_extract_openai_completion_responses`.
- Images: `_extract_openai_image_responses` → `LLMResponseData` with `t: "img"`.

These feed **`extract_responses`**, which switches on `LLMProvider` and model name.

---

## 4. End-to-end query path (for any provider)

1. **`queryLLM(id, llm, n, prompt, vars, chat_histories?, api_keys?, …)`**  
   - `api_keys` → **`set_api_keys`**.  
   - Normalizes `llm` to an array of strings or **`LLMSpec`** objects.

2. **Provider for an `LLMSpec`** comes from **`baseModelToProvider(llm_spec.base_model)`** (`ModelSettingSchemas.tsx`), not from `getProvider(model string)` — the **`base_model`** field selects which settings form and which **`LLMProvider`** enum value is used.

3. **Provider for a plain string model id** uses **`getProvider(llm)`** (`backend/models.ts`), which inspects `NativeLLM` enum names and string prefixes (e.g. `claude` → Anthropic, `together/` → Together, `__custom/` → Custom).

4. **`PromptPipeline`** builds prompts, optional images from media UIDs, then **`RateLimiter.throttle` → `call_llm`**.

5. **`call_llm`** picks `call_*` by **`LLMProvider`** (see table in §1).

6. **`extract_responses`** converts raw API JSON to **`LLMResponseData[]`** (text, images, etc.).

**Caching:** Responses are keyed by `id` and per-LLM cache files in `StorageCache` unless `no_cache` is true.

---

## 5. “Web integration” vs local Flask proxy

- **`APP_IS_RUNNING_LOCALLY()`** is true for `localhost` / `127.0.0.1` / `0.0.0.0` or when `window.__CF_HOSTNAME` is set (embedded host mode).

- **`route_fetch`** (in `utils.ts`): when local, POSTs to Flask **`/app/makeFetchCall`** with `url`, `headers`, `body` so the **server** performs the HTTP request (avoids CORS). When not local, uses browser `fetch`.

- OpenAI’s own **`call_chatgpt`** path uses the **`openai` JS client** directly in the browser for the default case; other code paths may use `route_fetch` where noted in `utils.ts`.

- **Custom providers** (`LLMProvider.Custom`, models like `__custom/<provider>/...`) call **`call_flask_backend("callCustomProvider", ...)`** and **require** local Flask — see `call_custom_provider` in `utils.ts`.

---

## 6. AI product features (`backend/ai.ts`)

Features such as autofill, generate-and-replace, and table helpers call **`queryLLM`** / **`getAIFeaturesModels(provider)`** with **`no_cache: true`**.

- **`aiFeaturesProvider`** in the store (e.g. `"OpenAI"` or `"Bedrock"`) selects which small/large model pair from **`AIFeaturesLLMs`** in `ai.ts`.
- They pass through the same **`api_keys`** object as the rest of the app.

EvalGen streaming uses **`simpleQueryLLM`** → **`queryLLM`** with API keys (`backend/evalgen/oai_utils.ts`).

---

## 7. Extension guide

### 7.1 Add a new provider

1. **`LLMProvider`** — add an enum value in `backend/models.ts` if it is a first-class provider.
2. **`RATE_LIMIT_BY_PROVIDER`** (and optionally **`RATE_LIMIT_BY_MODEL`**) — set sensible RPM defaults.
3. **`call_llm`** — branch to a new **`call_<provider>`** implementing **`LLMAPICall`**:  
   `(prompt, model, n, temperature, params?, should_cancel?, images?) => Promise<[queryDict, responseDict]>`.
4. **`extract_responses`** — add a `case` for the new `LLMProvider` (or reuse OpenAI-shaped parsing if compatible).
5. **`set_api_keys`** — map new store keys to new module-level variables.
6. **`baseModelToProvider`** — map new **`base_model`** strings used in `LLMSpec` to the new provider.
7. **UI** — add entries to **`initLLMProviderMenu`** in `store.tsx` (and optional **`ModelSettingSchemas`** for `formData` / `settings`).
8. **Flask `fetchEnvironAPIKeys`** — if keys should load from env when local, add the env var → alias mapping in `flask_app.py`.

For **OpenAI-compatible** HTTP APIs, you can often implement **`call_*`** with the same `OpenAIApi` + custom `basePath` + key, similar to Together or DeepSeek.

### 7.2 Add Agent support (tools, multi-step loops)

Today, **single-shot** chat completions are assumed; tool and function outputs are **serialized into the text stream** (`[[TOOLS]]`, `[[FUNCTION]]`) in `_extract_openai_chat_choice_content`, not executed in a loop.

To add agents:

- **Request side:** `call_chatgpt` already forwards `tools`, `tool_choice`, `functions`, etc. after cleaning empty values — extend params/schema in **`ModelSettingSchemas`** / node settings as needed.
- **Execution loop:** introduce a layer **above** `call_llm` or specialized inside **`queryLLM`** / a new API that:
  1. Calls the model;
  2. Parses tool calls from structured response (instead of only stringifying them);
  3. Runs tools;
  4. Appends results to `chat_history` and repeats until a stop condition.

- **State:** `ChatHistoryInfo` / `params.chat_history` are already threaded through **`PromptPipeline._prompt_llm`** into `call_*` — agent loops should mutate that structure between steps.

- **AI features:** `ai.ts` uses simple `queryLLM` calls; agent behavior would be a **separate** code path unless you intentionally replace those helpers.

### 7.3 Swap model integration to a local or official SDK

The **stable contract** to preserve is everything **`queryLLM`** and **`PromptPipeline`** already assume:

- **`call_llm`** (or a drop-in replacement) accepts the same arguments and returns **`[Dict, Dict]`** (query snapshot, raw response) for **`extract_responses`**.
- **`set_api_keys`** (or equivalent) populates credentials before calls.
- **`LLMProvider` + `extract_responses`** stay consistent.

**Practical approaches:**

1. **Replace internals of `call_chatgpt`** (and siblings) to use the official **`openai` Node SDK** in a different runtime — still return raw JSON-shaped objects so **`extract_responses`** unchanged.

2. **Move calls to Flask** — extend `makeFetchCall` or add a dedicated route that runs Python `openai` / agent SDK server-side; from the front-end, replace the body of `call_chatgpt` with a `call_flask_backend("openaiChat", …)`-style wrapper.

3. **Custom provider** — implement server-side logic in Flask **`callCustomProvider`** and use models `__custom/<name>/...` with `base_model` mapping to **`LLMProvider.Custom`** (already wired).

4. **Env / secrets:** For server-side SDKs, prefer **Flask env** + **`fetchEnvironAPIKeys`** (or a new secure endpoint) so keys never ship to the browser.

---

## 8. Quick reference: main files

| Concern | File(s) |
|--------|---------|
| Key → module vars | `backend/utils.ts` (`set_api_keys`, `call_*` guards) |
| OpenAI chat / images | `backend/utils.ts` (`call_chatgpt`, `call_openai_image_gen`) |
| Dispatch | `backend/utils.ts` (`call_llm`) |
| Provider enum / `getProvider` | `backend/models.ts` |
| `base_model` → provider | `ModelSettingSchemas.tsx` (`baseModelToProvider`) |
| Query orchestration | `backend/backend.ts` (`queryLLM`, `extract_llm_*`) |
| Pipeline + rate limits | `backend/query.ts`, `backend/models.ts` (`RateLimiter`) |
| Response normalization | `backend/utils.ts` (`extract_responses`) |
| Store keys | `store.tsx`, `GlobalSettingsModal.tsx` |
| Local env bridge | `flask_app.py` (`fetchEnvironAPIKeys`, `makeFetchCall`) |
| AI helpers | `backend/ai.ts` |

---

*Generated from the ChainForge codebase layout as of the documentation authoring date; when in doubt, follow the implementations cited above.*
