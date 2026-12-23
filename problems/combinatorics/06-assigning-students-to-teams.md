# Problem 06 — Assigning Students to Project Teams

**Category:** Combinatorics  
**Difficulty:** Moderate-Hard (4/5)  
**Date:** December 22, 2026  
**Status:** Completed

## Problem Statement

Six distinct students must be assigned to three distinct project teams: A, B, and C.

Each student must be assigned to exactly one team, and every team must receive at least one student.

How many different assignments are possible?

## My Approach

I identified that each student could independently choose one of the three teams.

Initially, I considered counting the possible distributions according to the number of students assigned to each team. However, I recognized that the unrestricted assignments could be counted directly using the multiplication principle.

The main challenge was excluding assignments in which one or more teams received no students.

I therefore chose **the principle of inclusion-exclusion** to count the invalid assignments and subtract them from the total number of possible assignments.

## Mathematical Solution

### 1. Count the unrestricted assignments

There are 6 distinct students and 3 distinct teams.

Each student has exactly 3 possible choices.

By the multiplication principle:

```math
|U|=3^6
```

```math
\boxed{|U|=729}
```

### 2. Define the forbidden events

Let:

- $`A`$: Team A receives no students.
- $`B`$: Team B receives no students.
- $`C`$: Team C receives no students.

We need to exclude all assignments belonging to at least one of these events.

The number of invalid assignments is:

```math
|A\cup B\cup C|
```

### 3. Apply inclusion-exclusion

**Individual events**

If one specific team receives no students, each student has only two remaining choices:

```math
|A|=|B|=|C|=2^6=64
```

Therefore:

```math
|A|+|B|+|C|=3(2^6)=192
```

**Pairwise intersections**

If two specific teams receive no students, all six students must be assigned to the remaining team.

There is exactly one possible assignment for each pairwise intersection:

```math
|A\cap B|=|A\cap C|=|B\cap C|=1^6=1
```

Therefore:

```math
|A\cap B|+|A\cap C|+|B\cap C|=3
```

**Triple intersection**

If all three teams receive no students, no student can be assigned anywhere.

This is impossible because all six students must be assigned:

```math
|A\cap B\cap C|=0
```

Combining these terms:

```math
\begin{aligned}
|A\cup B\cup C|
&=3(2^6)-3(1^6)+0\\
&=192-3\\
&=\boxed{189}
\end{aligned}
```

### 4. Count the valid assignments

Subtract the invalid assignments from the unrestricted universe:

```math
N=|U|-|A\cup B\cup C|
```

```math
N=729-189
```

```math
\boxed{N=540}
```

There are **540 valid assignments** in which every team receives at least one student.

## Proof

The inclusion-exclusion principle correctly counts the assignments in which at least one team is empty.

First, every unrestricted assignment is included in the universe because each student independently chooses exactly one of the three teams.

Next, the forbidden events cover every invalid assignment: an assignment is invalid if and only if at least one team receives no students.

However, directly adding the three individual events would count assignments with multiple empty teams more than once.

Inclusion-exclusion corrects this overcounting:

- Individual events are added.
- Pairwise intersections are subtracted.
- The triple intersection is added back.

After removing the complete union of forbidden events from the universe, every remaining assignment has at least one student in each team.

Therefore, the resulting count of 540 is correct.

## Verification

The result can be independently checked by considering the possible team-size distributions.

Since all three teams must receive at least one student and there are six students, the possible distributions are:

- (4, 1, 1)
- (3, 2, 1)
- (2, 2, 2)

Because the teams are distinct, the number of assignments for each distribution must account for which team receives each group size.

**Distribution (4, 1, 1):**

```math
3\cdot\frac{6!}{4!1!1!}=90
\]

**Distribution (3, 2, 1):**

```math
6\cdot\frac{6!}{3!2!1!}=360
```

**Distribution (2, 2, 2):**

```math
\frac{6!}{2!2!2!}=90
```

Adding all possible distributions:

```math
90+360+90=\boxed{540}
```

This independently confirms the inclusion-exclusion result.

## Mistakes and Improvements

- Initially, I tried to approach the problem by counting possible team sizes. I learned that counting unrestricted assignments first is much simpler when every student independently chooses a team.
- I reinforced the distinction between individual forbidden events and their intersections. Assignments with multiple empty teams must not be counted repeatedly.
- When generalizing to four teams, I correctly identified the structure of inclusion-exclusion: 4 individual events, 6 pairwise intersections, 4 triple intersections, and 1 four-way intersection.
- I initially considered whether the number of assignments with exactly two students per team could be obtained by dividing the total valid assignments. I recognized that this requires a separate counting argument.
- I learned to distinguish between labeled teams and unlabeled groups. Interchanging groups does not create a new partition when the groups are indistinguishable, but it does create a different assignment when teams have distinct identities.

## Reflection

- **What mathematical idea did I learn?**

  How to use inclusion-exclusion to count assignments under minimum occupancy restrictions, and how to distinguish between distributions involving labeled and unlabeled groups.

- **What made this problem difficult?**

  Understanding why overlapping forbidden events require corrections, and recognizing when a different counting method is more appropriate.

- **Can I generalize the result?**

  Yes. For \(m\) distinct students assigned to $`n`$ distinct teams, with every team receiving at least one student, inclusion-exclusion gives:

  ```math
  \boxed{
  N=\sum_{k=0}^{n}(-1)^k
  \binom{n}{k}(n-k)^m
  }
  ```

- **What variation would make the problem harder?**

  Introduce different minimum occupancy requirements for each team, or require every team to receive at least two students. This would require a more sophisticated counting approach.

## Additional Exploration: Exactly Two Students per Team

As an extension, I considered the number of assignments in which each of the three teams receives exactly two students.

First, select two students for Team A:

```math
\binom62=15
```

Then select two of the remaining four students for Team B:

```math
\binom42=6
```

The remaining two students must go to Team C:

```math
\binom22=1
```

By the multiplication principle:

```math
N_{\text{exactly 2}}=
\binom62\binom42\binom22
```

```math
=15\cdot6\cdot1
```

```math
\boxed{N_{\text{exactly 2}}=90}
```

This is an extension of the original problem, not a replacement for its main result.

If the three groups were indistinguishable rather than labeled teams, each partition would be counted $`3!`$ times:

```math
\frac{90}{3!}=\boxed{15}
```

This illustrates why the distinction between labeled and unlabeled groups matters in combinatorial counting.

## References

- **External guidance:** ChatGPT provided conceptual explanations, guided questions, hints, and feedback during the development of both counting methods.
- **Independent work:** The mathematical calculations, identification of intersections, construction of the case classification, and final verification were developed through the problem-solving process.
- No external problem source or solution was used.
