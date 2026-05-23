# Review Policies

## Plugin runtime, registry, and hook lifecycle
- **Paths**: `src/plugins/**`, `src/gateway/server-methods/plugin-host-hooks.ts`, `src/agents/tools-effective-inventory.ts`
- **Severity**: critical
- **Reason**: Changes can silently alter authorization, liveness, side-effect gating, and cross-plugin boundaries in ways tests may miss.

## Trusted policy and tool-parameter evaluation
- **Paths**: `src/plugins/trusted-tool-policy.ts`, `src/plugins/host-tool-param-parsers.ts`, `src/agents/pi-tools.before-tool-call*`, `src/agents/apply-patch-paths.ts`
- **Severity**: critical
- **Reason**: Parser or context-threading drift can create policy bypasses where reviewed inputs differ from executed targets.

## Gateway authorization and session-action contracts
- **Paths**: `src/gateway/**`, `src/plugins/contracts/session-actions.contract.test.ts`, `src/gateway/method-scopes*`
- **Severity**: critical
- **Reason**: Small scope or error-shape regressions can over-grant access or misclassify failures at security boundaries.

## Attachment validation and outbound channel delivery
- **Paths**: `src/plugins/host-hook-workflow.ts`, `src/infra/outbound/**`, `extensions/telegram/src/**`, `extensions/matrix/src/**`, `extensions/discord/src/**`
- **Severity**: high
- **Reason**: Subtle routing/validation mistakes can leak local paths, mis-thread messages, or lose user-visible delivery outcomes.

## Session store projection, pruning, and locking
- **Paths**: `src/config/sessions/**`, `src/plugins/host-hook-state.ts`, `src/plugins/host-hook-cleanup.ts`, `src/**/session*`, `src/**/restart-recovery*`
- **Severity**: critical
- **Reason**: Filesystem/path and concurrency mistakes can delete wrong data, corrupt state, or strand pending deliveries under runtime races.

## Speech, emotion sanitization, and auto-reply routing
- **Paths**: `extensions/speech-core/**`, `src/shared/text/emotion-tags.ts`, `src/auto-reply/**`, `src/gateway/server-chat*`
- **Severity**: high
- **Reason**: Small logic changes can leak hidden tags or alter user-visible/audio behavior across providers and modes.

## Docker and deployment supply-chain surfaces
- **Paths**: `Dockerfile`, `docker/**`
- **Severity**: critical
- **Reason**: Edits can remove hardening or reproducibility guarantees and introduce runtime TLS/deployment failures not caught by linters.

## CI workflow routing and secret hydration
- **Paths**: `.github/workflows/**`, `.github/actions/**`, `scripts/ci-*`, `scripts/lib/*ci*`, `ci*.yml`
- **Severity**: critical
- **Reason**: Routing or credential-flow mistakes can silently skip checks or expose secrets while pipelines still appear green.

## Auth, secrets, and profile-boundary logic
- **Paths**: `src/gateway/server-http.ts`, `src/gateway/control-ui.ts`, `src/cli/**/secrets*.ts`, `src/commands/models/auth*.ts`, `src/agents/auth-profiles/**`, `src/**/auth*.ts`, `ui/src/ui/**`
- **Severity**: critical
- **Reason**: Changes can weaken identity boundaries, leak credentials, or trigger unsafe irreversible migrations despite passing tests.

## Provider and channel integration runtime behavior
- **Paths**: `extensions/openai/**`, `extensions/deepseek/**`, `extensions/imessage/**`, `extensions/telegram/**`, `extensions/matrix/**`, `src/infra/**/delivery*`, `src/**/ingress*`
- **Severity**: high
- **Reason**: Behavior depends on external APIs and timing; regressions may pass unit tests but fail in real integration scenarios.

## Instructions
- When a change adds, removes, or modifies a security mitigation or boundary, a human must evaluate plausible bypass paths and whether fail-open/fail-closed behavior is acceptable.
- When validation, fallback, or fast-path behavior changes, a human must judge backward-compatibility impact and the strictness-versus-availability tradeoff.
- When logging or returned error detail changes, a human must confirm diagnostics remain actionable without exposing sensitive information.
- When registry/session/job cleanup timing or ownership logic changes, a human must evaluate leak-prevention benefits against risk of deleting still-live state.
- When emotion/directive/tool-payload sanitization behavior changes, a human must verify intended text fidelity and user-facing behavior are preserved.
- When caching or short-circuit paths are added/changed, a human must assess stale-data, tamper-resistance, and retry-semantic risks under real drift conditions.
- When progress/status emission or suppression rules change, a human must confirm channel privacy and observability expectations are still met.
- When a PR claims real-world integration or UX behavior changes, a human must confirm the provided proof matches the exact scope of the claim.
- When CI routing, gating, retries, or continue-on-error behavior changes, a human must verify check coverage remains intentional and failure modes are acceptable.
- When auth/profile/session-reuse invalidation rules change, a human must verify boundaries still protect account separation without unnecessary resets.
- When message delivery suppression, retry, timeout, or fallback behavior changes, a human must confirm reliability, privacy, and user-visible semantics remain acceptable.
- When config/API/docs semantics or security-boundary framing changes, a human must confirm the contract is intentional, supported, and not overpromised.
