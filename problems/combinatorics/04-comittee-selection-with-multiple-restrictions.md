# Problem 04 — Committee Selection with Multiple Restrictions

**Category:** Combinatorics  
**Difficulty:** Moderate (3/5)  
**Date:** December 22, 2026  
**Status:** Completed  

## Problem Statement

A university has 9 students:

- **Special group:** Ana (A), Bruno (B), Carlos (C), Diana (D), and Elena (E).
- **Ordinary group:** Felipe (F), Gabriela (G), Hugo (H), and Isabel (I).

A committee of exactly 4 students must be selected.

However, the following restrictions apply:

1. Ana and Bruno cannot be selected together.
2. Bruno and Carlos cannot be selected together.
3. Carlos and Diana cannot be selected together.
4. Diana and Elena cannot be selected together.

How many different valid committees of 4 students can be formed?

## My Approach

My initial approach was to use the **principle of inclusion-exclusion**, since the problem involves several forbidden combinations that may overlap.

I first identified the total number of possible committees and represented each restriction as a set of forbidden selections.

The main difficulty was accounting for committees that violated multiple restrictions simultaneously. Simply subtracting the number of committees corresponding to each restriction would count some invalid committees more than once.

I therefore developed the inclusion-exclusion calculation by considering individual restrictions, pairwise intersections, triple intersections, and the intersection of all four restrictions.

I also explored a second approach based on counting cases. My first attempt at this method classified committees according to the forbidden pairs they contained. This was not a valid partition because a committee could contain more than one forbidden pair.

I corrected the classification by dividing committees according to the exact number of students selected from the special group. This produced mutually exclusive and exhaustive cases.

## Mathematical Solution

### Method 1 — Principle of Inclusion-Exclusion

Let $`U`$ be the universe of all possible committees of 4 students.

Define the forbidden sets:

- $`A`$: committees containing Ana and Bruno.
- $`B`$: committees containing Bruno and Carlos.
- $`C`$: committees containing Carlos and Diana.
- $`D`$: committees containing Diana and Elena.

We want to count committees that do not belong to any of these forbidden sets.

Therefore:

```math
|V|=|U|-|A\cup B\cup C\cup D|
```

**Step 1 — Count the universe**

There are 9 students, and we must select 4:

```math
|U|=\binom{9}{4}=126
```

**Step 2 — Count individual forbidden sets**

Each restriction fixes two students, leaving 7 students from whom we must choose the remaining 2:

```math
|A|=|B|=|C|=|D|=\binom{7}{2}=21
```

Thus:

```math
|A|+|B|+|C|+|D|=4(21)=84
```

**Step 3 — Count pairwise intersections**

There are six pairwise intersections:

| Intersection | Fixed students | Count |
|---|---|---:|
| $`A\cap B`$ | A, B, C | $`\binom{6}{1}=6`$ |
| $`A\cap C`$ | A, B, C, D | $`\binom{5}{0}=1`$ |
| $`A\cap D`$ | A, B, D, E | $`\binom{5}{0}=1`$ |
| $`B\cap C`$ | B, C, D | $`\binom{6}{1}=6`$ |
| $`B\cap D`$ | B, C, D, E | $`\binom{5}{0}=1`$ |
| $`C\cap D`$ | C, D, E | $`\binom{6}{1}=6`$ |

Therefore:

```math
\sum |A_i\cap A_j|=6+1+1+6+1+6=21
```

**Step 4 — Count triple intersections**

| Intersection | Fixed students | Count |
|---|---|---:|
| $`A\cap B\cap C`$ | A, B, C, D | 1 |
| $`A\cap B\cap D`$ | A, B, C, D, E | 0 |
| $`A\cap C\cap D`$ | A, B, C, D, E | 0 |
| $`B\cap C\cap D`$ | B, C, D, E | 1 |

The first and fourth intersections fix exactly four students, so each has one possible committee.

The other two require five distinct students, which is impossible in a committee of four.

Thus:

```math
\sum |A_i\cap A_j\cap A_k|=1+0+0+1=2
```

**Step 5 — Count the intersection of all four sets**

The intersection $`A\cap B\cap C\cap D`$ requires selecting all five special students.

Since a committee contains exactly four students:

```math
|A\cap B\cap C\cap D|=0
```

**Step 6 — Apply inclusion-exclusion**

For four forbidden sets:

```math
\begin{aligned}
|V|={}&|U|-\sum |A_i|\\
&+\sum |A_i\cap A_j|\\
&-\sum |A_i\cap A_j\cap A_k|\\
&+|A\cap B\cap C\cap D|
\end{aligned}
```

Substituting:

```math
|V|=126-84+21-2+0
```

```math
\boxed{|V|=61}
```

Therefore, there are **61 valid committees**.

### Method 2 — Counting by Cases

Instead of subtracting forbidden committees, we can count valid committees directly.

Divide the students into two groups:

```math
S=\{A,B,C,D,E\}
```

```math
R=\{F,G,H,I\}
```

The special students have restrictions, while the ordinary students have no restrictions.

We classify committees according to the exact number of students selected from $`S`$.

A valid committee can contain at most three special students, because no two consecutive students in the sequence $`A-B-C-D-E`$ may be selected together.

Therefore, the possible cases are:

- Exactly 0 special students.
- Exactly 1 special student.
- Exactly 2 special students.
- Exactly 3 special students.

**Case 1 — Exactly 0 special students**

All four committee members must come from the ordinary group:

```math
N_0=\binom{5}{0}\binom{4}{4}
```

```math
N_0=1
```

**Case 2 — Exactly 1 special student**

Choose one of the five special students and three of the four ordinary students:

```math
N_1=\binom{5}{1}\binom{4}{3}
```

```math
N_1=5\cdot4=20
```

**Case 3 — Exactly 2 special students**

There are initially:

```math
\binom{5}{2}=10
```

possible pairs of special students.

Four pairs are forbidden:

```math
AB,\ BC,\ CD,\ DE
```

Therefore, there are six valid pairs:

```math
AC,\ AD,\ AE,\ BD,\ BE,\ CE
```

For each valid pair, we must choose two ordinary students:

```math
N_2=6\binom{4}{2}
```

```math
N_2=6\cdot6=36
```

**Case 4 — Exactly 3 special students**

There are initially:

```math
\binom{5}{3}=10
```

possible triples.

Only one triple contains no forbidden pair:

```math
ACE
```

We then choose one ordinary student to complete the committee:

```math
N_3=1\binom{4}{1}
```

```math
N_3=4
```

**Final result**

The four cases are mutually exclusive and exhaustive, so we can add their counts:

```math
|V|=N_0+N_1+N_2+N_3
```

```math
|V|=1+20+36+4
```

```math
\boxed{|V|=61}
```

Both methods produce the same result.

## Proof

### Proof of the Inclusion-Exclusion Method

Every invalid committee belongs to at least one forbidden set.

Simply subtracting the four individual forbidden sets would remove committees multiple times if they belonged to multiple sets.

The inclusion-exclusion principle corrects this overcounting:

1. Each committee violating one restriction is initially subtracted once.
2. A committee violating two restrictions is subtracted twice, so its pairwise intersection adds it back once.
3. A committee violating three restrictions is initially subtracted three times and added back three times through pairwise intersections. It must therefore be subtracted once more through its triple intersection.
4. The same alternating correction continues for four restrictions.

Consequently, every invalid committee contributes exactly zero to the remaining count, while every valid committee contributes exactly one.

### Proof of the **Counting by Cases** Method

The four cases are defined by the exact number of selected students from the special group.

They are mutually exclusive because a committee cannot contain two different exact numbers of special students simultaneously.

They are exhaustive because every committee must contain some number of special students.

Furthermore, a valid committee cannot contain four or five special students: any selection of four or five students from $`A,B,C,D,`$ necessarily contains at least one forbidden adjacent pair.

Therefore, every valid committee belongs to exactly one of the four cases.

Within each case, the multiplicative principle counts every compatible selection of special and ordinary students exactly once.

Since the cases do not overlap and cover all valid committees, adding their counts gives the exact number of valid committees.

## Verification

The result was verified using two independent counting methods:

| Method | Result |
|---|---:|
| Inclusion-Exclusion | 61 |
| Counting by Cases | 61 |

Both methods independently produce:

```math
\boxed{61}
```

Their agreement provides a consistency check for the calculations.

## Mistakes and Improvements

- **Overlapping cases:** My first attempt at counting by cases classified committees according to which forbidden pair they contained. A committee could contain multiple forbidden pairs, meaning it could be counted more than once. I corrected this by classifying committees according to the exact number of selected special students.
- **Incorrect combination count:** When considering committees containing a fixed forbidden pair, I initially underestimated the number of ways to complete the committee. The correct count is \(\binom{7}{2}\), because two additional students must be selected from the seven remaining students.
- **Incomplete inclusion-exclusion calculation:** It was necessary to consider every pairwise intersection, not just the intersections that appeared adjacent in the restriction sequence. I also had to include all triple intersections and the four-set intersection, even when some of them were impossible and contributed zero.
- **Recognizing impossible intersections:** An intersection requiring more students than the committee size must have cardinality zero. Furthermore, every larger intersection containing that impossible intersection must also be empty.

**What I should remember next time:**

1. When using inclusion-exclusion, systematically enumerate every intersection of each size.
2. When using counting by cases, prove that the cases are mutually exclusive and exhaustive.
3. Multiply compatible choices within a case and add the results between cases.
4. Before calculating, look for a classification that simplifies the structure of the problem.

## Reflection

- **What mathematical idea did I learn?** I learned how to apply inclusion-exclusion to four sets and how to construct a direct counting argument using mutually exclusive and exhaustive cases. I also reinforced the multiplicative principle.
- **What made this problem difficult?** The main challenge was managing overlapping restrictions without double-counting. The four-set inclusion-exclusion formula required careful organization of all pairwise and triple intersections.
- **Can I generalize the result?** Yes. Inclusion-exclusion extends to any finite number of sets, with alternating signs. Counting by cases can also be applied whenever a problem can be divided into mutually exclusive and exhaustive categories.
- **What variation would make the problem harder?** Increasing the number of students, changing the committee size, or introducing additional restrictions involving three or more students would make the intersection calculations and case classification more complex.

## References

- **External guidance:** ChatGPT provided conceptual explanations, guided questions, hints, and feedback during the development of both counting methods.
- **Independent work:** The mathematical calculations, identification of intersections, construction of the case classification, and final verification were developed through the problem-solving process.
- No external problem source or solution was used.
