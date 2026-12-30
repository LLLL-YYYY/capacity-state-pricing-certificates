# Three exact acceleration mechanisms for capacity-coupled pricing

## 1. Monotone promotion gate for coordinate breakpoint sweeps

Fix all prices except a paid coordinate q, decrease its price through a utility breakpoint group, and let the strict rule select lexicographically by exact utility, then price, then fixed alternative index. With strictly negative price slope for q, the rank of q can only improve through the group; all other pairwise ranks remain unchanged. Let a_i be the old allocation and let c_q(i-1) be q's old prefix occupancy. For each row whose ranking changed, test

1. a_i is not q;
2. the new position of q is strictly before a_i;
3. c_q(i-1) < capacity(q).

An unchanged row cannot be the first changed allocation. At a changed row at which the conjunction of the three conditions is false, its old allocation is still correct provided all earlier allocations are unchanged. In particular, if the old allocation is q, it remains preferred to all available alternatives; otherwise, the only newly preferred candidate could be q, and it must be both higher ranked and available. Induction through the queue proves that the first true allocation change must be the earliest changed row satisfying all three conditions. If no row satisfies them, the allocation is unchanged. If there is such a row, the original exact incremental suffix update starts there. This gate preserves every breakpoint allocation and therefore the complete streamed occupancy digest and exact event objective. It does not change tie rules or introduce numerical tolerances into the mathematical certificate.

The implementation has both long-double and rational GMP sweep variants; the heuristic uses the long-double proposal sweep and an independent filtered exact comparison to validate its feasible prices. Exact global certification is separate.

## 2. Cached singleton subset-minimum transform

Let f(T) be a subset function and m(S)=min_{T subset S} f(T). If a row has a singleton safe choice mask {j}, its suffix-hit update is f'(T)=f(T)+1{j in T}. Then

- m'(S)=m(S) if j is not in S;
- m'(S)=min(m(S)+1, m(S without j)) otherwise.

Proof. Partition the subsets of S into those containing j and those not containing j. For j in S, the second minimum is m(S without j) and the first minimum increases by 1. The displayed formula is their minimum because m(S) is the minimum over both families. When j is absent nothing changes.

Thus a singleton row requires O(2^C) cached updates, rather than recomputing an O(C 2^C) subset min-transform. Ambiguous rows use the original full transform. Any reset of the prefix baseline K resets the cache using the exact full transform. This is an equality of the original integer envelope, not a relaxation or a new estimate. The implementation also skips hash-table insertion for a singleton transition with an injective count-key update. Both preserve the original raw bound, contractions and metadata; the replay uses the original R7 raw bound code to cross-check new ledgers.

## 3. Incumbent-conditioned prefix price-hull contraction

The R8 prefix certificate retains all actual paths whose revenue strictly exceeds a certified cutoff kappa. For each completed prefix, each such path is represented in a state with an outward price hull. Let L_j be the minimum lower endpoint and U_j be the maximum upper endpoint across all retained states, rounded outwards to the global grid. Every improving price lies in the box product_j [L_j,U_j]. Intersecting this with the original safely contracted box is therefore valid for the same improving-price cutoff. If the intersection is empty, the original box cannot improve the cutoff. If the prefix state budget is exceeded, compute the hull of the last fully completed prefix (not the incomplete next layer). State merges take outward hulls, so this property remains true for the capacity-active projection. The original full masks remain unchanged for price-coordinate pins and exact local arrangement proofs.

The capacity-active projection tracks counts only for alternatives whose capacity may exhaust. A product whose count plus all remaining possible hits is strictly below its capacity remains available along every represented actual continuation. When retiring such a count, add its exact prefix count to each relevant inactive-product subset occupancy envelope; then merge only equal active masks and count keys. Subset envelope maxima and price hulls over the merged paths remain valid. The new proof ledger records the prefix hull and incumbent, and the replay recalculates each contraction.

These mechanisms establish exact equivalence or safe exclusion, not a universal runtime guarantee. Faster feasible solutions are evaluated independently at their actual price vectors. They are not themselves global certificates.
