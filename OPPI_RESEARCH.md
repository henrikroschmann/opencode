# Oppi-inspired OpenCode research

Status: proposed experiments (no runtime changes yet)  
Baseline: OpenCode 2.7.0, `736689f25066cf26e09cb91fa50cc3465b00b46f` (fork's `dev` on 2026-12-31).

## Objective

Improve real repository task completion for locally hosted coding/reasoning models on a single 24 GB GPU, while preserving OpenCode's session durability, permissions, model/provider support, MCP, tools and interactive workflow. Optimize **verified outcomes per token and per minute**, not just prompt size. Keep each experiment reversible and independently measurable. This is not a Pi port or a rewrite of the OpenCode runner.

Reference: [Hugging Face Oppi](https://github.com/huggingface/oppi/blob/main/README.md) and its [release analysis](https://huggingface.co/blog/harness-hub/introducing-oppi-a-pi-plugin-optimized-for-the-har). Oppi's changes target Pi and were informed by benchmark trajectories; their improvements do not establish the same effect in OpenCode or on unseen local-model tasks. Reimplement ideas against OpenCode's contracts; do not copy code without reviewing its license/attribution requirements.

## Baseline audit

Source inspection, not execution evidence. Verify provider-facing requests before implementing anything.

| Oppi technique | OpenCode baseline finding | Decision |
|---|---|---|
| Head + tail and recoverable output | `packages/core/src/shell.ts` terminal capture already uses `ToolOutput.keepEnds`, complete backing file and cut note; registry also bounds canonical content. The tool-local AGENTS guide's tail-only statement appears stale. | Do not duplicate. Establish baseline; optionally compare 1/3 head + 2/3 tail only if evidence favors it. |
| Timeout and background survival | `tool/plugin/shell.ts` already defaults to a 120-second foreground wait, can background commands, gives completion notifications and avoids polling. Code Mode has distinct stop-on-timeout semantics. `shell/result.ts` includes exit and recovery notices. | Test behavior, do not transplant process-group or cancellation logic. |
| Image identity | `tool/plugin/read.ts` includes a path and MIME in successful model-facing media reads. | Keep, test multimodal and text-only provider compatibility. |
| Edit feedback | `tool/plugin/edit.ts` returns a short success and file-diff metadata; `tool/plugin/file-diff.ts` computes a bounded diff. Tool spec separates metadata from provider content; `session/model-request.ts` strips stored request metadata. | First candidate: give the model a bounded, permission-checked summary of the actual committed edit. Verify request capture first. |
| Actionable errors | Existing edit errors cover ambiguity and fuzzy-matching hints, and read permission gates the file snippets. Registry rejects invalid arguments explicitly. | Keep existing behavior. Measure failure traces before proposing narrowly scoped normalization. |
| Progress frames | Shell captures raw bytes to disk and reads bounded output. No cleanup is established by this inspection. | Investigate model-facing carriage-return/ANSI progress compaction without altering raw output. |
| Lean prompt and schemas | `session/system-prompt.ts`, runner prompt, `session/model-request.ts`, and `tool/model-policy.ts` already separate the system prompt and tool policy. Code Mode changes the effective tool surface. | Capture prompt/token composition, shorten redundant model guidance only in a controlled opt-in profile. |
| Multi-edit/argument aliases | OpenCode edit has exact matching, replaceAll, serialized writes and strict schemas; Code Mode is a separate execution interface. | Defer new schemas and aliases until invalid calls/repeated edits demonstrably waste steps. No arbitrary coercion. |
| Suppress streaming tool events | OpenCode has interactive/remote consumers and durable completion. | Do not globally disable streaming or alter the protocol; measure costs first. |

Paths beginning `tool/` or `shell/` in this table are under `packages/core/src/`. Also see `specs/v2/tools.md` and `packages/core/src/tool/AGENTS.md`.

## Work packages

### M0 — Reproducible baseline (first implementation)

- Pin model weights/quantization, inference server and settings, OpenCode commit, workspace snapshot, prompt, context window, generation budget, sampling, tool mode, permissions, and task deadline. Record cold/warm cache separately. Use the same exact provider/server for each paired comparison, including the model's native tool/reasoning format.
- Capture actual provider-bound messages, tool-schema tokens, result tokens, cache behavior where reported, completion tokens, invalid tool calls, repeated reads after edits, time to completion, and independently verified success. Redact secrets and keep source/prompts from private repos out of public artifacts.
- Build a small fixed development suite and a separate frozen holdout suite; include multi-file bug fixes, failed builds/tests, repository navigation, refactors, long tool output, and a service/background task. Use tiny synthetic fixtures for behavioral checks and representative authorized repositories for evaluation. Use fresh worktrees and paired repeats; do not tune against the holdout.
- Compare stock OpenCode, then one flag at a time, then the best combined profile. Oppi/Pi as an optional reference comparison, not a requirement or substitute for OpenCode ablation.
- Pin Code Mode on/off per cohort: a tool/schema change can be masked or amplified by Code Mode. Measure both before generalizing.

### M1 — Model-facing edit receipts

Proposed opt-in flag: `oppi_edit_receipt`.

Use the existing final, post-formatting diff rather than computing a second independent diff or rereading the file unnecessarily. Return the success summary and a small bounded changed-lines receipt to the model, with the path and an explicit omission marker. Prototype an approximately 3,000 character cap (including markers); do not treat Oppi's limit as an optimal value for OpenCode.

- Start with the edit tool; leave write/patch and structured machine output unchanged until their contracts are audited.
- **Security gate:** a diff may expose deleted or contextual source that the caller cannot read. Require the existing read permission to allow revealing it (including aliases and invocation context); otherwise return the original success receipt. Do not trigger a new permission prompt just for optional feedback. Do not expose denied paths, raw secrets, or new unbounded content.
- Preserve original file metadata and permission/authorization order, file mutation locking, formatter semantics and cancellation. Do not duplicate the UI diff or change the output schema without an explicit justification.
- Check normal edit, formatter change, large diff, multiple matches, denied read, denied write, concurrent edit and cancellation. Compare success rate and re-reads on the paired task suite.

### M2 — Compact shell display

Proposed opt-in flag: `oppi_shell_progress`.

First reproduce token-heavy progress output and trace where it reaches the provider. If warranted, normalize transient progress frames in the model-facing preview, not raw process bytes, output file, cursor protocol or Code Mode machine value. Preserve meaningful line breaks, CRLF, diagnostics, UTF-8 boundaries, omission markers and exit notices. Do not blindly strip carriage returns or escape sequences if their semantics are unknown. Never change tool output into instructions trusted by the runner.

Test synthetic progress plus compile error, ordinary CRLF, terminal escape sequences, long single lines, remote output, timeout and interrupted capture. Investigate whether compaction before byte budgeting is needed to preserve diagnostics without unbounded reads. If there is no measurable waste, do not ship it.

### M3 — Lean local-model prompt profile

Proposed opt-in flag: `oppi_lean_prompt`.

Measure static overhead from the actual request. Reduce repeated guidance in the default agent prompt or model-facing tool descriptions, not user/project AGENTS instructions, selected agent instructions, permissions or tool availability. Keep accurate tool names and supported arguments; preserve provider system roles, reasoning replay, cache prefix behavior, project instructions, compaction, MCP and multimodal messages. Do not add a blanket no-questions instruction to interactive sessions. Use the existing session/model-request path; no parallel agent loop. If changing tool exposure is needed, handle it as a separate experiment and respect the model-policy maintenance requirements.

### M4 — Compatibility repairs (evidence-gated)

Inspect model tool-call failure traces. Consider explicit, deterministic operation-scoped aliases only where repeated failures justify them. Canonical and alias values that conflict must fail; unknown tool names and invalid arguments must not execute. Normalize before permission evaluation using the existing canonical schema and resolved resources; do not broaden privilege. Consider multi-edit separately with atomicity, conflict and formatter semantics specified first. Do not change global runtime decoding or background process ownership simply to match Oppi.

### Later — Context engineering

A separate optional context-selection layer may be worth researching once the tool/prompt experiments have a trustworthy baseline. Keep it independent of the Oppi changes and compare it with native OpenCode compaction. Preserve original durable history and keep source-of-truth files retrievable. Never drop user constraints, authorization requirements or unresolved verification evidence. No external service dependency is required for M0–M3.

## Architecture and release gates

- Follow root and local AGENTS instructions. Add experimental keys to `packages/schema/src/config/flag.ts` as **opt-in-only**, read with `Flag.enabled`, and keep default behavior unchanged. Proposed names above are not implemented. Enable flags explicitly (not through `all`).
- Preserve registry canonical content, bounded metadata, execute.after normalization, leaf permissions, typed errors, interrupts, one durable model step per call, session replay and restart semantics. No modifications to upstream `dev` until deliberately reviewed.
- Use small independent commits. Follow package testing instructions: read the matching skill before adding tests, use throwaway behavior checks during iteration, run package-level tests from the relevant directory, and run root `bun run check` before a PR. Permanent core tests need user approval unless clearly warranted by a security boundary or public contract.
- Acceptance: default-off behavior is equivalent to baseline; no permission, cancellation, lifecycle, replay or protocol regression; less token/latency cost and/or more verified successes on the frozen holdout, with failures disclosed. A lower token count alone is not a win. Record task-level paired outcomes and distributions rather than a single cherry-picked benchmark.
- Rollback: disable each flag independently; keep the baseline commit available.

## Initial milestone checklist

- [x] Pin fork baseline and inspect relevant OpenCode v2 seams.
- [x] Identify Oppi ideas already implemented and avoid duplicate changes.
- [ ] Execute baseline and establish evaluation fixtures and metrics.
- [ ] Implement and verify the opt-in edit receipt.
- [ ] Evaluate shell-progress compaction and lean prompt separately.
- [ ] Report paired holdout results; decide whether to promote the combined profile.

No runtime behavior or tests have been changed by this document.
