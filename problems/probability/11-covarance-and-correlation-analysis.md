# Problem 11 — Covariance and Correlation Analysis

**Category:** Probability & Statistics  
**Difficulty:** Moderate (3/5)  
**Date:** January 1, 2027  
**Status:** Completed  

## Problem Statement

Consider the following four observations of two random variables, $`X`$ and $`Y`$, where each pair is equally likely:

| Observation | X | Y |
|---|---:|---:|
| 1 | 1 | 2 |
| 2 | 2 | 4 |
| 3 | 3 | 5 |
| 4 | 4 | 9 |

Calculate and interpret:

1. The expected value of each variable.
2. The covariance between $`X`$ and $`Y`$.
3. The variance and standard deviation of each variable.
4. The Pearson correlation coefficient.

Determine the direction and strength of the linear relationship between the two variables.

## My Approach

I first calculated the expected value of each variable using the probability of each observation.

Then, I calculated the deviations from the expected values and multiplied the corresponding deviations to obtain the products needed for covariance.

After calculating covariance, I determined the variance and standard deviation of each variable. Finally, I used these values to calculate the Pearson correlation coefficient and interpret the relationship between the variables.

## Mathematical Solution

### 1. Expected Values

Since all four observations have the same probability:

```math
P(X=x_i,Y=y_i)=\frac{1}{4}
```

For $X$:

```math
E[X]=\frac{1+2+3+4}{4}=2.5
```

For $`Y`$:

```math
E[Y]=\frac{2+4+5+9}{4}=5
```

### 2. Covariance

The covariance formula is:

```math
Cov(X,Y)=E[(X-E[X])(Y-E[Y])]
```

First, calculate the deviations:

| Observation | X − E[X] | Y − E[Y] |
|---|---:|---:|
| 1 | -1.5 | -3 |
| 2 | -0.5 | -1 |
| 3 | 0.5 | 0 |
| 4 | 1.5 | 4 |

Then, multiply the corresponding deviations:

| Observation | Product |
|---|---:|
| 1 | 4.5 |
| 2 | 0.5 |
| 3 | 0 |
| 4 | 6 |

Calculate the expected value of these products:

```math
Cov(X,Y)=\frac{4.5+0.5+0+6}{4}
```

```math
\boxed{Cov(X,Y)=2.75}
```

The positive covariance indicates that the variables tend to move in the same direction.

### 3. Variance and Standard Deviation

The variance can be calculated using:

```math
Var(X)=E[X^2]-(E[X])^2
```

For $`X`$:

```math
E[X^2]=\frac{1^2+2^2+3^2+4^2}{4}=7.5
```

```math
Var(X)=7.5-(2.5)^2
```

```math
\boxed{Var(X)=1.25}
```

For $Y$:

```math
E[Y^2]=\frac{2^2+4^2+5^2+9^2}{4}=31.5
```

```math
Var(Y)=31.5-(5)^2
```

```math
\boxed{Var(Y)=6.5}
```

The standard deviation is the square root of the variance:

```math
SD(X)=\sqrt{1.25}\approx1.1180
```

```math
SD(Y)=\sqrt{6.5}\approx2.5495
```

### 4. Pearson Correlation Coefficient

The Pearson correlation coefficient is calculated as:

```math
\rho=\frac{Cov(X,Y)}{SD(X)\cdot SD(Y)}
```

Substituting the calculated values:

```math
\rho=\frac{2.75}{\sqrt{1.25}\cdot\sqrt{6.5}}
```

```math
\boxed{\rho\approx0.9647}
```

The result is close to $`1`$, indicating a very strong positive linear association between the variables. However, it is not a perfect linear correlation.

## Proof

The covariance identity can be derived by expanding its definition:

```math
Cov(X,Y)=E[(X-E[X])(Y-E[Y])]
```

Expanding the product:

```math
=E[XY-XE[Y]-YE[X]+E[X]E[Y]]
```

Using the linearity of expectation:

```math
=E[XY]-E[X]E[Y]-E[Y]E[X]+E[X]E[Y]
```

Therefore:

```math
\boxed{Cov(X,Y)=E[XY]-E[X]E[Y]}
```

This identity provides an alternative way to calculate covariance.

The Pearson correlation coefficient normalizes covariance by dividing it by the product of the standard deviations. This makes the result independent of the measurement units and constrains it to the interval $`[-1,1]`$, provided both variables have nonzero standard deviation.

## Verification

The variance calculations can also be verified using the definition based on squared deviations.

For $`X`$:

```math
Var(X)=\frac{(-1.5)^2+(-0.5)^2+(0.5)^2+(1.5)^2}{4}
```

```math
Var(X)=\frac{2.25+0.25+0.25+2.25}{4}=1.25
```

For $`Y`$:

```math
Var(Y)=\frac{(-3)^2+(-1)^2+0^2+4^2}{4}
```

```math
Var(Y)=\frac{9+1+0+16}{4}=6.5
```

Both results match the values obtained using the alternative variance formula.

The final correlation coefficient is also consistent with the positive covariance and the strong positive association observed in the data.

## Mistakes and Improvements

During the calculations, I initially confused squaring the expected value with squaring each probability-weighted term separately. I corrected this by calculating the expected value first and then squaring the complete result.

I also needed to distinguish between the product of deviations for one observation and the covariance itself. A single product contributes to the covariance calculation, but covariance is the expected value of all these products.

These corrections helped reinforce the importance of applying the formulas in the correct order and interpreting each intermediate result appropriately.

## Reflection

This exercise helped me understand how covariance and correlation describe the relationship between two random variables.

Covariance indicates the direction in which two variables tend to vary together, while correlation also measures the strength of their linear association using a standardized scale.

I also learned that a strong correlation does not establish causation. It describes an association between variables, but additional evidence is necessary to determine whether one variable causes changes in the other.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
