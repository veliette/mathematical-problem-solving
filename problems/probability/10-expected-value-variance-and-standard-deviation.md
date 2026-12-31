# Problem 10 — Expected Value, Variance & Standard Deviation

**Category:** Probability & Mathematical Statistics  
**Difficulty:** Moderate (3/5)  
**Date:** December 30, 2026  
**Status:** Completed  

## Problem Statement

A company records the number of orders received during a given time interval. Let $`X`$ represent the number of orders received.

The probability distribution of $`X`$ is:

| $`x`$ | $`P(X=x)`$ |
|---:|---:|
| 0 | 0.2 |
| 1 | 0.3 |
| 2 | 0.3 |
| 3 | 0.2 |

Determine:

1. The expected value $`E[X]`$.
2. The second moment \$`E[X^2]`$.
3. The variance $`\operatorname{Var}(X)`$.
4. The standard deviation $`\sigma_X`$.
5. Interpret the results in the context of the problem.

## My Approach

I first verified whether the probability distribution was valid by checking that:

- Every probability was between 0 and 1.
- The sum of all probabilities was equal to 1.

Then, I calculated the expected value by multiplying each possible value by its corresponding probability and adding the products.

To calculate the variance, I used the identity:

```math
\operatorname{Var}(X)=E[X^2]-(E[X])^2
```

Finally, I calculated the standard deviation as the square root of the variance.

## Mathematical Solution

### 1. Probability Distribution Validation

Every probability satisfies:

```math
0\leq P(X=x)\leq 1
```

The sum of probabilities is:

```math
0.2+0.3+0.3+0.2=1
```

Therefore, the distribution is valid.

### 2. Expected Value

For a discrete random variable:

```math
E[X]=\sum_x xP(X=x)
```

Substituting the values:

```math
E[X]=0(0.2)+1(0.3)+2(0.3)+3(0.2)
```

```math
E[X]=0+0.3+0.6+0.6
```

```math
\boxed{E[X]=1.5}
```

The expected number of orders per interval is 1.5.

### 3. Second Moment

The second moment is calculated by squaring each possible value before multiplying it by its probability:

```math
E[X^2]=\sum_x x^2P(X=x)
```

```math
E[X^2]=0^2(0.2)+1^2(0.3)+2^2(0.3)+3^2(0.2)
```

```math
E[X^2]=0+0.3+1.2+1.8
```

```math
\boxed{E[X^2]=3.3}
```

### 4. Variance

The variance measures the expected squared deviation from the expected value.

Using the computational identity:

```math
\operatorname{Var}(X)=E[X^2]-(E[X])^2
```

Substituting:

```math
\operatorname{Var}(X)=3.3-(1.5)^2
```

```math
=3.3-2.25
```

```math
\boxed{\operatorname{Var}(X)=1.05}
```

### 5. Standard Deviation

The standard deviation is the square root of the variance:

```math
\sigma_X=\sqrt{\operatorname{Var}(X)}
```

```math
\sigma_X=\sqrt{1.05}
```

```math
\boxed{\sigma_X\approx1.0247}
```

Rounded to two decimal places:

```math
\boxed{\sigma_X\approx1.02}
```

### 6. Interpretation

- **Expected value (1.5):** The theoretical average number of orders received per interval is 1.5.
- **Variance (1.05):** The squared deviations from the expected value have an average of 1.05, weighted by their probabilities.
- **Standard deviation (1.02):** The dispersion is approximately 1.02 orders, expressed in the original measurement scale.

The expected value does not need to be an attainable outcome. In this example, the variable can only take integer values from 0 to 3, even though its expected value is 1.5.

## Proof

The expectation is the probability-weighted average of all possible outcomes.

The variance can be expressed as:

```math
\operatorname{Var}(X)=E[(X-\mu)^2]
```

Expanding the square:

```math
=E[X^2-2\mu X+\mu^2]
```

By linearity of expectation:

```math
=E[X^2]-2\mu E[X]+\mu^2
```

Since \(\mu=E[X]\):

```math
=E[X^2]-2\mu^2+\mu^2
```

Therefore:

```math
\boxed{\operatorname{Var}(X)=E[X^2]-(E[X])^2}
```

The standard deviation is the nonnegative square root of the variance, returning the measurement to the original units.

## Verification

The variance can also be calculated directly using the squared deviations from the mean.

Since:

```math
\mu=1.5
```

Then:

```math
\operatorname{Var}(X)=\sum_x (x-\mu)^2P(X=x)
```

Substituting:

```math
=(0-1.5)^2(0.2)
+(1-1.5)^2(0.3)
+(2-1.5)^2(0.3)
+(3-1.5)^2(0.2)
```

```math
=2.25(0.2)+0.25(0.3)+0.25(0.3)+2.25(0.2)
```

```math
=0.45+0.075+0.075+0.45
```

```math
\boxed{\operatorname{Var}(X)=1.05}
```

Both methods produce the same result, independently confirming the calculation.

## Mistakes and Improvements

- **What went wrong?** Initially, I confused $`E[X^2]`$ with the square of the weighted products, calculating $`(xP(X=x))^2`$.
- **Why did it happen?** I misunderstood the order of operations in the second moment.
- **How was it corrected?** I clarified that each possible value must be squared first and then multiplied by its probability.
- **What should I remember next time?** The distinction between $`E[X^2]`$ and $`(E[X])^2`$ is essential. They are generally not equal.

## Reflection

- **What mathematical idea did I learn?** I learned how expected value, variance, and standard deviation describe different properties of a discrete probability distribution.
- **What made this problem difficult?** Understanding the difference between the second moment and the square of the expected value.
- **Can I generalize the result?** Yes. The same formulas apply to any discrete random variable with a valid probability distribution and finite second moment.
- **What variation would make the problem harder?** Comparing two probability distributions with the same expected value but different variances, or calculating these measures for a distribution with more possible outcomes.

Two random variables can have the same expected value but different variances because their probability distributions can assign different weights to values at different distances from their respective means.

The expected value describes the center, while variance describes the dispersion around that center.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
