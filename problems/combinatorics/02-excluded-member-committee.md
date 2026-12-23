# Problem 02 — Counting Committees with Incompatible Members

**Category:** Combinatorics  
**Difficulty:** Easy–Moderate (2/5)  
**Date:** December 19, 2026  
**Status:** Completed  

## Problem Statement

A university has 8 distinct students. A committee of 3 students must be formed. Ana and Bruno are classmates who cannot serve together on the same committee.

How many different committees can be formed?

## My Approach

I used the complementary counting principle to determine the number of valid committees.

First, I counted all possible committees of 3 students using combinations. Then, I counted the forbidden committees containing both Ana and Bruno. Finally, I subtracted the forbidden cases from the total number of possible committees to obtain the number of valid committees.

## Mathematical Solution

## Mathematical Solution

**Step 1. Count all possible committees.**

There are 8 distinct students, and we must select 3. Since the order of selection does not matter:

```math
\binom{8}{3}=\frac{8!}{3!5!}=56
```

**Step 2. Count the forbidden committees.**

A committee is forbidden if it contains both Ana and Bruno.

Since Ana and Bruno are already selected, we only need to choose 1 additional student from the remaining 6:

```math
\binom{6}{1}=6
```

**Step 3. Subtract the forbidden committees.**

```math
56-6=\boxed{50}
```

**Final Answer: There are 50 valid committees**.

## Proof

Every possible committee is included in the initial count of 56 committees.

A committee is invalid if and only if it contains both Ana and Bruno. Since these two students occupy two of the three committee positions, every invalid committee must contain exactly one additional student selected from the remaining six students.

Therefore, there are exactly 6 invalid committees.

Since every invalid committee is counted once in the initial total, and no valid committee belongs to the forbidden group, subtracting the invalid committees leaves exactly the valid committees.

Thus, the number of valid committees is:

```math
56-6=50
```

## Verification

The result can be verified by dividing all valid committees into two mutually exclusive groups.

**Group 1: Committees containing neither Ana nor Bruno.**

There are 6 remaining students, and all 3 committee positions must be filled:

```math
\binom{6}{3}=20
```

**Group 2: Committees containing exactly one of Ana or Bruno.**

- Only Ana is included:

```math
\binom{6}{2}=15
```

- Only Bruno is included:

```math
\binom{6}{2}=15
```

Therefore:

```math
15+15=30
```

**Final verification:**

```math
20+30=\boxed{50}
```

Both groups are mutually exclusive and together contain every valid committee. Therefore, the result is verified.

## Mistakes and Improvements

**1. Confusing committee positions with available candidates.**

Initially, I considered the number of committee positions instead of the number of students available for selection.

**Improvement:** I learned to identify the available candidates and the remaining committee positions separately before applying a combination formula.

**2. Incorrectly identifying the number of positions to fill.**

When counting committees containing neither Ana nor Bruno, I initially considered selecting only one additional student instead of three.

**Improvement:** I learned that excluded students do not occupy committee positions. Therefore, all three positions must be filled using the six remaining candidates.

## Reflection

This problem helped me reconnect with set theory concepts that I had previously studied in algebra, particularly the idea of identifying and separating different groups of outcomes.

I realized that solving combinatorics problems is not just about applying formulas. It is also important to understand the conditions of the problem, identify the possible cases, and determine which counting method is appropriate for each situation.

I also learned to distinguish between available candidates and remaining committee positions, which is essential when working with combinations.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
