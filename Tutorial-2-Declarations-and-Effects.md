# Tutorial 2 — Declarations and effects

`:=` describes computation **without executing it**. TensorLang
checks every call, attribute, and subscript in a `:=` right-hand
side and rejects anything it cannot prove declarative — *before
running anything*.

## The fail-closed rule

Only names from a trusted set may appear under `:=`: things
imported from `tensorlang`, names you declared with `:=`, and the
`{X}` hook. Arbitrary Python is rejected with `TL0305`:

```tl
import os

here = os.getcwd()      # = : runtime, runs now. Allowed.
```

```tl
import os

x := os.getcwd()        # := : rejected BEFORE os.getcwd() runs.
```

Running the second file gives:

```text
error: TLDeclarationError[TL0305]: prog.tl:2: ':=' cannot bind 'x' to
an expression containing an unclassified Python call ...
```

The side effect never happens — rejection precedes execution. The
fix is the pattern from the first block: compute paths and
arguments with `=`, then declare from the plain results.

## What else is rejected

- Operator application: `r := f(data)` → `TL0301` (use `r = f(data)`).
- Materialization/conversion: `t.collect()`, `.to_numpy()`,
  `.fit(...)` → `TL0303` (use `=`).
- I/O and mutation: `T.read(...)`, `write_*`, `.inplace()` →
  `TL0302`; I/O-provenance tensors → `TL0304`.

## What stays allowed

Lazy descriptors read nothing, so they declare fine. Precompute the
path with `=` first:

```tl
import os
from tensorlang import T

here = os.getcwd()
path = here + "/sales.parquet"
s := T.scan_parquet(path)     # a lazy descriptor; reads nothing yet
```

Python stays fully available under `=` — the effect rule is a
language contract, not a sandbox. Third-party calls simply live in
runtime code.

**Try it:** wrap a helper with a `print` inside and call it under
`:=`. Observe that `TL0305` fires and nothing prints.

Next: [Structured data](Tutorial-3-Structured-Data) — filtering
frames with fused predicates.
