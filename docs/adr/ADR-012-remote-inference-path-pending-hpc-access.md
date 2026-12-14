# ADR-012: Remote-inference path for OTel 2.0, pending institutional HPC access

## Status

Proposed — still to be discussed with the thesis advisors. This ADR commits to an architecture (a swappable inference-provider boundary), not to any single inference provider. No provider named below is adopted; each is recorded with its real, current status.

## Date

2026-10-17

## Context

HARNESS6G's conceptual architecture (the proposal's own Chapter 4) requires an engineering harness that coordinates task specification, generation-environment setup, candidate generation by a specialized telecom-trained model, controlled execution, functional testing, feedback, correction, benchmarking, and a protected final assessment. That chapter defines *roles and responsibilities* — it does not commit to any specific inference provider, model, or API. No part of this ADR revisits or narrows that conceptual architecture.

As of this ADR, nothing in this repository connects to any specialized model: `src/radio_scheduler/harness6g/` runs exclusively in demo/replay mode (fixed, hand-written candidate fixtures, never a live model call), and Delivery C's baseline (`src/radio_scheduler/baseline/`) exercises only a general-purpose coding agent (Claude Code) invoked as a local CLI subprocess, never over a network inference API. A directed audit (2026-10-09) confirmed zero prior repository mentions of any specific third-party inference API; "OTel 2.0" appears only as a named example of a not-yet-qualified specialized model in `docs/design.md`, `docs/proposal-traceability.md`, `src/radio_scheduler/harness6g/README.md`, and `docs/CHECKPOINT.md`.

**The real, current situation (as clarified by the researcher after this ADR's first draft):**

- OTel 2.0 is already available locally (the researcher's own machine), but **does not run there** — the cause (hardware/resource limitation vs. a fixable configuration/dependency issue) has not been diagnosed and is explicitly left open by this ADR, not assumed to be a hardware dead end.
- An institutional HPC (High-Performance Computing) allocation is **expected soon**, but is not yet available and has no confirmed date, capacity, or access policy.
- A hosted third-party inference API (an example named "Featherless" surfaced in an earlier draft of this ADR) was floated only as a possible stopgap bridge while the two options above are unavailable — not as a vetted or confirmed choice. Its exact provenance in this project's own planning is itself unclear (a directed trace found it introduced in a single conversational instruction, not in any prior repository artifact or a confirmed sourcing decision), so this ADR does not name a specific third-party API as adopted, or even as the leading candidate. It is recorded here only as a *category* of option (any hosted inference API), to be revisited and named concretely only once actually evaluated.

**Motivation and urgency.** Development needs a concrete remote-inference path to begin exercising HARNESS6G's candidate-generation step end to end — without that, the harness's generation stage remains an untested abstraction. Because none of the three paths above is currently both available and confirmed, this ADR's useful contribution now is **not** "pick a provider," but **"build the boundary so that whichever path becomes real first can be plugged in without rewriting HARNESS6G's orchestration."** That boundary is this ADR's actual decision.

**A necessary distinction this ADR preserves:** the proposal's Chapter 4 (HARNESS6G's conceptual architecture: roles, responsibilities, data flow between generation/execution/evaluation) is not the same document as Chapter 5 (the evaluation methodology: protected test packages, acceptance criteria, how a terminal candidate is judged). This ADR touches neither directly — it is a decision about *the shape of the layer beneath Chapter 4's role definitions that will eventually reach a concrete inference backend*, orthogonal to Chapter 5's evaluation protocol. Whichever inference path is eventually used must not require rewriting Chapter 4's roles, Chapter 5's evaluation methodology, or HARNESS6G's own orchestration code — only a small provider-specific client.

## Decision

**No inference provider is adopted by this ADR.** What is decided is the architecture that keeps the eventual choice swappable and the honest status of each option under consideration.

1. **Separation preserved: Radio Scheduler vs. HARNESS6G vs. inference provider.** The Radio Scheduler (`domain`, `scenario_generator`, `scheduling_interface`, `reference_implementations`, `simulation_loop`, `benchmark`) remains the experimental environment and is untouched by this decision. HARNESS6G's coordination logic (`src/radio_scheduler/harness6g/`) is a distinct layer that *consumes* an inference provider but must never be rewritten to accommodate one specific provider's quirks. Any inference client — whether it eventually talks to an HPC-hosted OTel 2.0, a locally-fixed OTel 2.0 installation, or a third-party hosted API — belongs in its own subpackage, provisionally `src/radio_scheduler/inference_providers/`, never merged into `harness6g`'s own orchestration files, and never imported by the Radio Scheduler modules listed above (same one-way-dependency discipline ADR-011 already established for `harness6g` itself).

2. **Architecture independence from the provider.** The integration shape is a configuration object plus an invocation function of a fixed signature — `(prompt, context, timeout_seconds) -> InvocationResult`, reusing the `InvocationResult` type already defined in `src/radio_scheduler/baseline/runner.py` — so that HARNESS6G's orchestration calls an *injected callable*, never a specific provider's SDK, job-submission system, or request format directly. This mirrors the pattern `src/radio_scheduler/baseline/configuration.py` and `runner.py` already use for the Claude Code baseline, explicitly designed so a new configuration/invocation pair can be added "without changing task, interface, or evaluation criteria." The same shape fits an HPC job-submission client, a local-process client, or an HTTP API client equally — the eventual choice among the three options below only changes which concrete module implements that one function signature.

3. **Authentication/access credentials, whatever form they take (API key, HPC allocation token, SSH credentials), are read exclusively from environment variables or an equivalent out-of-band mechanism, never accepted as a function argument from outside the client module, never printed, logged, or serialized into any `evidence/*.json` record.** This applies uniformly regardless of which option below is eventually chosen.

4. **No new dependency is added by this ADR.** Any future client stays within this project's stdlib-only policy (ADR-004) unless a confirmed, concrete requirement (of whichever provider is eventually chosen) demonstrates otherwise — that would be its own follow-up ADR.

## Options under consideration (none adopted; each recorded with its real status)

| Option | Status | What would need to be true to proceed |
|---|---|---|
| **A. Institutional HPC** | Expected soon; not yet available. No confirmed date, capacity, or access policy. | Allocation granted; access/queueing/job-submission mechanism understood; confirmation OTel 2.0 can actually be deployed and run within that environment's constraints. |
| **B. Local execution of OTel 2.0** | Already attempted; currently fails. Root cause (hardware limitation vs. fixable configuration/dependency issue) not yet diagnosed. | A diagnosis of why it does not run today — this ADR does not assume the cause is unresolvable hardware, nor that it is a trivial fix; it is explicitly unknown until investigated. |
| **C. A hosted third-party inference API** (category only; no specific provider named or adopted) | Not vetted. No specific API's technical details, pricing, or availability have been confirmed. The one name floated earlier ("Featherless") entered this project's planning without a traceable, confirmed source and is not treated as a decision. | A specific provider identified and vetted (official documentation reviewed, pricing/availability/API details confirmed), only if options A and B remain unavailable for a timeframe that makes a stopgap worthwhile. |

Because of the architecture-independence decision above (point 2), whichever option becomes viable first is expected to require only one new configuration/invocation pair in `inference_providers/`, not a change to HARNESS6G's orchestration logic — that expectation is itself part of what this ADR commits to, and is listed in Validation criteria.

## Open items — not resolved by this ADR

- **For Option A:** HPC allocation timeline, capacity, access mechanism, and whether OTel 2.0's resource requirements fit that environment — all unconfirmed.
- **For Option B:** the actual cause of the local run failure — unconfirmed and undiagnosed by this ADR. (A follow-up investigation, not this document, is the right next step if Option B is to be pursued.)
- **For Option C:** no specific provider, endpoint, model identifier, payload format, authentication scheme, rate limit, pricing, or availability guarantee has been confirmed for any hosted third-party API. No provider name should be treated as decided until one is actually evaluated against these criteria.

## Risks

- **Option A (HPC):** timeline risk — "soon" is not a confirmed date; development may remain blocked on this path longer than expected. Institutional policy (allocation limits, queueing, acceptable-use rules) is unknown and could constrain how OTel 2.0 is actually run even once access exists.
- **Option B (local):** risk of spending diagnostic effort on a hardware limitation that cannot be resolved without a machine upgrade — this ADR explicitly does not presume this outcome, but it is a real possibility the researcher should weigh before investing significant time.
- **Option C (hosted API, whichever provider):** cost (likely a paid API, no budget approved), availability (third-party dependency outside this project's control), and reproducibility (a remotely hosted model's version/serving configuration may change over time without a visible version bump, in tension with this project's reproducibility commitments, e.g. `scenario_generator`'s seeded-determinism contract, ADR-007). An additional, project-management risk specific to this option: a provider name reaching this ADR without a confirmed source is itself a sign that this path needs more rigor before being treated as real, not less.

## Consequences

**Positive:**
- The architecture-independence decision (point 2) means development of HARNESS6G's candidate-generation step can proceed — building and testing the `inference_providers` boundary and a stubbed/fake invocation callable — without waiting for Option A, B, or C to be resolved.
- Reuses an already-proven pattern (`baseline/configuration.py` + `runner.py`) rather than inventing a new one, keeping the codebase consistent.
- Avoids prematurely anchoring the project to an unvetted provider (the specific risk that prompted this rewrite).

**Negative / deferred:**
- No code in this repository changes as a direct result of this ADR; the next concrete implementation step is limited to the provider-agnostic boundary (configuration/invocation shape, tests with a stubbed callable) — a real, working client for any of Options A/B/C still requires that option's own open items to be resolved first.
- This ADR does not tell the researcher which option to pursue next, or in what order — that remains an open decision (see Validation criteria and the final report's open-questions list).
- Resource/cost accounting beyond wall-clock timeout (tokens, request-rate, HPC job limits, monetary ceilings) is not modeled by `TaskSpec.StoppingPolicy`/`ResourcePolicy` today and is named here as necessary future work, not yet designed, and likely to look different depending on which option is eventually chosen.

## Validation criteria

- `src/radio_scheduler/inference_providers/`, once implemented, contains no import from `domain`, `scheduling_interface`, `reference_implementations`, `simulation_loop`, or `benchmark` reaching back into it (`grep -rl "inference_providers" src/radio_scheduler/domain src/radio_scheduler/scheduling_interface src/radio_scheduler/reference_implementations src/radio_scheduler/simulation_loop src/radio_scheduler/benchmark` returns nothing).
- Any credential (API key, HPC token, or equivalent) used in development or testing is read only from an environment variable or equivalent out-of-band mechanism, never appears in a committed file, test fixture, log, or `evidence/*.json` record.
- A future invocation function for whichever option is chosen first has a signature interchangeable with `default_invoke_claude_code`'s at every call site that currently accepts an injected `invoke_agent` callable, without modifying `run_baseline`'s or `run_harness6g`'s own source — demonstrating the architecture-independence claimed in point 2.
- No request to any real external provider (HPC job submission or hosted API) is made by any automated test; tests exercise a stubbed/fake invocation callable only (mirroring `tests/test_baseline.py`'s existing pattern).
- This ADR's status is revisited (accepted, superseded, or rejected) only after the thesis advisors have reviewed it and after at least one of Options A/B/C has a confirmed, concrete path forward — it must not be silently treated as final, and no specific provider should be named as "the" choice until this ADR (or a successor) is explicitly updated to reflect that.

## Related documents

- [`ADR-004`](ADR-004-implementation-language-and-tooling.md) — the stdlib-only policy this decision's scope stays within.
- [`ADR-011`](ADR-011-harness6g-namespace-and-boundary.md) — the one-way-dependency precedent this ADR extends to a future `inference_providers` subpackage.
- [`src/radio_scheduler/baseline/README.md`](../../src/radio_scheduler/baseline/README.md) and [`runner.py`](../../src/radio_scheduler/baseline/runner.py) — the existing configuration/invocation pattern this decision's shape mirrors.
- [`docs/design.md`](../design.md) §3 — HARNESS6G's architecture, which this ADR's provider-independence boundary sits beneath without altering.
- [`docs/proposal-traceability.md`](../proposal-traceability.md) — tracks "qualifying and connecting a specialized model (e.g. OTel 2.0)" as an open, decision-dependent item; this ADR records the boundary that any eventual path must satisfy, without closing the choice.
