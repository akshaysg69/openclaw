# Review Policies

## Delivery routing, fallback, and idempotency paths
- **Paths**: `src/agents/harness/tool-result-middleware.ts`, `src/agents/tools/**`, `src/auto-reply/reply/**`, `src/infra/outbound/**`, `src/**/delivery-queue/**`
- **Severity**: critical
- **Reason**: Subtle changes can silently drop, duplicate, misroute, or misreport user-visible deliveries and dedupe outcomes despite passing tests.

## Plugin runtime, hook, and policy boundaries
- **Paths**: `src/plugins/**`, `src/gateway/server-methods/plugin-host-hooks.ts`, `src/gateway/**/session-action*`, `src/gateway/method-scopes.*`, `src/gateway/protocol/schema/plugins.ts`
- **Severity**: critical
- **Reason**: These surfaces enforce plugin authorization, ownership, and lifecycle safety; mistakes can enable cross-plugin privilege or side-effect violations.

## Auth, secrets, and bootstrap security paths
- **Paths**: `src/**/auth/**`, `src/agents/auth-profiles/**`, `src/gateway/server/ws-connection/**`, `src/gateway/server-http.ts`, `src/**/secrets*/**`, `src/agents/sandbox/**`
- **Severity**: critical
- **Reason**: Small logic regressions can weaken authentication, identity/session boundaries, secret handling, or sandbox protections in ways static checks miss.

## Patch parsing and edit-approval guardrails
- **Paths**: `src/agents/apply-patch*.ts`, `src/agents/apply-patch-paths.ts`, `src/agents/plan-mode/accept-edits-gate.ts`, `src/agents/pi-tools.before-tool-call*.ts`
- **Severity**: critical
- **Reason**: Parser or gate drift can let unsafe edits bypass path protections and approval controls.

## Session locking and transcript persistence
- **Paths**: `src/**/session*lock*`, `src/**/acquireSessionWriteLock*`, `src/config/sessions/**`, `src/**/persist*transcript*`
- **Severity**: high
- **Reason**: Concurrency/fencing bugs can corrupt session state, lose writes, or produce takeover/deadlock behavior not reproduced in unit tests.

## Attachment, media offload, and TTS sanitization
- **Paths**: `src/gateway/**/chat-attachments*`, `src/gateway/**/managed-image*`, `src/auto-reply/reply/agent-runner-payloads.ts`, `src/auto-reply/reply/reply-media-paths.ts`, `extensions/speech-core/**`, `src/shared/text/emotion-tags.ts`
- **Severity**: high
- **Reason**: Ordering/sanitization mistakes can leak sensitive content, trigger unnecessary paid calls, or produce unsafe user-visible speech/media output.

## Multi-account channel isolation paths
- **Paths**: `extensions/wecom/**`, `extensions/whatsapp/**`, `extensions/matrix/**`, `extensions/telegram/**`
- **Severity**: critical
- **Reason**: Account/thread context errors can cross tenant boundaries, misattribute messages, or break dedupe/retry guarantees.

## CI/workflow and release automation paths
- **Paths**: `.github/workflows/**`, `.github/actions/**`, `scripts/ci-*.mjs`, `scripts/lib/*ci*`, `scripts/pre-commit/**`, `scripts/*release*`, `scripts/*publish*`
- **Severity**: high
- **Reason**: Changes can silently alter security checks, required test coverage, token usage, or release correctness while CI appears green.

## Provider request-shaping and runtime model/auth contracts
- **Paths**: `extensions/openai/**`, `extensions/deepseek/**`, `extensions/**/stream*.ts`, `src/plugin-sdk/provider-stream-shared.ts`, `src/agents/model-auth.ts`, `src/agents/model-provider-auth.ts`
- **Severity**: high
- **Reason**: Minor contract changes can break live provider compatibility or route credentials/models incorrectly despite local tests passing.

## Instructions
- Human review is required when a change alters fail-open versus fail-closed behavior in auth, delivery, hooks, or policy enforcement.
- Human review is required when changes make errors/logs more or less detailed to ensure sensitive data protection and operational debuggability remain balanced.
- Human review is required when changes affect whether messages/notices are posted externally, suppressed, deduplicated, or routed through hooks.
- Human review is required when retry tiers, timeout thresholds, restart/recovery ordering, or cleanup windows change because user-visible behavior may shift under failure.
- Human review is required for changes to public SDK/API/schema/command behavior to assess migration and backward-compatibility impact beyond passing tests.
- Human review is required when security fallbacks, trusted-config assumptions, permissions, cross-repo dispatch scope, or data-access boundaries are expanded or relaxed.
- Human review is required to approve refactor-only or conflict-resolution changes that introduce unrelated churn or deferred-risk decisions.
- Human review is required when PR claims exceed demonstrated test/runtime proof (including inherited red CI or partial-environment validation).
