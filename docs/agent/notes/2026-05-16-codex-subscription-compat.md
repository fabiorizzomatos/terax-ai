# Codex Subscription Compatibility Check

## Goal
Verify whether Terax can use the user's Codex/ChatGPT subscription the same way Codex CLI, Pi, or OpenCode-style Codex integrations can.

## Context
Terax is a Tauri desktop AI terminal. The local repo describes its AI layer as BYOK and local-model capable, not account-login based.

## Initial Main-Branch Decision
- Initial answer for upstream `main`: no, Terax did not use the Codex/ChatGPT subscription entitlement directly.
- Terax can use OpenAI models through an OpenAI Platform API key.
- Terax can use local/offline models through LM Studio.
- The OpenAI-compatible provider accepts a base URL and optional API key, but there is no built-in bridge to `~/.codex/auth.json`, Codex OAuth, or ChatGPT workspace tokens.

## Commands Run
- `rg --files ...`
- `rg -n "codex|openai|api key|api_key|OPENAI|ChatGPT|subscription|auth|login|oauth|opencode|pi" .`
- `codex login status`
- OpenAI docs MCP: Codex authentication and CLI login docs.

## Evidence
- `README.md` says the AI side panel works with the user's own API keys or LM Studio.
- `README.md` says AI setup is Settings -> AI -> provider -> paste API key.
- `TERAX.md` describes the AI subsystem as BYOK via `@ai-sdk/*`.
- `src/modules/ai/config.ts` models providers as API-key accounts in the Terax keyring service.
- `src/modules/ai/lib/agent.ts` constructs OpenAI via `createOpenAI({ apiKey })`.
- `src/modules/ai/lib/keyring.ts` reads and writes provider API keys through Tauri secret commands.
- `codex login status` reported `Logged in using ChatGPT`, but no repo code reads that session.

## Tests
No product tests were needed because this was a compatibility/readiness analysis. Validation was source inspection plus current official Codex authentication docs.

## Risks
OpenAI/Codex subscription/auth rules can change. Re-check official docs before implementing a bridge or making product claims.

## Next
If subscription-style access is required, design it as a new feature: either shell out to Codex CLI for Codex-managed tasks, or add an explicit supported token/auth bridge if OpenAI documents one for third-party apps.

## PR Follow-up
On 2026-05-16, GitHub was checked for pull requests introducing this capability in `crynta/terax-ai`.

- `https://github.com/crynta/terax-ai/pull/125` is the direct candidate: `feat(ai): add Codex support`.
  - State: open, not merged.
  - Author: `Danieldd28`.
  - Created: 2026-05-10.
  - Updated: 2026-05-13.
  - API state: `mergeable=false`, `mergeable_state=dirty`.
  - Scope: adds Codex as an AI provider with ChatGPT account login and Codex-backed chat.
  - Implementation direction: uses `codex app-server --listen stdio://`, adds Tauri commands such as `codex_account_read`, `codex_login_start`, `codex_chat_stream`, plus frontend Codex transport/settings UI.
  - Risk: PR body leaves manual smoke test unchecked and the PR page includes a conflict-resolution comment.
- `https://github.com/crynta/terax-ai/pull/193` is related but not the same feature.
  - State: open, not merged.
  - Scope: external coding agents over ACP, including `codex-acp`.
  - It explicitly says PR #125 is complementary and uses a different architecture.
  - Risk: Codex backend is listed as not yet tested end-to-end.
- `https://github.com/crynta/terax-ai/issues/112` is the broader feature request for Claude Max / ChatGPT Pro / Codex login alongside API keys.

## Fork Application
On 2026-05-16, PR #125 was applied locally onto the fork branch `fabio/codex-support-pr125` from `fork/main`.

- Fork: `https://github.com/fabiorizzomatos/terax-ai`.
- PR source: `origin/pr-125` (`https://github.com/crynta/terax-ai/pull/125`).
- Merge had conflicts in `src/app/App.tsx`, `src/modules/ai/lib/transport.ts`, and `src/modules/explorer/FileExplorer.tsx`.
- Resolution:
  - Kept current `main` explorer implementation because the PR side was stale and unrelated to Codex.
  - Combined the Codex transport import with the current `AgentUsageDelta` transport type.
  - Preserved existing API-key/local-model composer gating and added Codex only when the selected model provider is `codex`.
  - Added a Rust child-process cleanup guard so failed Codex app-server calls do not leave a child process running.

## Validation After Applying PR
- `pnpm install --frozen-lockfile`: passed.
- `pnpm exec tsc --noEmit`: passed.
- `cargo test` in `src-tauri`: passed, 25 tests.
- `pnpm run build`: passed.
- `codex --version`: `codex-cli 0.130.0`.
- `codex app-server --help`: confirms `--listen stdio://`.
- Sanitized `account/read` smoke through `codex app-server`: passed with `authMode=chatgpt`, email present, plan type present.
- Real minimal Codex turn smoke through `codex app-server`: passed, response `TERAX_CODEX_OK`.

## Current Fork Assessment
The fork branch now has working Codex/ChatGPT-account support applied from PR #125 plus one cleanup fix. Local compile checks pass and the live Codex app-server smoke confirms the current machine can send a model turn through the ChatGPT/Codex account path.

Remaining risks:
- The integration depends on the experimental `codex app-server` protocol.
- The runtime requires the `codex` CLI on PATH.
- Abort handling closes the frontend stream, but the Tauri-side Codex turn may continue until the app-server turn finishes.
- The PR is still unmerged upstream and may drift further from `main`.
