# Project: guarded-triage-agent
A security-findings triage agent. Security is the product: when in doubt, fail closed.

## Stack
- Python 3.12 managed with uv. Run everything with `uv run`.
- Tests: `uv run pytest`. Lint and format: `uv run ruff check` and `uv run ruff format`.

## Rules
- Explain your plan and wait for my approval before editing files.
- Ask me before adding any dependency; add it only with `uv add`.
- Never read, print, log or hardcode secrets. Config comes from environment variables.
- No `shell=True`, `eval`, `exec` or `pickle` on untrusted data.
- Never catch broad exceptions silently. Errors must stop the program with a clear message.
- Every change comes with a pytest test. Never delete or weaken a test to make it pass.
- Never use `git commit --no-verify` or disable a lint rule without telling me why.
- One concern per change. Keep diffs small enough to review in five minutes.
