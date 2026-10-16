# Learn TensorLang

A hands-on path from zero to a tested multi-file application. Each
tutorial is short, runnable, and builds on the previous one. All
examples were executed against TensorLang v1.0.0.

**Setup** (Python 3.12–3.14, [`uv`](https://docs.astral.sh/uv/) on `PATH`):

```bash
python -m pip install tensorlang        # from a package index, or:
python -m pip install /path/to/TensorLang  # from a local checkout
tensorlang doctor
```

**The path:**

1. [First operators](Tutorial-1-First-Operators) — tensors, `{X}`, apply, compose, collect (~10 min)
2. [Declarations and effects](Tutorial-2-Declarations-and-Effects) — `:=` vs `=`, what runs when (~15 min)
3. [Structured data](Tutorial-3-Structured-Data) — frames, predicates, joins, nulls (~20 min)
4. [Fitting and gradients](Tutorial-4-Fitting-and-Gradients) — estimators, pipelines, `grad` (~15 min)
5. [Multi-file projects](Tutorial-5-Multi-File-Projects) — modules, `tl`, tests, reproduce (~20 min)

Then read the [Getting Started](GETTING_STARTED) checklist and the
[stable API contract](API_STABILITY). When something breaks, see
[Troubleshooting](TROUBLESHOOTING).
