# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    One-quarter quadratic edge coefficient for six-chromatic edge-critical graphs

## Original statement

    For each integer $n\geq6$, let $f_6(n)$ be the maximum number of edges in an $n$-vertex graph with chromatic number six whose chromatic number drops when any edge is deleted. Is it true that
    $$f_6(n)\sim\frac{n^2}{4}\qquad(n\to\infty)?$$
    Equivalently, does $f_6(n)/n^2$ converge to $1/4$?

## Source or original work

    Paul Erdős, Problems and results in chromatic graph theory (1969), §2, printed p. 28. Erdős Problems 917, question 2.

## Definitions and assumptions

    All graphs are finite, simple, and undirected. A graph qualifies if its chromatic number is exactly $k$ and deleting any one edge while retaining all vertices makes it $(k-1)$-colorable. Isolated vertices are allowed. For $n\geq k$, a complete graph on $k$ vertices with $n-k$ isolated vertices qualifies, so the maximum defining $f_k(n)$ exists at every such order. Asymptotic statements run over all sufficiently large integers $n$.
