Metas are commands that can be combined with an operator and change the way the operator executes. This combination forms a new operator, so you can combine multiple metas with one base operator.

Metas require either 1 or 2 operators (most require only 1). Sometimes metas override the arity of the operator being used, but some just inherit it.

Below is a table of all metas. As per usual, **z** is the argument to a monad, **x** and **y** are the arguments to dyads.

|     | Operators | Arity | Effect |
|:---:|-----------|-------|--------|
|`?`| 2 | 1 | If **z** is truthy, execute the first operator, else execute the second. |
|`¿`| 1 | 1 | If **z** is truthy, execute the operator. Do nothing otherwise. |
|`¡`| 1 | 1 | If **z** is falsy, execute the operator. Do nothing otherwise. |