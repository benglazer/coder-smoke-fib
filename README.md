# coder-smoke-fib

Throwaway target repo for `coder` end-to-end smoke testing (ticket TEST-1).

CI (`.github/workflows/ci.yml`) runs on pull requests and asserts that a
root-level `fib.py` exposes a correct `fib(n)`. The PR that adds `fib.py`
should turn this check green; `main` intentionally has no `fib.py`.
