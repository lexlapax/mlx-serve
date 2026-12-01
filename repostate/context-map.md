# Agent context map

Static structural map for `mlx-serve`. [AGENTS.md](../AGENTS.md) sets the repository rules.

## Files

| Path | Role | Read when |
| --- | --- | --- |
| [AGENTS.md](../AGENTS.md) | Operating rules and safety boundaries | Every session |
| [repostate/context-map.md](context-map.md) | This structural map | Every session |
| [repostate/machine.json](machine.json) | Self-contained workflow state machine (`python3 repostate/repostate.py status`, plus [backend-evaluation](workflows/backend-evaluation.json)) | Every session |
| [README.md](../README.md) | Current serving setup, usage, reproduction, and verification steps | Start or client/server changes |
| [PLAN.md](../PLAN.md) | Pilot scope, baseline, and trial acceptance criteria | Changing evaluation scope |
| [RESULTS.md](../RESULTS.md), [OPENCODE-RESULTS.md](../OPENCODE-RESULTS.md), [COMPARISON-RESULTS.md](../COMPARISON-RESULTS.md), [CLIENT-SERVER-OPTIONS.md](../CLIENT-SERVER-OPTIONS.md) | Recorded measurements, client/server comparisons, and caveats | Interpreting or updating benchmarks |
| [CHANGELOG.md](../CHANGELOG.md) | Release and milestone history | Recording changes |
| `model.json`, `pyproject.toml`, `uv.lock`, `package.json`, `package-lock.json` | Pinned model snapshot and locked Python/Node dependencies | Reproducing or updating pins |
| `serve_rmlx.py`, `serve.py`, `download.py`, `monitor_server.py` | Active rMLX launcher, Python vllm-mlx rollback launcher, model downloader, monitor | Server work |
| `pi.py`, `opencode_client.py`, `opencode.local.json` | Isolated diagnostic launchers for Pi and OpenCode | Client diagnostics |
| `check_api.py`, `check_pi.py`, `check_opencode.py`, `check_opencode_sessions.py`, `check_opencode_permissions.py`, `compare_clients.py`, `compare_servers.py` | Sequential verification and controlled comparison harnesses | Running or modifying evaluations |
| `.githooks/pre-commit` | Local pre-commit guard (`python3 repostate/repostate.py guard pre-commit`) | Before committing |
