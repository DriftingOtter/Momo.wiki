# Tutorial 3 — Structured data

Frames hold named columns. Predicates over one frame fuse into a
single query; predicates from *different* row domains are rejected
rather than silently misaligned.

## Filter

```tl
from tensorlang import T

sales := T({
    "amount": [80, 180, 240, 110],
    "status": ["pending", "completed", "completed", "pending"],
})

big := (({D}.amount > 100) & ({D}.status == "completed"))
picked = sales[big(sales)]
print(picked.collect())
```

```text
shape: (2, 2)
│ 180 │ completed │
│ 240 │ completed │
```

`{D}` scopes the predicate to the frame's row domain. `&` (and `|`)
over one domain fuse into one relational query.

## The alignment rule (TL0512)

Masks from provably different row domains are **rejected** — equal
length is not proof of equal row identity:

```tl
from tensorlang import T
import polars as pl

a = T(pl.DataFrame({"k": [1], "x": [1.0]}))
b = T(pl.DataFrame({"k": [1], "y": [2.0]}))
print(a[(a.x > 0) & (b.y > 0)].collect())
```

```text
error: TLShapeError[TL0512]: cannot combine Boolean results from
2 different row domains with 'and': equal length is not proof ...
```

Filter sequentially or derive both predicates from one source.

## Joins and ordering

```tl
left = T({"id": [2, 1], "dept": ["x", "y"], "v": [20, 10]})
right = T({"dept": ["x", "y"], "budget": [300, 100]})

j = left.join(right, on="dept")
print(j.collect().sort("id"))     # sort for deterministic order
```

Row order after a join is backend-defined. Never assume two
separately collected results line up positionally: derive related
columns in one query, materialize them together, or `sort` by a key.

## Missing values

`NaN` and null are distinct. Filter with null predicates, never
`==` self-comparisons:

```tl
t = T({"a": [1.0, None, 3.0]})
print(t[t.a.not_null()].collect())   # keeps 1.0 and 3.0
```

**Try it:** group revenue by region (`frame.v.sum(by=frame.region)`)
and convert a numeric column with
`frame.to_dense(columns=["v"], nulls="nan")`.

Next: [Fitting and gradients](Tutorial-4-Fitting-and-Gradients).
