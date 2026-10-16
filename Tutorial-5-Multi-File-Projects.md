# Tutorial 5 — Multi-file projects

Real applications split operators into importable `.tl` modules
and run them through the `tl` project manager (uv-backed).

## Modules

Imports are file-relative: `from operators.transforms import
offset` loads a sibling file. If a Python package of the same name
exists, Python wins — so keep module names distinctive.

`src/operators/transforms.tl`:

```tl
scale := {X} * 2.0
offset := {X} + 10.0
```

`src/main.tl`:

```tl
from tensorlang import T

from operators.transforms import offset, scale

data := T([1.0, 2.0, 3.0, 4.0])
result = offset(scale(data))
print(result.collect())          # [12. 14. 16. 18.]
```

## The project loop

```bash
tl new shop --tensorlang /path/to/TensorLang   # until TensorLang is indexed
cd shop
tl sync                  # create .venv + lockfile
tl run                   # [12. 14. 16. 18.]
tl check                 # validate without running
tl add --dev pytest && tl sync
tl test                  # your tests/ directory
tl doctor                # project health
tl sync --locked         # strict CI reproduction
```

Put the operator file and a test in place, then run the loop. When
you change `src/main.tl`, update `tests/test_application.py` to
assert the new behavior — the template test checks the original
entry point.

## Reproduce elsewhere

Copy the project *without* `.venv` to a clean directory and
re-sync. A project that depends on a local checkout or wheel
reproduces together with that source; after moving it to a
different depth, run `tl sync` once, then `tl sync --locked`.

**Try it:** add a `gain` operator, import all three into `main.tl`,
test the composition, and reproduce the project in `/tmp`.

You now have the complete loop: [Getting Started](GETTING_STARTED)
checklist · [stable API contract](API_STABILITY) ·
[Troubleshooting](TROUBLESHOOTING).
