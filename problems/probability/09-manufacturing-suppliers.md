# Problem 09 — Manufacturing Suppliers: Bayes' Theorem

**Category:** Probability  
**Difficulty:** Moderate (3/5)  
**Date:** December 28, 2026  
**Status:** Completed  

## Problem Statement

A manufacturing company receives components from two suppliers.

- Supplier A provides 70% of all components, and 2% of its components are defective.
- Supplier B provides 30% of all components, and 5% of its components are defective.

A component is selected randomly and is found to be defective.

Calculate:

1. The probability that a randomly selected component is defective, $`P(D)`$.
2. The probability that the defective component came from Supplier A, $`P(A\mid D)`$.
3. The probability that the defective component came from Supplier B, $`P(B\mid D)`$.

Interpret the results and explain why the supplier with the higher defect rate does not necessarily account for all, or even most, defective components.

## My Approach

I first identified the prior probabilities associated with each supplier:

```math
P(A)=0.7,\qquad P(B)=0.3
```

Then I identified the conditional probabilities of a component being defective given its supplier:

```math
P(D\mid A)=0.02,\qquad P(D\mid B)=0.05
```

I calculated the joint probabilities for each supplier and the defective-component event by multiplying each supplier's prior probability by its corresponding defect rate.

Next, I applied the Law of Total Probability to calculate the overall probability of selecting a defective component.

Finally, I used Bayes' theorem to determine the probability that the component came from each supplier, given that it was already known to be defective.

## Mathematical Solution

### 1. Define the events and prior probabilities

Let:

- $`A`$: The component came from Supplier A.
- $`B`$: The component came from Supplier B.
- $`D`$: The component is defective.

The prior probabilities are:

```math
P(A)=0.70
```

```math
P(B)=0.30
```

The conditional defect probabilities are:

```math
P(D\mid A)=0.02
```

```math
P(D\mid B)=0.05
```

Since every component comes from exactly one of the two suppliers, $`A`$ and $`B`$ form a partition.

### 2. Calculate the joint probabilities

For Supplier A:

```math
P(A\cap D)=P(A)P(D\mid A)
```

```math
P(A\cap D)=0.70(0.02)
```

```math
\boxed{P(A\cap D)=0.014}
```

For Supplier B:

```math
P(B\cap D)=P(B)P(D\mid B)
```

```math
P(B\cap D)=0.30(0.05)
```

```math
\boxed{P(B\cap D)=0.015}
```

These values represent the probability that a randomly selected component both comes from the corresponding supplier and is defective.

### 3. Calculate the total probability of a defective component

Using the Law of Total Probability:

```math
P(D)=P(A\cap D)+P(B\cap D)
```

Substituting:

```math
P(D)=0.014+0.015
```

Therefore:

```math
\boxed{P(D)=0.029=2.9\%}
```

The overall probability that a randomly selected component is defective is 2.9%.

### 4. Calculate the posterior probability for Supplier A

Using Bayes' theorem:

```math
P(A\mid D)=\frac{P(D\mid A)P(A)}{P(D)}
```

Substituting:

```math
P(A\mid D)=\frac{0.02(0.70)}{0.029}
```

```math
P(A\mid D)=\frac{0.014}{0.029}
```

Thus:

```math
\boxed{P(A\mid D)=\frac{14}{29}\approx48.28\%}
```

### 5. Calculate the posterior probability for Supplier B

Similarly:

```math
P(B\mid D)=\frac{P(D\mid B)P(B)}{P(D)}
```

Substituting:

```math
P(B\mid D)=\frac{0.05(0.30)}{0.029}
```

```math
P(B\mid D)=\frac{0.015}{0.029}
```

Therefore:

```math
\boxed{P(B\mid D)=\frac{15}{29}\approx51.72\%}
```

### 6. Interpret the results

Although Supplier A provides 70% of all components, Supplier B accounts for approximately 51.72% of defective components.

This happens because Supplier B has a higher defect rate:

```math
\frac{5\%}{2\%}=2.5
```

Its defect rate is 2.5 times Supplier A's defect rate.

However, Supplier B provides a smaller proportion of the total components. The final distribution of defective components depends on both the supplier's contribution to total production and its conditional defect rate.

## Proof

The supplier events $`A`$ and $`B`$ are mutually exclusive and exhaustive because every selected component comes from exactly one of the two suppliers.

The defective event $`D`$ can therefore be decomposed into two disjoint cases:

```math
D=(A\cap D)\cup(B\cap D)
```

Since these cases are disjoint:

```math
P(D)=P(A\cap D)+P(B\cap D)
```

By the multiplication rule:

```math
P(A\cap D)=P(A)P(D\mid A)
```

```math
P(B\cap D)=P(B)P(D\mid B)
```

This proves the expression used to calculate the total defect probability.

Once $`P(D)`$ is known, the definition of conditional probability gives:

```math
P(A\mid D)=\frac{P(A\cap D)}{P(D)}
```

and:

```math
P(B\mid D)=\frac{P(B\cap D)}{P(D)}
```

These expressions are precisely the applications of Bayes' theorem used in the solution.

## Verification

An independent verification can be performed by considering a hypothetical batch of 1,000 components.

Supplier A provides:

```math
1000(0.70)=700
```

Expected defective components from A:

```math
700(0.02)=14
```

Supplier B provides:

```math
1000(0.30)=300
```

Expected defective components from B:

```math
300(0.05)=15
```

The total expected number of defective components is:

```math
14+15=29
```

Therefore, the proportions of defective components attributable to each supplier are:

```math
P(A\mid D)=\frac{14}{29}\approx48.28\%
```

```math
P(B\mid D)=\frac{15}{29}\approx51.72\%
```

This independently confirms the results obtained using Bayes' theorem.

As an additional consistency check:

```math
P(A\mid D)+P(B\mid D)=1
```

```math
48.28\%+51.72\%=100\%
```

## Mistakes and Improvements

- **What went wrong?** No substantive mathematical error occurred in the final solution.
- **Why did it happen?** The main conceptual challenge was distinguishing the conditional defect rate from the posterior probability of a supplier being responsible for a defective component.
- **How was it corrected?** I separated the prior probabilities, conditional defect rates, joint probabilities, total defect probability, and posterior probabilities into distinct steps.
- **What should I remember next time?** A higher conditional rate does not automatically imply a proportionally higher contribution to the total. Always consider the prior probability of each scenario when calculating a posterior probability.

## Reflection

- **What mathematical idea did I learn?** Bayes' theorem combines prior probabilities and conditional probabilities to update the probability of a hypothesis after observing evidence.
- **What made this problem difficult?** Interpreting why Supplier B could have a higher defect rate and still account for only a little more than half of all defective components, rather than all of them.
- **Can I generalize the result?** Yes. This method applies to multiple suppliers, manufacturing processes, diagnostic tests, classification problems, and other situations where an observed outcome must be used to infer its possible source.
- **What variation would make the problem harder?** Introduce additional suppliers, different production proportions, multiple defect categories, or several pieces of observed evidence.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
