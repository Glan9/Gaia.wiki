Metas are commands that can be combined with an operator and change the way the operator executes. This combination forms a new operator, so you can combine multiple metas with one base operator.

Metas require either 1 or 2 operators (most require only 1). Sometimes metas override the arity of the operator being used, but some just inherit it.

Below is a table of all metas. As per usual, **z** is the argument to a monad, **x** and **y** are the arguments to dyads.

|     | Operators | Arity | Effect |
|:---:|-----------|-------|--------|
|`?`| 2 | 1 | If **z** is truthy, execute the first operator, else execute the second. |
|`¿`| 1 | 1 | If **z** is truthy, execute the operator. Do nothing otherwise. |
|`¡`| 1 | 1 | If **z** is falsy, execute the operator. Do nothing otherwise. |
|`ₔ`| 1 | inherit | Push an extra copy of the arguments in swapped order, then run the operator. This only alters the behaviour of dyads. |
|`₌`| 1 | inherit | Push an extra copy of the arguments before executing the operator. |
|`¦`| 1 | inherit | Map. For each element of **z**, run the operator on a separate stack. Concatenate the final stacks from each element into one list and push it. If the operator is a dyad, iterate over the left-most list and use the other argument as an extra parameter to each execution. |
|`⁇`| 1 | inherit | Select. For each element of **z**, run the operator on a separate stack. If the top of the stack after that is falsy, remove it from **z**. If the operator is a dyad, iterate over the left-most list and use the other argument as an extra parameter to each execution. |
|`⁈`| 1 | inherit | Reject. Same as `⁇`, but rejects elements that give a truthy result. |
|`⊢`| 1 | 1 | Reduce. If **z** is empty, push 0. Otherwise, on a separate stack, push the first element of **z**, then one-by-one push each other element of **z** and execute the operator after each push. Push the final stack as a list. |
|`⊣`| 1 | 1 | Cumulative reduce. Like `⊢`, but instead concatenate the stacks after each execution of the operator and push that list. |
|`#`| 1 | inherit | N Find. Find the first **z** positive integers which give a truthy result when run through the operator. If a dyad is used, the left-most number is used as **z** and the other argument is an extra parameter for each trial. **Note: If not enough numbers exist, this will hang in an infinite loop.** |
|`†`| 1 | 2 | Vectorize. If the operator is a monad, execute it on both of the top two stack elements. If it's a dyad, execute it on corresponding elements from the lists **x** and **y**. If the lists are of unequal length, append the "extra" elements from the longer one to the end. |
|`‡`| 1 | 2 | Table. If the operator is a monad, execute it on the second from the top element only. If it's a dyad, execute it for each pair in the Cartesian product of the lists **x** and **y**. |
|`↺`| 2 | 0 | While loop. Execute the first operator. If it gave a truthy result, execute the second operator and repeat. |
|`↻`| 2 | 0 | Until loop. Execute the first operator. If it gave a falsy result, execute the second operator and repeat. |
|`°`| 1 | 0 | Until-done loop. Execute the operator until the top of the stack (not popped) is the same from two consecutive iterations. |
|`º`| 1 | 0 | Until-different loop. Execute the operator until the top of the stack (not popped) from two consecutive iterations are different. |
|`ª`| 1 | 0 | While-unique loop. Execute the operator until the top of the stack (not popped) after an iteration is the same as the top-of-stack from a previous iteration. |
|`∞`| 1 | 0 | Infinite loop. Infinitely execute the operator. |
|`∆`| 1 | inherit | Find index. Find the index of the first element in the list to give a truthy result when run through the operator. If the operator is a dyad, iterate over the left-most list using the other argument as an extra parameter on each execution. |
|`∇`| 1 | inherit | Find element. Same as `∆`, but returns the element instead of the index. |
|`∫`| 1 | inherit | Map the operator over the list **z**, as `¦` would do. Push **z** sorted in ascending order according to results of mapping. |
|`⌡`| 1 | inherit | Do the same as with `∫`, but return the minimal element. |
|`⌠`| 1 | inherit | Do the same as with `∫`, but return the maximal element. |