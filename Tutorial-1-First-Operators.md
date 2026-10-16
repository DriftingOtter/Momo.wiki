# Tutorial 1 — First operators

A **Tensor** holds data. An **Operator** holds reusable computation
with a `{X}` placeholder. You apply operators explicitly, and
`.collect()` materializes the lazy result.

```tl
from tensorlang import T

a := T([1.0, 2.0, 3.0])     # a declaration: describes, doesn't run
double := {X} * 2.0         # an operator: {X} marks the input

b = double(a)               # runtime: apply explicitly (no mutation)
print(b.collect())          # [2. 4. 6.]
print(a.collect())          # [1. 2. 3.] — a is unchanged
```

Key rules, all visible above:

- `:=` **declares** (tensors, operators, compositions). `=` **binds
  a runtime result**. Operator application `double(a)` is runtime,
  so it needs `=`.
- Application never mutates: `a` still holds `[1. 2. 3.]`.
- Nothing executes until `.collect()`.

## Composition

`>>` chains operators left to right: `(f >> g)(x)` means `g(f(x))`.

```tl
add_ten := {X} + 10.0
pipeline := double >> add_ten
c = pipeline(a)
print(c.collect())          # [12. 14. 16.]
```

## Explicit mutation

Mutation is opt-in and loud. `.inplace()` runs the operator and
writes the result back into the target (aliases observe it):

```tl
double(a).inplace()
print(a.collect())          # [2. 4. 6.]
```

**Try it:** define `square := {X} * {X}`, build
`square >> add_ten`, and predict the output before collecting.

Next: [Declarations and effects](Tutorial-2-Declarations-and-Effects) —
what `:=` accepts, what it rejects, and why.
