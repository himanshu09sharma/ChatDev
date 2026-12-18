# ANALYSIS — ChatDev (v1 legacy + v2 "DevAll")

Product: ChatDev (OpenBMB) — "simulated software company" multi-agent framework, now a zero-code multi-agent orchestration platform
Clone root: `/Users/himanshu/work/GitHub/chatdev/`
Authorization: **static-only** (no install, no execution)

---

## 1. Repos cloned

| Item | ChatDev 2.0 (main, "DevAll") | ChatDev 1.0 (legacy) |
|---|---|---|
| URL | https://github.com/OpenBMB/ChatDev (branch `main`) | same repo, branch `chatdev1.0` |
| Commit | `4fb2db0ea90375ce1059f44fe03ffbd191a7a169` (2026-07-24 16:01:27 +0800) | `31fd994416a251ecdeb1f0a73c329271743bfb56` (2025-09-23 20:39:31 +0800) |
| Location | `/Users/himanshu/work/GitHub/chatdev/` | `/Users/himanshu/work/GitHub/chatdev/v1-legacy/` (git worktree of same clone) |
| License | Apache License 2.0 (`LICENSE`) | Apache License 2.0 |
| Size | ~303 MB on disk (incl. `assets/`, `docs/`, frontend `package-lock.json`); 192 Python files + Vue 3 frontend | 216 Python files |
| Entry points | `run.py` (CLI workflow runner), `server_main.py` (uvicorn server + Vue console) | `run.py` (CLI, `ChatChain`) |

v2 was released 2026-01-07 per `README.md` ("News"); v1 moved to the `chatdev1.0` branch for maintenance.

## 2. Architecture map

### ChatDev 2.0 (main)

A **YAML-defined graph engine** + FastAPI server + Vue 3 console. Role specialization moved from Python classes into YAML node configs.

- `entity/` — typed configuration layer. `entity/graph_config.py` (GraphConfig), `entity/configs/` (Node, EdgeLink, AgentConfig, per-node-type configs incl. `node/human.py` HumanConfig and retry config), `entity/messages.py` (Message/MessageRole), `entity/config_loader.py` (YAML loading + `${VAR}` substitution like `${COMMON_PROMPT}`, `${API_KEY}`).
- `workflow/` — the orchestration engine:
  - `workflow/graph.py` (860 lines) — `GraphExecutor`: owns memory/thinking managers, token tracker, cancel event, code workspace, cycle manager; dispatches node executors (`graph.py:52-103`).
  - `workflow/graph_manager.py`, `topology_builder.py`, `subgraph_loader.py` — graph construction/validation from YAML, reusable sub-graphs (`yaml_instance/subgraphs/`).
  - `workflow/executor/` — `dag_executor.py`, `cycle_executor.py`, `parallel_executor.py`, `dynamic_edge_executor.py`, `resource_manager.py` (concurrency limits per node type).
  - `workflow/runtime/` — `runtime_builder.py`, `execution_strategy.py` (`DagExecutionStrategy`, `CycleExecutionStrategy`, `MajorityVoteStrategy`), `result_archiver.py`.
  - `workflow/cycle_manager.py` — loop detection/bounding; `workflow/hooks/workspace_artifact.py` — artifact capture.
- `runtime/node/` — node types as **registry plugins** (`runtime/node/registry.py:register_node_type`); executors in `runtime/node/executor/`: `agent_executor.py` (LLM call + tenacity retry, see §3), `human_executor.py` (human-in-the-loop gate), `loop_counter_executor.py`, `loop_timer_executor.py`, `passthrough_executor.py`, `python_executor.py` (arbitrary python), `subgraph_executor.py`, `literal_executor.py`.
- `runtime/node/agent/` — agent internals: `memory/` (pluggable: `simple_memory.py`, `file_memory.py`, `blackboard_memory.py`, `mem0_memory.py`, `embedding.py`), `thinking/` (`self_reflection.py` — post-hoc reflection pass configured per node), `providers/`, `skills/`, `tool/`.
- `runtime/edge/` — edge semantics: `conditions/` (`keyword_manager.py`, `function_manager.py`, `builtin_types.py`) and `processors/` (`regex_processor.py`, `function_processor.py`) — edges carry data transforms and routing conditions.
- `yaml_instance/` — **45 ready-made workflow YAMLs**, incl. `ChatDev_v1.yaml` (the classic software company re-implemented as a graph), `demo_human.yaml` (human gate), `demo_majority_voting.yaml`, `demo_sub_graph.yaml`, `deep_research_v1.yaml`, MACNet variants. `yaml_template/design.yaml` is the authoring template.
- `functions/`, `tools/` — callable tool registry (file ops `save_file`, `apply_text_edits`, `read_file_segment`; `uv_related:All` runner) referenced from YAML `tooling` blocks.
- `server/` — FastAPI app: `server/app.py`, routes for `execute.py`/`execute_sync.py` (workflow runs), `workflows.py` (CRUD of YAML graphs), `sessions.py`, `websocket.py` (live execution streaming), `artifacts.py`, `batch.py`; services for session/artifact/websocket management; `utils/human_prompt.py` (`HumanPromptService`, `CliPromptChannel`) connects human nodes to CLI or web UI.
- `frontend/` — Vue 3 + Vite console: `frontend/src/pages/WorkflowWorkbench.vue` (graph editor), `WorkflowView.vue`, `BatchRunView.vue`, `LaunchView.vue`; `components/WorkflowNode.vue`/`WorkflowEdge.vue`/`StartNode.vue`; `router/index.js`; i18n in `locales/`.
- `check/` — `check_yaml.py`, `check_workflow.py`, `check.py`: static validation of workflow YAML before execution (used by `run.py` via `load_config`).
- `schema_registry/` — node-type JSON schemas exposed to the frontend for form generation (`server/config_schema_router.py`, `runtime/bootstrap/schema.py:ensure_schema_registry_populated`).

### ChatDev 1.0 (`v1-legacy/`)

Python-class SOP: chat-chain of role-play seminars.

- `run.py` — CLI; loads 3 JSON configs from `CompanyConfig/<name>/` (`run.py:36-50`), builds `ChatChain`.
- `chatdev/chat_chain.py` (365 lines) — `ChatChain`: reads `ChatChainConfig.json` (`chain` array of phases, `recruitments` roster, flags), instantiates every `SimplePhase` from `chatdev/phase.py` by name via `getattr` (`chat_chain.py:103-114`), executes `execute_chain()` sequentially (`chat_chain.py:157-164`). Composed phases (loops) resolved from `chatdev/composed_phase.py` with `cycleNum` (`chat_chain.py:143-155`).
- `chatdev/phase.py` (652 lines) — `Phase` ABC: `chatting()` runs a two-agent `RolePlaying` seminar (CAMEL framework, `camel/agents/`) with `chat_turn_limit` (default 10), termination on `<INFO>` marker or `terminated` flag, optional **self-reflection** phase (CEO↔Counselor distills a conclusion when the seminar ended without `<INFO>`, `phase.py:186-243`), `max_retries = 3` (`phase.py:42`). Concrete phases: `DemandAnalysis`, `LanguageChoose`, `Coding`, `CodeComplete`, `CodeReviewComment`, `CodeReviewModification`, `CodeReviewHuman` (human gate, `phase.py:478+`), `TestErrorSummary`, `TestModification`, `EnvironmentDoc`, `Manual`. Each implements `update_phase_env` (pull from shared env → fill prompt placeholders) and `update_chat_env` (write conclusion back).
- `chatdev/composed_phase.py` — `ComposedPhase` ABC: runs its `Composition` list up to `cycleNum` times with early-exit hooks (e.g. `CodeReview` loops Comment→Modification ×3; `Test` loops ErrorSummary→Modification ×3).
- `chatdev/chat_env.py` — `ChatEnv`: the **shared mutable environment** = `env_dict` (task, modality, language, ideas, review_comments, error_summary, test_reports…) + `Codes` + `Documents` + `Roster` + `Memory`. Artifact handoff is `update_phase_env`/`update_chat_env` pairs mutating this dict. `exist_bugs()` actually **runs the generated software** (`subprocess.Popen("python3 main.py")`, 3-second window, kills the process group, parses stderr for "Traceback", `chat_env.py:107-156`).
- `chatdev/codes.py`, `documents.py`, `roster.py` — artifact containers (code files, manuals/requirements, employee list).
- `CompanyConfig/Default/` — the SOP as data: `ChatChainConfig.json` (phase order + loop counts + recruitments), `PhaseConfig.json` (per-phase `assistant_role_name`/`user_role_name` + full prompt text with `{task}`/`{modality}` placeholders and `<INFO>` termination protocol), `RoleConfig.json` (role prompts). Variants: `Art/`, `Human/`, `Incremental/`.
- `camel/` — vendored/trimmed CAMEL-AI role-playing framework (`RolePlaying`, `ChatAgent`, model backends, prompts).
- `ecl/` — Experiential Co-Learning memory module.
- `visualizer/` — replay UI for run logs.

## 3. Core flows

All flows **[static]**.

1. **v1: requirement → chat-chain → software** `[static]`
   `run.py` → `ChatChain.__init__` loads 3 JSON configs, instantiates phases (`chat_chain.py:103-114`) → `pre_processing()` creates `WareHouse/<project>_<org>_<ts>/` dir (`chat_chain.py:185-240`) → `make_recruitment()` fills roster → `execute_chain()` walks `ChatChainConfig.json:chain`: DemandAnalysis (CEO↔CPO decide modality) → LanguageChoose (CEO↔CTO) → Coding (CTO→Programmer, single turn) → CodeCompleteAll (×10 loop) → CodeReview (Comment→Modification ×3) → Test (ErrorSummary→Modification ×3) → EnvironmentDoc → Manual. Each phase: `update_phase_env` reads `ChatEnv.env_dict` + codes, `chatting()` runs the seminar, conclusion string (`<INFO>`-stripped) is written back via `update_chat_env`. **Artifacts pass through the shared `ChatEnv` dict and `Codes` container**, never message-to-message.

2. **v1: test loop with real execution** `[static]`
   `TestErrorSummary.update_phase_env` calls `chat_env.exist_bugs()` which shell-runs the generated `main.py`, captures the traceback (`chat_env.py:107-156`), auto-installs missing modules on `ModuleNotFoundError` (`phase.py:564-567`); the report + codes go into the prompt, `TestModification` rewrites code; loop repeats `cycleNum=3` times. Retry = fixed loop count, not error-driven — it iterates even when clean unless the composed phase early-exits.

3. **v2: YAML graph → executor → workspace artifacts** `[static]`
   `run.py` → `ensure_schema_registry_populated()` → `check.check.load_config` validates YAML → `GraphContext`/`GraphExecutor` (`workflow/graph.py:52-103`) → `RuntimeBuilder` wires tools/memory/logging → strategy (`Dag`/`Cycle`/`MajorityVote`) walks nodes; each node's executor from `NodeExecutorFactory`. In `yaml_instance/ChatDev_v1.yaml` the v1 company is re-encoded as ~27 nodes: agent nodes (`Programmer Coding`, `Code Reviewer`, `Software Test Engineer`, CEO…), `loop_counter` nodes (`max_iterations: 5` for code-complete, `3` for test), `passthrough` nodes (`USER`, `PSEUDO`, `FINAL`), and `prompt` nodes. Edges declare `trigger`, `condition` (e.g. keyword `any: [<INFO>]` gates exit to `PSEUDO`, `ChatDev_v1.yaml:709-716`), `carry_data` (payload forwarding), `keep_message`, `clear_context`.

4. **v2: human approval gate + retry** `[static]`
   A `type: human` node (`yaml_instance/demo_human.yaml:29-32`) executes via `HumanNodeExecutor.execute` (`runtime/node/executor/human_executor.py:17-49`): flattens inputs to text, calls `HumanPromptService.request(node.id, description, inputs=...)` — resolved by `utils/human_prompt.py:resolve_prompt_channel` to CLI or websocket UI — and returns the human's text as a `MessageRole.USER` message to downstream nodes. Agent retries: `agent_executor.py:357-428` resolves per-node `AgentRetryConfig` (YAML `retry:` field) into tenacity `Retrying` with `stop_after_attempt(max_attempts)`, random-exponential wait, and exception-filtered retry conditions.

## 4. Run evidence

**not run: static-only.** Authorization level was static-only; nothing was installed or executed. All claims are read from source at commits `4fb2db0` (main) and `31fd994` (chatdev1.0).

## 5. Risks & notable findings

- **v1 runs untrusted generated code on the host**: `ChatEnv.exist_bugs()` shell-executes LLM-written `main.py` with the user's environment, and `fix_module_not_found_error` pip-installs whatever the traceback names (`chat_env.py:75-107`). By design, but a real supply-chain/sandboxing hazard. v2 carries the same risk via `uv_related:All` tooling in agent nodes.
- **v1 control flow depends on a literal string protocol**: phase termination and gating rely on the model emitting `<INFO> ...`; `seminar_conclusion.split("<INFO>")[-1]` (`phase.py:186`) silently accepts garbage if the marker is missing and no reflection fires. `need_reflect` is the only fallback.
- **v1 retry is coarse**: `max_retries = 3` exists on `Phase` (`phase.py:42`) but phase loops repeat fixed `cycleNum` counts regardless of convergence quality; there's no semantic check that "modification" actually fixed the bug — the next `exist_bugs()` run is the check.
- **v1 shared-dict coupling**: `ChatEnv.env_dict` keys (`review_comments`, `error_summary`, …) are written/read by string key across `phase.py` classes; no schema — a phase reading a key an earlier phase skipped fails at prompt-format time, not at config time.
- **v2 condition gating is keyword-matching on LLM output** (`runtime/edge/conditions/keyword_manager.py`; e.g. `<INFO>` keyword edges in `ChatDev_v1.yaml:709-716`) — the same brittle protocol, now declarative. Loop bounds (`loop_counter max_iterations`) are the safety net.
- **v2 `python_executor.py` + function tools** execute arbitrary code from YAML config — fine for local use, but a YAML workflow is effectively executable code; treat imported workflows as untrusted.
- **Hardcoded/external endpoints**: v2 YAML defaults to `${BASE_URL}`/`${API_KEY}` env substitution (no keys in repo — clean); v1 `camel/model_backend.py` targets OpenAI API; SaaS links in README (`chatdev.modelbest.cn`). No secrets found in either branch (placeholders only).
- **Hygiene**: Apache-2.0 (permissive, NOTICE-friendly). No `postinstall` hooks in `package.json`/`frontend/package.json`. `Dockerfile`, `compose.yml`, `Makefile` present in v2. v1 vendors CAMEL code under `camel/` (Apache-2.0, CAMEL-AI.org attribution in headers). Repo is heavy (303 MB) mostly due to `assets/` media.
- **v1/v2 drift**: v2's `ChatDev_v1.yaml` is a *re-implementation* of the v1 chain, not a port of its semantics (e.g. phases become prompt+agent node pairs; seminar two-agent dialogue becomes chained single-agent calls with carry_data). Behavior parity is not guaranteed anywhere in code.

## 6. Confidence & gaps

- High confidence: v1 chat-chain sequencing, `<INFO>` protocol, ChatEnv artifact passing, `exist_bugs` execution; v2 node/edge/registry/executor architecture, human node, retry policy — all read directly.
- Medium confidence: v2 `GraphExecutor` internals (860 lines, read selectively — cancellation, memory wiring confirmed; full edge-evaluation order not traced line-by-line), Vue console internals (structure mapped; components not read in depth).
- Not examined: `mcp_example/`, MACNet/`puppeteer` branches (out of scope), `ecl/` memory algorithm details, frontend test coverage; neither version's test suites were run (static-only).

## 7. Borrow-worthy for CommandDeck

1. **SOP-as-config, not code** (v1: `CompanyConfig/Default/ChatChainConfig.json` + `PhaseConfig.json` + `RoleConfig.json`; v2: `yaml_instance/ChatDev_v1.yaml`, `yaml_template/design.yaml`): the entire company procedure — phase order, loop counts, roster, per-phase prompts with typed placeholders (`{task}`, `{modality}`, `{codes}`) — lives in editable data. CommandDeck's ten roles and their phase gates should be a version-controlled workflow file, letting teams evolve process without touching the engine. v2 additionally ships a **validator** (`check/check_yaml.py`, `check/check_workflow.py`) — validate the workflow before running it.
2. **Explicit handoff contract per phase** (v1 `phase.py`: every `Phase` implements `update_phase_env` (env → prompt placeholders) and `update_chat_env` (conclusion → env); e.g. `CodeReviewComment` writes `env_dict['review_comments']` consumed by `CodeReviewModification`, `phase.py:442-475`): the two-method pattern makes artifact handoffs greppable and testable. In CommandDeck, make each gate declare typed inputs/outputs the same way — but use a typed schema (pydantic) instead of v1's string-keyed dict.
3. **Loop-with-counter as first-class gate** (v2 `runtime/node/executor/loop_counter_executor.py`, `workflow/cycle_manager.py`; YAML `max_iterations: 5`/`reset_on_emit`; v1 `cycleNum` in `ChatChainConfig.json`): bounded review/test cycles are config, not code. Pair with v2's edge **conditions** (`runtime/edge/conditions/keyword_manager.py`) so the loop exits on a predicate ("approved", "tests pass") rather than always burning N iterations.
4. **Human node as a workflow primitive** (v2 `runtime/node/executor/human_executor.py`, `utils/human_prompt.py` with CLI/websocket channels; `yaml_instance/demo_human.yaml`; v1 `phase.py:478` `CodeReviewHuman`): human approval is a node type with a description prompt and channel-pluggable response path — exactly CommandDeck's approval gates. Adopt the channel abstraction (same gate served by CLI in dev, web UI in prod).
5. **Role prompt = composition of shared + specific text** (v2 YAML `${COMMON_PROMPT}` variable substitution in `ChatDev_v1.yaml` agent `role:` blocks; v1 `RoleConfig.json` + `background_prompt` injected into every inquiry, `chat_env.py:41`): a single company-wide preamble (mission, shared vocabulary) spliced into every role prompt keeps ten CommandDeck agents consistent without duplicating text.
6. **Live console + replay** (v2 `server/routes/websocket.py` + `services/websocket_executor.py` streaming node events to `frontend/src/pages/WorkflowWorkbench.vue`; v1 `visualizer/`): full run observability — every agent message and artifact event is streamed and archivable (`workflow/runtime/result_archiver.py`). For approval-gated software shipping, this doubles as the audit log.
7. **Anti-patterns to avoid**: keyword protocols on raw LLM text as the *only* gate signal (`<INFO>` in both versions — upgrade to structured outputs + schema validation); executing generated code unsandboxed on the host (`chat_env.py:107-156` — CommandDeck's DevOps/security roles need container isolation); shared mutable dicts as the artifact bus (v1 `ChatEnv.env_dict`) without typed schemas.
