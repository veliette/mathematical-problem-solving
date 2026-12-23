# Problem 01 — Counting Committees with a Required Member

**Category:** Combinatorics  
**Difficulty:** Easy (1/5)  
**Date:** December 19, 2026  
**Status:** Completed  

## Problem Statement

Given 7 distinct students, how many different committees of 3 students can be formed if a particular student, Ana, must be included?

## My Approach

Since Ana must be included, her selection is fixed. Therefore, we only need to select 2 additional students from the remaining 6.

Because a committee is defined by its members, the order in which the students are selected does not matter. Thus, we need to count combinations rather than ordered selections.

I can also approach this by first counting the ordered selections of 2 students and then dividing by the number of possible arrangements of those 2 students.

## Mathematical Solution

Since Ana is already included, we must choose 2 additional students from the remaining 6.

The number of ways to do this is:

```math
\binom{6}{2}
=
\frac{6!}{2!(6-2)!}
=
\frac{6!}{2!4!}
=
\frac{6\cdot5}{2}
=
15.
```

Therefore, there are exactly 15 different committees that include Ana.

## Proof

Ana must be included in every valid committee. Therefore, we can consider her selection fixed from the beginning.

Since the committee must contain 3 students and Ana already occupies one position, we need to select only 2 additional students from the remaining 6 candidates.

The order in which these two students are selected does not matter because a committee is defined by its members, not by the order in which they are chosen.

To count the possible committees, we first consider the number of ordered selections of 2 students from 6 candidates:

```math
P(6,2)=\frac{6!}{(6-2)!}
=\frac{6!}{4!}
=6\cdot5=30.
```

However, each committee is counted twice in this total: once for each possible ordering of its two selected members.

Since there are

```math
2!=2
```

possible orderings of two students, we divide the number of ordered selections by \(2!\).

Thus, the number of distinct committees is

```math
\binom{6}{2}
=\frac{P(6,2)}{2!}
=\frac{30}{2}
=\boxed{15}.
```

Therefore, there are exactly **15 different committees** of 3 students that include Ana.

## Verification

The result can be checked by considering variations of the original problem:

**Case 1: Two members are required.**

If Ana and Bruno must both be included, only one additional student must be selected from the remaining 5:

```math
\binom{5}{1}=5.
```

**Case 2: Three members are required.**

If Ana, Bruno, and Carlos must all be included, the committee is already complete. There is exactly one possible selection:

```math
\binom{4}{0}=1.
```

These cases support the reasoning used in the original problem: mandatory members are selected first, and the remaining positions determine how many additional students must be chosen.

## Mistakes and Improvements

Initially, I confused the number of available candidates with the number of unoccupied positions.

I corrected this by distinguishing between:

- **Available candidates:** students who have not already been selected.
- **Remaining positions:** committee positions that still need to be filled.

Keeping these quantities separate makes it easier to translate the problem into the appropriate combinatorial expression.

## Reflection

This problem helped me understand how to apply combinatorial counting when certain members must be included in a selection.

One aspect I initially struggled with was keeping track of the available candidates and the positions that had already been occupied. I learned that mandatory selections must be accounted for before calculating the remaining possibilities.

The variations helped me understand how the number of available positions decreases as more members become mandatory. In particular, I learned that selecting zero additional elements still represents exactly one possibility: making no additional selection.

This is represented mathematically by:

```math
\binom{n}{0}=1
```

The main lesson was that combinatorial formulas must be interpreted in the context of the problem rather than applied mechanically.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
