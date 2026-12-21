# Problem 03 — Committee Selection with Restrictions

**Category:** Combinatorics  
**Difficulty:** Moderate  
**Date:** December 20, 2026  
**Status:** Completed  

## Problem Statement

A committee of 4 students must be selected from a group of 8 students:

- Ana
- Bruno
- Carlos
- Diana
- Elena
- Felipe
- Gabriela
- Hugo

The committee must satisfy the following restrictions:

- Ana and Bruno cannot be selected together.
- Bruno and Carlos cannot be selected together.
- Carlos and Diana cannot be selected together.

How many different valid committees can be formed?

## My Approach

My first approach was to count all possible committees and subtract those that violate at least one restriction.

Since the restrictions can overlap, simply subtracting the number of committees violating each restriction would count some invalid committees more than once.

Therefore, I decided to use the inclusion-exclusion principle for three sets.

I also considered a second approach: dividing valid committees into disjoint cases according to how many students are selected from the group {Ana, Bruno, Carlos, Diana}.

## Mathematical Solution

### Method 1: Inclusion-Exclusion

Let:

- ```mathF_1``` be the set of committees containing Ana and Bruno.
- ```mathF_2``` be the set of committees containing Bruno and Carlos.
- ```mathF_3``` be the set of committees containing Carlos and Diana.

The total number of possible committees is:

```math
|U|=\binom{8}{4}=70
```

Each individual forbidden set contains:

```math
|F_1|=|F_2|=|F_3|=\binom{6}{2}=15
```

Now, consider the pairwise intersections.

For ```mathF_1\cap F_2```, the committee must contain Ana, Bruno, and Carlos. One additional student must be selected from the remaining five:

```math
|F_1\cap F_2|=\binom{5}{1}=5
```

Similarly:

```math
|F_2\cap F_3|=\binom{5}{1}=5
```

For ```mathF_1\cap F_3```math, all four special students must be selected:

```math
|F_1\cap F_3|=\binom{4}{0}=1
```

The triple intersection also requires all four special students:

```math
|F_1\cap F_2\cap F_3|=\binom{4}{0}=1
```

Applying inclusion-exclusion to count valid committees:

```math
\begin{aligned}
N={}&|U|-|F_1|-|F_2|-|F_3|\\
&+|F_1\cap F_2|+|F_1\cap F_3|\\
&+|F_2\cap F_3|-|F_1\cap F_2\cap F_3|
\end{aligned}
```

Substituting:

```math
\begin{aligned}
N={}&70-15-15-15\\
&+5+1+5-1\\
={}&\boxed{35}
\end{aligned}
```

### Method 2: Counting by Cases

Consider the four students involved in the restrictions:

```math
S=\{\text{Ana, Bruno, Carlos, Diana}\}
```

The other four students are Elena, Felipe, Gabriela, and Hugo.

A valid committee cannot contain three or four students from ```mathS```, because every selection of three students from this group contains at least one forbidden pair.

Therefore, we consider three mutually exclusive cases.

**Case 1: Exactly two students from ```mathS```.**

The valid pairs are:

- Ana and Carlos.
- Ana and Diana.
- Bruno and Diana.

There are three valid pairs. For each pair, we select two additional students from the other four:

```math
\binom{3}{1}\binom{4}{2}
=3\cdot6
=18
```

**Case 2: Exactly one student from ```mathS```.**

We select one of the four special students and three of the remaining four:

```math
\binom{4}{1}\binom{4}{3}
=4\cdot4
=16
```

**Case 3: No students from ```mathS```.**

All four committee members must come from the remaining four students:

```math
\binom{4}{4}=1
```

Adding the three cases:

```math
N=18+16+1=\boxed{35}
```

Both methods produce the same result.

## Proof

The inclusion-exclusion method is valid because it corrects the overcounting caused by overlapping forbidden sets.

An element belonging to exactly two forbidden sets is initially subtracted twice and then added back once, leaving a net contribution of ```math-1```.

An element belonging to all three forbidden sets is initially subtracted three times and added back three times through the pairwise intersections. Its contribution becomes zero, so the triple intersection must be subtracted once more.

Thus, every invalid committee is excluded exactly once, while every valid committee remains counted.

For the second method, the cases are exhaustive and mutually exclusive:

- A valid committee contains at most two students from ```mathS```.
- Every valid committee therefore belongs to exactly one of the three cases: zero, one, or two students from ```mathS```.

Consequently, adding the counts of these cases counts every valid committee exactly once.

## Verification

The result was independently verified using two different counting methods:

| Method | Result |
|---|---:|
| Inclusion-Exclusion | 35 |
| Counting by Cases | 35 |

The agreement between both methods confirms the result.

An additional observation is:

```math
F_1\cap F_3=F_1\cap F_2\cap F_3
```

Any committee belonging to ```mathF_1\cap F_3``` must contain Ana, Bruno, Carlos, and Diana. Since the committee has exactly four members, it necessarily belongs to ```mathF_2``` as well.

## Mistakes and Improvements

- Initially, I had difficulty tracking how many times an element belonging to multiple sets was counted.
- I confused the contribution of the individual sets with the contribution of their intersections.
- I corrected this by analyzing individual elements belonging to exactly two sets and then to all three sets.
- I learned to distinguish between an intersection and the elements belonging exclusively to that intersection.
- I also improved my ability to construct an independent verification by partitioning the valid outcomes into disjoint cases.

## Reflection

- I learned how to apply inclusion-exclusion to three overlapping sets.
- I understood why pairwise intersections are added and the triple intersection is subtracted when counting the complement of a union.
- The most challenging part was tracking the contribution of elements belonging to all three forbidden sets.
- I also learned that the same counting problem can sometimes be solved more clearly by partitioning the valid outcomes into mutually exclusive cases.
- A harder variation would involve more students, additional restrictions, or four or more overlapping forbidden sets.

## References

- No external mathematical sources were used.
- The initial approach, calculations, and case classification were developed by me.
- ChatGPT provided guided questions, conceptual explanations, and feedback during the solution and proof refinement.
- The final solution was organized with assistance from ChatGPT.
