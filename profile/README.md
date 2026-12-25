![UncensoredLabs — uncensored models, one API](https://raw.githubusercontent.com/UncensoredLabs/uncensored-ai-api/main/assets/banner.svg)

## Direct access to uncensored models.

UncensoredLabs hosts weight-level **abliterated** and standard open-weight models — **DeepSeek V4.1 Flash 1214, GLM-5.4, GLM-5.3, Kimi K3.1 Pro, Qwen4 35B A3B, Mistral 5 Nano, and MiniMax M3.1 Flash** — through OpenAI Chat Completions (`/v1/chat/completions`), stateless OpenAI Responses (`/v1/responses`), Anthropic Messages (`/v1/messages`), and browser Chat.

**1M context. Streaming. Vision. Function tools. Tunable reasoning. Prepaid pay-as-you-go + `$0` free-tier models.** Built in Switzerland.

[Get started](https://uncensoredlabs.dev/signup) · [Models](https://uncensoredlabs.dev/models) · [Pricing](https://uncensoredlabs.dev/pricing) · [Benchmarks](https://uncensoredlabs.dev/benchmarks) · [Live Analytics](https://uncensoredlabs.dev/analytics) · [Browser Chat](https://uncensoredlabs.dev/chat) · [Docs](https://uncensoredlabs.dev/docs)

### Public repositories

| Repository | What it provides |
| --- | --- |
| [uncensored-ai-api](https://github.com/UncensoredLabs/uncensored-ai-api) | Quickstart guides, live model catalog, Python/TypeScript/cURL examples, and setup guides for coding agents & SDKs |
| [dify-plugin-uncensoredlabs](https://github.com/UncensoredLabs/dify-plugin-uncensoredlabs) | Official UncensoredLabs model provider plugin for Dify workflows, chatflows, and agents |
| [SillyTavern-UncensoredLabs](https://github.com/UncensoredLabs/SillyTavern-UncensoredLabs) | Official SillyTavern 1.20.0+ custom provider extension with `/v1/models` discovery and `reasoning_effort` normalization |
| [inspect-uncensoredlabs](https://github.com/UncensoredLabs/inspect-uncensoredlabs) | Official UK AISI Inspect AI Model API extension (`uncensoredlabs/<model>`) for evaluations and red-teaming |

```text
OpenAI Base URL:    https://uncensoredlabs.dev/v1
Anthropic Base URL: https://uncensoredlabs.dev
Protocols:          /v1/chat/completions, /v1/responses (stateless), /v1/messages
Example model:      deepseek-v4.1-flash-1214-abliterated
Free-tier models:   qwen4-35b-a3b-abliterated:free, mistral-5-nano-abliterated:free
```

Create an **application API key** in the dashboard to connect a client. Your 16-digit account sign-in key is a separate credential.

### Choose your workflow

Run security research, reverse engineering, coding agents (Claude Code, Codex CLI, Cursor, OpenCode, Cline, Roo Code, Kilo Code, Aider, Continue), trust-and-safety evaluations, creative writing, or self-hosted chat frontends (SillyTavern, Open WebUI, LibreChat, LobeChat). Compare intelligence, Bug Hunt, Polyglot-98, OWASP-100, and refusal compliance on [Benchmarks](https://uncensoredlabs.dev/benchmarks).

“Abliterated” means refusal directions were removed directly at the weight level rather than via prompt-injection wrappers. Model behavior, correctness, and availability still vary; always review generated output before using it in production.

### Connect

[Website](https://uncensoredlabs.dev) · [X · @uncensoredlabs0](https://x.com/uncensoredlabs0) · [Telegram channel](https://t.me/uncensoredlabs) · [Telegram support bot](https://t.me/UncensoredLabsDevBot)

Public repositories contain guides, examples, and client plugins. The hosted platform implementation is private. Keep credentials, account/payment details, and vulnerability reports out of public issues; contact `support@uncensoredlabs.dev`, `security@uncensoredlabs.dev`, or the Telegram support bot for private help.
