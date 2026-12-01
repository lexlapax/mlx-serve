# Working in mlx-serve

Local MLX model serving and coding-client evaluation for Apple Silicon Macs (`rMLX` + `vllm-mlx` rollback, `Pi`, and `OpenCode`).

## Start here

1. Read [repostate/context-map.md](repostate/context-map.md) and run `python3 repostate/repostate.py status`.
2. Read [README.md](README.md) and [PLAN.md](PLAN.md) before changing server settings, model pins, or client launchers.

## Rules

- **Public repository.** Keep credentials, tokens, downloaded models (`models/`), virtualenvs (`.venv/`), and live session logs (`.runtime/`) out of Git.
- **Never run two 64 GiB model servers at once.** Stop the managed service before running a foreground or rollback server on port 8008, and use isolated port 8009 only when evaluating a candidate backend alone.
- **Pinned reproducibility.** Keep `model.json`, `uv.lock`, and `package-lock.json` pinned. Record measured timings, sample sizes, correctness checks, and limits in `RESULTS.md`, `OPENCODE-RESULTS.md`, or `COMPARISON-RESULTS.md` — never fabricate results or claim untested context sizes.
- **Sequential verification.** Run `check_api.py`, `check_pi.py`, `check_opencode.py`, `check_opencode_sessions.py`, and `check_opencode_permissions.py` sequentially against a running server; record any checks not run.
- **Deployment boundary.** Login services, host provider configuration, and private Tailscale routes belong in the host setup repository and require explicit operator approval.
- **No agent attribution** in commits, docs, or code (`Co-Authored-By`, "Generated with", etc.). Ask before `git push`.
