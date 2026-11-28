# ECHOMANCER bench

Benchmark harness package for ECHOMANCER. See the repository root `README.md` for
full usage, protocol notes, and published comparison numbers.

```
uv sync
uv run echomancer-bench download --benchmark locomo
uv run echomancer-bench run --benchmark locomo --subset 1 --conditions context,search
```
