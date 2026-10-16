# Tutorial 4 — Fitting and gradients

Estimators learn from data (`fit` returns a *new* fitted operator);
`grad` differentiates scalar operators. Both are first-order only.

## Fit, then apply

Applying an unfitted operator is rejected at application time
(`TL0419`) — always `fit` first:

```tl
from tensorlang import T, standardize

data = T([[1.0], [2.0], [3.0]])
model = standardize().fit(data)   # fit returns new; original unchanged
print(model(data).collect())
```

```text
[[-1.22474487]
 [ 0.        ]
 [ 1.22474487]]
```

Pipelines compose stages and fit them in order:

```tl
from tensorlang import pca

pipe := standardize() >> pca(1)
trained = pipe.fit(data)
print(trained(data).collect())    # one principal component
```

## Gradients

`grad` maps a scalar operator to its derivative operator:

```tl
from tensorlang import grad

f := {X} * {X}
df = grad(f, ["X"])
print(df(T(3.0)).collect())       # 6.0
```

Only first-order differentiation is supported; second-order and
chunked-input gradients are rejected with diagnostics.

**Try it:** fit `minmax()` on `[0.0, 5.0, 10.0]` and predict the
outputs before collecting. Then differentiate
`sin`-composed operators from Tutorial 1.

Next: [Multi-file projects](Tutorial-5-Multi-File-Projects) — put
operators in modules and run them with `tl`.
