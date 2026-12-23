# Problem 05 — Committee Selection with a Chain of Restrictions

**Category:** Combinatorics  
**Difficulty:** Moderate 3/5  
**Date:** December 22, 2026  
**Status:** Completed

## Problem Statement

There are 10 students divided into two groups:

- **Special students:** A, B, C, D, E.
- **Ordinary students:** F, G, H, I, J.

A committee of 5 students must be formed under the following restrictions:

1. Students A and B cannot both be selected.
2. Students B and C cannot both be selected.
3. Students C and D cannot both be selected.
4. Students D and E cannot both be selected.
5. The committee must include at least 2 special students.

How many different valid committees can be formed?

## My Approach

I decided to use **counting by cases** rather than inclusion-exclusion.

Since every committee must contain at least 2 special students and has exactly 5 members, I divided the problem according to the exact number of special students selected:

- Case 1: Exactly 2 special students.
- Case 2: Exactly 3 special students.
- Case 3: Exactly 4 special students.
- Case 4: Exactly 5 special students.

For each case, I first counted the valid selections of special students and then multiplied by the number of ways to select the remaining ordinary students.

This approach avoids directly calculating overlapping forbidden events.

## Mathematical Solution

Let the special group be:

```math
S=\{A,B,C,D,E\}
```

The forbidden pairs are:

```math
AB,\ BC,\ CD,\ DE
```

We consider four mutually exclusive cases.

### Case 1: Exactly 2 special students

There are initially:

```math
\binom{5}{2}=10
```

possible pairs of special students.

The four forbidden pairs are:

```math
AB,\ BC,\ CD,\ DE
```

Therefore, the number of valid special pairs is:

```math
10-4=6
```

The valid pairs are:

```math
AC,\ AD,\ AE,\ BD,\ BE,\ CE
```

We must select 3 ordinary students from the 5 available:

```math
\binom{5}{3}=10
```

Using the multiplication principle:

```math
N_2=6\cdot\binom{5}{3}
```

```math
\boxed{N_2=60}
```

### Case 2: Exactly 3 special students

There are:

```math
\binom{5}{3}=10
```

possible groups of 3 special students.

Checking each combination against the forbidden pairs, only one valid triple remains:

```math
ACE
```

We must select 2 ordinary students:

```math
\binom{5}{2}=10
```

Therefore:

```math
N_3=1\cdot\binom{5}{2}
```

```math
\boxed{N_3=10}
```

### Case 3: Exactly 4 special students

There are:

```math
\binom{5}{4}=5
```

possible groups of 4 special students.

However, every possible group contains at least one forbidden pair:

| Special students selected | Reason for rejection |
|---|---|
| ABCD | Contains AB, BC, CD |
| ABCE | Contains AB, BC |
| ABDE | Contains AB, DE |
| ACDE | Contains CD, DE |
| BCDE | Contains BC, CD, DE |

Thus, there are no valid groups of 4 special students.

Although one ordinary student would need to be selected, the number of valid special groups is zero:

```math
N_4=0\cdot\binom{5}{1}
\]

```math
\boxed{N_4=0}
```

### Case 4: Exactly 5 special students

There is only one possible selection:

```math
\binom{5}{5}=1
```

However, selecting all five special students necessarily includes every forbidden pair.

Therefore, this selection is invalid.

No ordinary students remain to be selected:

```math
N_5=0\cdot\binom{5}{0}
```

```math
\boxed{N_5=0}
```

### Final Result

Since the four cases are mutually exclusive, we add their contributions:

```math
N=N_2+N_3+N_4+N_5
```

```math
N=60+10+0+0
```

```math
\boxed{N=70}
```

There are **70 valid committees**.

## Proof

The counting method is valid because the four cases form a partition of all possible valid committees.

**1. Exhaustiveness**

Every committee contains exactly 5 students and must include at least 2 special students. Therefore, it must contain exactly 2, 3, 4, or 5 special students.

No other possibility exists.

**2. Mutual exclusivity**

A committee cannot simultaneously contain exactly 2 and exactly 3 special students, or any other two different quantities.

Therefore, no committee is counted in more than one case.

**3. Correct counting within each case**

Within each case, we first count only the special-student selections that satisfy all forbidden-pair restrictions. We then multiply by the number of ways to select the required ordinary students.

By the multiplication principle, each valid special selection can be combined with every possible ordinary selection.

Consequently, every valid committee is counted exactly once, and no invalid committee is included.

Thus, the total of 70 is correct.

## Verification

The result can be checked by examining the valid special-student selections:

| Number of special students | Valid special selections | Ordinary selections per group | Total |
|---|---:|---:|---:|
| 2 | 6 | 10 | 60 |
| 3 | 1 | 10 | 10 |
| 4 | 0 | 5 | 0 |
| 5 | 0 | 1 | 0 |
| **Total** | | | **70** |

The sum agrees with the result obtained through the case-counting method.

## Mistakes and Improvements

- Initially, I used the word "arrangements" when describing the selection of students. I clarified that this is a combination problem because the order of students in a committee does not matter.
- I learned to distinguish between possible combinations and valid combinations. A group may be mathematically possible to select but still violate the problem's restrictions.
- I also clarified the role of zero-contribution cases: even when a case produces no valid committees, it should remain part of the complete case partition.
- I reinforced the distinction between the multiplication principle (within each case) and the addition principle (between mutually exclusive cases).

## Reflection

- **What mathematical idea did I learn?**  
  How to construct a complete and mutually exclusive case partition and combine the multiplication and addition principles to solve constrained counting problems.
- **What made this problem difficult?**  
  Identifying the valid special-student combinations without overlooking a forbidden pair, particularly when selecting 3 or more special students.
- **Can I generalize the result?**  
  Yes. For a committee with a fixed total size, cases can be organized according to the exact number of members selected from a particular subgroup. This can simplify problems with minimum or maximum selection requirements.
- **What variation would make the problem harder?**  
  Increase the number of special students and introduce a more complex network of forbidden pairs, making systematic enumeration less practical and requiring a more advanced counting technique.

## References

- **External guidance:** ChatGPT provided conceptual explanations, guided questions, hints, and feedback during the development of both counting methods.
- **Independent work:** The mathematical calculations, identification of intersections, construction of the case classification, and final verification were developed through the problem-solving process.
- No external problem source or solution was used.
