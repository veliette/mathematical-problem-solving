# Problem 08 — Two-Box Probability: Law of Total Probability and Bayes' Theorem

**Category:** Probability  
**Difficulty:** Moderate (3/5)  
**Date:** December 28, 2026  
**Status:** Completed  

## Problem Statement

Two boxes are selected with equal probability. One ball is then drawn randomly from the selected box.

- Box A contains 4 red balls and 2 blue balls.
- Box B contains 1 red ball and 5 blue balls.

Let:
- $`A`$: Box A is selected.
- $`B`$: Box B is selected.
- $`R`$: A red ball is drawn.

Answer the following questions:

1. Calculate the probability of drawing a red ball, $`P(R)`$.
2. Given that a red ball was drawn, calculate the probability that Box A was selected, $`P(A\mid R)`$.
3. Explain how observing the drawn color changes the probability of the selected box.

## My Approach

I first identified that selecting Box A or Box B represented two mutually exclusive and exhaustive scenarios. Since both boxes were equally likely to be selected, each had probability $`1/2`$.

I calculated the conditional probabilities of drawing a red ball from each box. Initially, I used the joint probability and the conditional probability formula to obtain these values. Although this method was correct, it was more complicated than necessary because the composition of each box directly provided the conditional probabilities.

After calculating the joint probabilities, I added their contributions to obtain the total probability of drawing a red ball.

Finally, I applied Bayes' theorem to reverse the conditioning: instead of asking for the probability of drawing red given that a particular box was selected, I asked for the probability that a particular box had been selected given that a red ball was observed.

## Mathematical Solution

### 1. Define the prior probabilities

The boxes are equally likely to be selected:

```math
P(A)=P(B)=\frac{1}{2}
```

Since exactly one box is selected, $`A`$ and $`B`$ form a partition of the sample space.

### 2. Calculate the conditional probabilities

For Box A:

```math
P(R\mid A)=\frac{4}{6}=\frac{2}{3}
``` 

For Box B:

```math
P(R\mid B)=\frac{1}{6}
```

### 3. Calculate the joint probabilities

Using the multiplication rule:

```math
P(A\cap R)=P(A)P(R\mid A)
```

```math
P(A\cap R)=\frac{1}{2}\cdot\frac{2}{3}
=\frac{1}{3}
```

Similarly:

```math
P(B\cap R)=P(B)P(R\mid B)
```

```math
P(B\cap R)=\frac{1}{2}\cdot\frac{1}{6}
=\frac{1}{12}
```

### 4. Apply the Law of Total Probability

Since the boxes form a partition:

```math
P(R)=P(A\cap R)+P(B\cap R)
```

Therefore:

```math
P(R)=\frac{1}{3}+\frac{1}{12}
```

```math
\boxed{P(R)=\frac{5}{12}}
```

The probability of drawing a red ball, without knowing which box was selected, is $`5/12`$.

### 5. Apply Bayes' Theorem

We now calculate the probability that Box A was selected, given that a red ball was drawn:

```math
P(A\mid R)=\frac{P(R\mid A)P(A)}{P(R)}
```

Substituting:

```math
P(A\mid R)=
\frac{\frac{2}{3}\cdot\frac{1}{2}}{\frac{5}{12}}
```

```math
P(A\mid R)=\frac{\frac{1}{3}}{\frac{5}{12}}
```

Thus:

```math
\boxed{P(A\mid R)=\frac{4}{5}=80\%}
```

The initial probability of selecting Box A was $50\%$. After observing a red ball, the probability increases to $`80\%`$.

## Proof

Because exactly one of the two boxes must be selected, and the selection events cannot occur simultaneously, $`A`$ and $`B`$ partition the sample space.

The event of drawing a red ball can therefore occur through exactly two disjoint cases:

- Box A is selected and a red ball is drawn.
- Box B is selected and a red ball is drawn.

Consequently, these joint probabilities can be added without overlap:

```math
P(R)=P(A\cap R)+P(B\cap R)
```

By the multiplication rule, each joint probability is the product of the probability of selecting its box and the conditional probability of drawing red from that box.

Bayes' theorem follows directly from the definition of conditional probability:

```math
P(A\mid R)=\frac{P(A\cap R)}{P(R)}
```

Substituting $`P(A\cap R)=P(R\mid A)P(A)`$ produces the Bayes formula used above.

Therefore, both calculations follow from the definitions and rules of probability.

## Verification

An independent verification can be performed using 12 equally likely combinations of box-selection and ball-selection proportions.

The probability of drawing red is:

```math
\frac{1}{2}\cdot\frac{4}{6}
+
\frac{1}{2}\cdot\frac{1}{6}
=
\frac{4}{12}+\frac{1}{12}
=
\frac{5}{12}
```

For the posterior probability, the red-draw contribution from Box A is $`1/3`$, while the total red-draw probability is $`5/12`$:

```math
P(A\mid R)=
\frac{\frac{1}{3}}{\frac{5}{12}}
=
\frac{4}{5}
```

The posterior is also consistent with the evidence: a red ball is more likely to come from Box A because its proportion of red balls is higher.

Finally, the posterior probabilities for both boxes sum to one:

```math
P(A\mid R)+P(B\mid R)=
\frac{4}{5}+\frac{1}{5}=1
```

## Mistakes and Improvements

- **What went wrong?** My initial calculation of conditional probabilities used joint probabilities and division, even though the box compositions gave the conditional probabilities directly.
- **Why did it happen?** I focused on applying the general formula instead of identifying the information already provided by the problem.
- **How was it corrected?** I recognized that once a box is selected, the relevant

## Reflection

- **What mathematical idea did I learn?** The Law of Total Probability combines the contributions of mutually exclusive and exhaustive scenarios. Bayes' theorem reverses conditional reasoning and updates an initial probability after observing evidence.
- **What made this problem difficult?** Understanding the difference between $`P(A\cap R)`$ and $`P(A\mid R)`$, and interpreting how the observed color changes the probability of the selected box.
- **Can I generalize the result?** Yes. For any finite partition of the sample space, the total probability of an event can be calculated by summing its conditional probabilities weighted by the probability of each partition event. Bayes' theorem can then update the probability of any partition event given that evidence.
- **What variation would make the problem harder?** Use unequal prior probabilities for the boxes, introduce more than two boxes, or ask for the posterior probability after observing a blue ball instead.

## References

- Used Assistance for conceptual clarification and feedback on the mathematical reasoning and written explanation.
- The problem-solving process included independent attempts, guided corrections, and verification through variations of the original problem.
- No external mathematical references were used.
