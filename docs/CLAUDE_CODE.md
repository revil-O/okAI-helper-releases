# Claude Code with okAI-helper

[English](CLAUDE_CODE.md) · [Deutsch](CLAUDE_CODE.de.md)

[Claude Code](https://code.claude.com) can talk to any server that speaks Anthropic's Messages format. okAI-helper's
server offers that format at `/v1/messages` (since 0.5.2), so Claude Code can work with a language model on your Mac:
it reads and edits files and runs commands in your project, and the model that thinks for it runs locally.

Be honest with yourself about what to expect (see What to expect below): small local models are far
weaker than Claude, and Anthropic does not support this setup. Claude Code is not part of okAI-helper; install it
yourself.

## Set it up in five steps

1. **A GGUF model.** `/v1/messages` works with models that run on llama.cpp (GGUF files); MLX models are refused with
   a clear message. Pick a model that can call tools (Qwen3 8B or bigger works; see below for models that fail).
2. **Context.** Claude Code sends long prompts (about 11,000 tokens before your first word). Open **Models**, the
   model's **Settings of this model**, and set **Context length** to at least **32768**. More context needs more
   memory.
3. **Server.** Open **Server** and switch on **Local server** (port 1235 by default). Copy the **Access token**.
4. **A short name** (optional). In the model's settings, **Name on the server** gives the model a short name such as
   `qwen3-8b`; without one the file name works too (for example `Qwen3-8B-Q4_K_M`).
5. **Start Claude Code** with these variables in the shell you start it from:

   ```bash
   export ANTHROPIC_BASE_URL=http://127.0.0.1:1235
   export ANTHROPIC_AUTH_TOKEN=<token>
   export ANTHROPIC_MODEL=qwen3-8b
   export ANTHROPIC_DEFAULT_HAIKU_MODEL=qwen3-8b
   export CLAUDE_CODE_MAX_CONTEXT_TOKENS=32768
   export CLAUDE_CODE_ATTRIBUTION_HEADER=0
   claude
   ```

   The first request loads the model; that can take a while.

### What the variables do

| Variable | Why |
| --- | --- |
| `ANTHROPIC_BASE_URL` | where Claude Code sends its requests: okAI-helper's server, without `/v1` |
| `ANTHROPIC_AUTH_TOKEN` | the access token, sent as `Authorization: Bearer`. `ANTHROPIC_API_KEY` works too (sent as `x-api-key`), but it also replaces a Claude subscription you are logged in with |
| `ANTHROPIC_MODEL` | the model okAI-helper answers with: its id, its short name or its file name |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | the model for Claude Code's background tasks; the same model, so only one is loaded |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | the context you set in step 2. Claude Code does not know local model names and otherwise assumes 1,000,000 tokens, so it would not compact the conversation in time |
| `CLAUDE_CODE_ATTRIBUTION_HEADER=0` | leaves out a block with a changing fingerprint at the start of the system prompt. Without it the start of every prompt differs and llama.cpp cannot reuse what it already computed |

Sources: [LLM gateway protocol](https://code.claude.com/docs/en/llm-gateway-protocol),
[environment variables](https://code.claude.com/docs/en/env-vars),
[correct the window for a custom model ID](https://code.claude.com/docs/en/model-config#correct-the-window-for-a-gateway-or-custom-model-id).

From another device, use the address the Server page lists under **In the network** and allow the device there
(**Allowed devices**). The server speaks plain HTTP: only in your own network or over a VPN.

## What to expect

Measured on a Mac mini M4 with 16 GB (Qwen3-8B Q4_K_M, context 32768, Claude Code 2.1.326, 2026-11-30):

| Task | Result | Time |
| --- | --- | --- |
| "Answer only with: Hello" (model not loaded yet) | correct | 79 s |
| "What is 2+3?" | correct | 25 s |
| "Replace the word old with new in notiz.txt" | file changed | 162 s |

In eight more runs the first request alone took 77–90 s: Claude Code's prompt (about 11,300 tokens) is computed once
per conversation, that is the floor on a 16 GB Mac mini. The file task took 274–563 s and failed once in four tries
(the model answered without editing). Without `CLAUDE_CODE_ATTRIBUTION_HEADER=0`, one request per task had its whole
prompt computed again (about 100 s more); with it, never. Qwen3-14B on an M2 with 24 GB was three to four times
slower (the first request alone 196–225 s) and not more reliable. Details: [docs/MEASUREMENTS.md](https://github.com/revil-O/okAI-helper-releases/blob/main/docs/MEASUREMENTS.md).

Earlier tests with skills (2026-11-24, same model): an 8B model does not choose a skill by itself, follows a simple
skill only when you call it by name (`/name`), and fails at complex ones. **Mistral's Ministral 3 8B** does not work at
all: its chat template allows no system messages and the server answers 500.

So: it works, it is private and free, but a small model is slow and makes mistakes. A bigger model is not simply
better: Qwen3-14B was slower and not more reliable than Qwen3-8B; much bigger models (30B and more, 32 GB of memory or
more) were not measured. Use it for small, well-described tasks and check what it changed.

**Not everything stays local**: Claude Code itself still contacts Anthropic for some checks (for example whether fast
mode is available, and a safety check before WebFetch), see the
[LLM gateway protocol](https://code.claude.com/docs/en/llm-gateway-protocol). Your prompts and files go only to
okAI-helper. To turn off Claude Code's update checks and telemetry as well, set
`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.

## When something does not work

| Message | Why | What to do |
| --- | --- | --- |
| `401 missing or wrong access token` | the token is missing or old | copy the token again; after **New token** every program needs the new one |
| `… runs on MLX: /v1/messages (Claude Code) needs a GGUF model` | the model runs on MLX | choose a GGUF model |
| `404 unknown model …` | `ANTHROPIC_MODEL` names no model of the library | use the id, the short name or the file name shown under **Models** |
| `409 … answers only loaded models` | **Answer only loaded models** is on under Server | load the model first, or switch it off |
| 500 from the model, about roles or system messages | the model's chat template does not accept Claude Code's messages | use another model (Qwen3 works) |
| `Unexpected value(s)` or `Extra inputs are not permitted` | a newer Claude Code sends test features the server does not know | `export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` |
| "Claude Code doesn't recognize the model …" | normal for a local model | set `CLAUDE_CODE_MAX_CONTEXT_TOKENS` as above |
| the answer stops, or the conversation is cut | the context is too small | raise **Context length** and `CLAUDE_CODE_MAX_CONTEXT_TOKENS` together |

The **Log** page in okAI-helper shows every request with its status, model and tokens.
