# Aro current-direction note

> **Snapshot: 2026-12-30.** Future-reference context, not an approved
> implementation plan. Later specs, decisions, and executable evidence take
> precedence. Keep this note short and update it only when the direction
> materially changes.

## Decisions

- **Aro means Agent Roster Orchestrator** and is a platform, not a feature of
  one editor.
- The product is **platform-first and GUI-first**. A CLI is a last resort for
  diagnostics, development, or automation—not the daily interface.
- **VS Code is one possible host**, not the platform boundary or source of truth.
- Prefer the **GitHub Copilot SDK/canonical Copilot harness** when validated by
  supported APIs and real evidence; do not substitute `vscode.lm`, Chat command
  markers, or a mock harness.
- Keep host UI, Aro policy/routing, and Copilot session/model/tool execution as
  distinct responsibilities.
- Add no implementation mocks, legacy bridges, compatibility shims, or large
  multi-repository ecosystem before a concrete need is demonstrated and
  specified.
- Do not call a change “rollback” unless the exact operation and its limits are
  known. Compensation is a separately approved inverse operation; it restores
  only the exact prior state from the exact expected post-state and must never
  overwrite later changes.

## Proposals

- Aro should own roster/routing policy, approvals, GUI state, and audit; the
  validated Copilot harness should authoritatively own sessions and tool
  execution.
- One eventual MVP is: in a disposable workspace, route a GUI request to one
  active `Implementer`, propose an immutable hash-bound replacement of
  `fixtures/copilot-marker.ts`, require exact-scope approval, run it through a
  real Copilot SDK session, verify the target hash, and reconcile ambiguous
  outcomes without replay. An inverse proposal may restore the preimage only
  while the target still matches the forward postimage.

## Open questions

- Which Copilot SDK authentication methods are officially supported for an
  interactive host and for automated tests?
- What supported session create/resume/observe/terminate behavior and durable
  state can be relied on across host/process restarts?
- Can Aro obtain the concrete pre-execution tool scope, approval boundary,
  correlation identifiers, ordered events, cancellation semantics, and
  authoritative reconciliation needed by the MVP?
- How should an outcome that may have executed be represented when transport
  or process evidence is incomplete?

## Lessons from `aro-evolution`

The prior effort failed when it behaved like a **UI mirror around Copilot
sessions instead of an authoritative session-integrated orchestrator**. Aro
must not invent session/tool state, translate unknown outcomes into success,
or blur UI presentation with execution authority.

## Current state and next start

- `aro-specs` holds platform/spec plans; `aro-vscode` is reserved for a future
  VS Code host adapter.
- Platform planning was moved to `aro-specs`. Neither repository is currently
  an active implementation.
- At the next conversation, start with the
  [POC plan](poc-plan.md), [architecture boundaries](architecture.md), and
  [Copilot integration questions](copilot-integration-spike.md). Reconfirm this
  snapshot, select one unanswered gate, and require repeatable evidence before
  approving implementation.
