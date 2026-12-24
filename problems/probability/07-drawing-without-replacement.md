# Problem 07 — Drawing Without Replacement

**Category:** Probability  
**Difficulty:** Easy-Moderate (2/5)  
**Date:** December 23, 2026  
**Status:** Completed

## Problem Statement

An urn contains 8 balls:
- 5 red balls.
- 3 blue balls.

Two balls are drawn consecutively without replacement.

Calculate the probability of obtaining exactly one red ball and one blue ball, regardless of the order in which they are drawn.

## My Approach

I initially identified the sample space as 8, corresponding to the total number of balls in the urn.

I considered the two possible orders separately:

1. Red followed by blue:
   - Probability of drawing red first: $`5/8`$.
   - After removing one red ball, 7 balls remain: 4 red and 3 blue.
   - Conditional probability of drawing blue second: $`3/7`$.

2. Blue followed by red:
   - Probability of drawing blue first: $`3/8`$.
   - After removing one blue ball, 7 balls remain: 5 red and 2 blue.
   - Conditional probability of drawing red second: $`5/7`$.

I recognized that both orders were possible and that they represented mutually exclusive cases.

The initial confusion was treating the number of balls available in the first draw as the size of the sample space for the entire experiment.

## Mathematical Solution

### 1. Define the sample space

Since the balls are individually distinguishable and the order of extraction matters, each outcome is an ordered pair of distinct balls.

There are 8 possibilities for the first draw and 7 for the second:

```math
|\Omega|=8\cdot 7=56
```

### 2. Define the events

Let:

- $`R_1`$: the first ball is red.
- $`B_1`$: the first ball is blue.
- $`R_2`$: the second ball is red.
- $`B_2`$: the second ball is blue.

The desired event can occur through two possible orders.

### 3. Case 1: Red followed by blue

```math
P(R_1)=\frac58
```

After the first red ball is removed, 7 balls remain, including 3 blue balls.

```math
P(B_2\mid R_1)=\frac37
```

Using the multiplication rule:

```math
P(R_1\cap B_2)
=
P(R_1)P(B_2\mid R_1)
```

```math
=\frac58\cdot\frac37
=\frac{15}{56}
```

### 4. Case 2: Blue followed by red

```math
P(B_1)=\frac38
```

After the first blue ball is removed, 7 balls remain, including 5 red balls.

```math
P(R_2\mid B_1)=\frac57
```

Therefore:

```math
P(B_1\cap R_2)
=
P(B_1)P(R_2\mid B_1)
```

```math
=\frac38\cdot\frac57
=\frac{15}{56}
```

### 5. Combine the cases

The two cases are mutually exclusive because the first ball cannot be both red and blue.

Therefore, their probabilities can be added:

```math
P(\text{exactly one red and one blue})
=
P(R_1\cap B_2)+P(B_1\cap R_2)
```

```math
=\frac{15}{56}+\frac{15}{56}
```

```math
\boxed{P=\frac{15}{28}\approx 0.5357}
```

The probability is approximately $`53.57\%`$.

## Proof

Every favorable outcome must contain exactly one red ball and one blue ball.

There are only two possible mutually exclusive arrangements:

- Red followed by blue.
- Blue followed by red.

These cases cover every favorable outcome, and neither case overlaps with the other.

Since the sample space consists of ordered pairs of distinct balls, both cases are counted correctly by the multiplication rule.

Adding their probabilities therefore gives the probability of the complete desired event, without omission or double-counting.

## Verification

An independent combinatorial argument can verify the result without considering the order of extraction.

The total number of ways to choose 2 balls from 8 is:

```math
\binom82=28
```

To obtain exactly one red and one blue:

- Choose 1 of the 5 red balls.
- Choose 1 of the 3 blue balls.

The number of favorable combinations is:

```math
\binom51\binom31=5\cdot3=15
```

Thus:

```math
P=\frac{15}{28}
```

Both methods produce the same result:

```math
\boxed{\frac{15}{28}}
```

## Mistakes and Improvements

- **What went wrong?** Initially, I identified the sample space as 8 instead of considering the complete two-stage experiment.
- **Why did it happen?** I confused the number of available outcomes in the first draw with the number of possible ordered outcomes across both draws.
- **How was it corrected?** I applied the multiplication principle: 8 possibilities for the first draw and 7 for the second, giving 56 ordered outcomes.
- **What should I remember next time?** Before calculating probabilities, define the complete experiment and determine whether order matters. In sequential experiments without replacement, the available outcomes change after each draw.

## Reflection

- **What mathematical idea did I learn?** How conditional probability and the multiplication rule describe sequential random experiments without replacement.
- **What made this problem difficult?** Correctly defining the sample space and understanding how the composition of the urn changes after each extraction.
- **Can I generalize the result?** Yes. For an urn containing $`r`$ red balls and $`b`$ blue balls, with two draws without replacement:

```math
P(\text{one red and one blue})
=
\frac{r}{r+b}\frac{b}{r+b-1}
+
\frac{b}{r+b}\frac{r}{r+b-1}
```

Simplifying:

```math
\boxed{
P=\frac{2rb}{(r+b)(r+b-1)}
}
```

- **What variation would make the problem harder?** Drawing three or more balls and calculating the probability of obtaining an exact number of balls of each color, or introducing conditional information about the outcomes.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
