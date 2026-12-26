# Can a later prime cluster span more than 111 when consecutive gaps are at most eight

## Original statement

List all primes in increasing order. Split the list wherever two consecutive primes differ by more than $8$, and nowhere else. Call each resulting maximal block a cluster. Its span is the last prime minus the first, so a singleton has span $0$.

The first cluster runs from $2$ through $113$ and has span $111$. Does any later cluster have span strictly greater than $111$?

## Source or original work

Jwalin Bhatt posed the question. Venkateshwar Reddy Jambula proved an upper bound of 188 for later spans. Open Math Agents records the question and two conditional reductions.

## Definitions and assumptions

A gap of exactly $8$ keeps two primes together. No prime tuples conjecture is assumed.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Jwalin Bhatt on the span of a maximal cluster of consecutive primes with gaps at most eight

https://raw.githubusercontent.com/oeis/oeisdata/faa633fea89877e0ae9f325dad0f9609bc33431e/seq/A400/A400690.seq

Paper 6b2f5474fe0c2a492ddaa624 / 6 / root

SHA-256: 36c4c684b47f761de7518e72f2d2dd63b60b8e686940832e029ffb54d06aaa44

Jwalin Bhatt, OEIS A400690, revision twenty six, lines five and six, the definition and the first sentence of the first comment.

%N A400690 Span of the n-th maximal cluster of primes with consecutive gaps at most 8.
%C A400690 Whether a later cluster has span >111 remains unresolved here. The Hardy-Littlewood prime-tuples conjecture predicts later clusters with span at least 188, based on an admissible pattern with gaps at most 8. Later spans are even, so equality with the initial span is impossible.
