# Changelog

All notable changes to the Charlotte AI AgentWorks Skills plugin.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-09

### Fixed
- Hook marker files now live in a private per-user directory instead of a predictable path in the
  shared `/tmp`, so another local user can't pre-create them or redirect a write through a symlink
- Existing hook state directories must also have mode 0700; hooks skip marker files in shared directories
- The Foundry cross-plugin note now also fires for the `agents`, `invocation`, and `discovery`
  skills when an assistant reports skill names without the plugin prefix
- Hooks no longer print jq errors when they receive input that isn't JSON
- `agent_list.py`, `kb_list.py`, and `kb_files_list.py` no longer stop after the first 100 results when the API
  omits its pagination total, and no longer crash on an agent, knowledge base, or file with a null name
- `kb_list.py --modified-since`/`--modified-before` now compare dates as instants and reject a value that isn't an
  ISO date, instead of comparing text and silently matching nothing
- `analyze_agent.py`, `inspect_invocation.py`, `spans_get.py`, and the trace waterfall no longer crash on a span
  whose `attributes` is null
- `probe_span_filters.py` now tests the default span discovery filter and, with `--trace-id`, the invocation
  inspector's 90-day trace filter; it says no change is needed when the relevant filter works
- With `--trace-id`, `probe_span_filters.py` only recommends working time-bounded trace filters and no longer
  reports "No change is needed" when only a time-only filter works
- Agent, knowledge-base, and file listings stop at the API's 10,000-result query window instead of failing on
  an out-of-range request; they keep the collected results and warn when the listing may be incomplete
- Thirteen agent, discovery, and invoke scripts now report an API error as a single `ERROR: HTTP <status>: ...`
  line and exit 1, like the other scripts, instead of printing a Python traceback

## [1.0.1] - 2026-10-21

### Changed
- Codex display name is now "CrowdStrike AgentWorks" (30-character limit) and the Codex manifest
  declares `interface.supportURL`

## [1.0.0] - 2026-10-06

### Added
- Initial release of the agentworks-skills plugin
- **Knowledge Bases** skill with full CRUD operations
  - Create, query, get, and update knowledge bases via native FalconPy classes
  - File upload/download with multipart support
  - Audit event querying
  - 8 Python scripts: kb_search, kb_list, kb_get, kb_upsert, kb_file_upload, kb_file_download, kb_files_list, kb_audit
- **Agent lifecycle** skill
  - Create/update agents via native `Agents` class
  - Query and get agent details
  - Publish agents (no enable/disable per v1 scope)
  - Analyze execution patterns and suggest prompt improvements
- **Agent invocation** skill
  - Invoke published agents and specific versions via native `AgentInvocation`/`Stream` classes
  - Stream invocation results (the `Stream` class polls and returns the full conversation; no token-by-token SSE)
  - Get messages and cancel in-flight invocations via `AgentInvocation.update_agent_invocation`
- **Discovery** skill
  - Query models, tools, templates, agent versions, and trace spans via native FalconPy classes
    (`Models`, `Tools`, `AgentTemplates`, `AgentVersions`, `Spans`)
- **Setup** skill - credential configuration guide
- **Orchestrator** skill - intent routing and decision tree
- Credential resolution from environment variables or TOML profile
  - TOML file at `~/.cache/crowdstrike-charlotte-ai-agentworks/credentials.toml`
  - Environment variable support: `FALCON_CLIENT_ID`, `FALCON_CLIENT_SECRET`, `FALCON_BASE_URL`
- Managed Python venv (Python 3.14+) with auto-bootstrap
  - SessionStart hook builds venv at `~/.cache/crowdstrike-charlotte-ai-agentworks/venv`
  - Lazy fallback if hook doesn't fire
  - FalconPy 1.6.6+ from PyPI
- Multi-assistant support
  - Claude Code (primary)
  - Codex, Copilot CLI, Cursor, Antigravity (via Agent Plugins format)
- Advisory skill routing hooks (UserPromptSubmit + PreToolUse), with Claude Code and Cursor output shapes
- **Foundry redirect** skill and `agentworks-foundry-bridge.sh` hook: agents and knowledge bases defined in a
  Falcon Foundry app are pointed to `crowdstrike-falcon-foundry`; API-managed ones stay here
- Scripts re-exec through the managed venv when launched with an interpreter that lacks FalconPy
- Shared display helpers in `common/scripts/formatting.py`
- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and a Cursor plugin manifest and hooks file

### Documentation
- README with install instructions, architecture diagram
- Inline skill docs (SKILL.md per skill)
- Implementation guide for replicating KB skill pattern

### FalconPy Support
- Native typed classes for every API surface: `Agents`, `AgentVersions` (agents); `AgentInvocation`,
  `Stream` (invocation); `KnowledgeBases`, `KnowledgeBaseFiles`, `KnowledgeBaseAuditEvents`
  (knowledge-bases); `Models`, `Tools`, `AgentTemplates`, `Spans` (discovery). No uber-class.
- All clients share one OAuth2 auth object (one token request per session)

### Excluded from v1.0 (Per Design)
- DELETE operations for any resource
- Agent enable/disable actions (publish-only)
- Soft-delete for KBs

[1.0.1]: https://github.com/CrowdStrike/agentworks-skills/releases/tag/v1.0.1
[1.0.0]: https://github.com/CrowdStrike/agentworks-skills/releases/tag/v1.0.0
