# UCS751: Modeling and Simulation - Assignment 2

**Name:** Jasmol Arora  
**Roll No.:** 102497024

## Files

| File | What it is |
|---|---|
| [UCS751_Assignment2.pdf](UCS751_Assignment2.pdf) | Full solutions (PDF) |
| [UCS751_Assignment2.docx](UCS751_Assignment2.docx) | Full solutions (Word) |

## Solutions

### Question 1: Simulation of an (M, N) Periodic Review Inventory System

#### (a) Simulation table (12 days)

Given: M = 12 units, N = 4 days, so the inventory is reviewed at the end of Days 4, 8 and 12. Day 1 starts with 12 units and nothing on order. Unmet demand is lost.

Rules I used for each day:

> Beginning Inventory = previous Ending Inventory + any order that arrives that morning
>
> Ending Inventory = max(Beginning Inventory − Demand, 0) and Shortage = max(Demand − Beginning Inventory, 0)
>
> On a review day: Order Qty = M − Ending Inventory, and an order placed at the end of day d with lead time L arrives at the start of day d + L + 1

At each review there was no order still outstanding (the Day 4 order came on Day 6 and the Day 8 order came on Day 11), so the order quantity is simply 12 minus the ending inventory.

| **Day** | **Order Received** | **Beginning Inventory** | **Demand** | **Ending Inventory** | **Shortage (Lost)** | **Order Qty** | **Lead Time L** |
|---------|--------------------|-------------------------|------------|----------------------|---------------------|---------------|-----------------|
| 1       | \-                 | 12                      | 4          | 8                    | 0                   | \-            | \-              |
| 2       | \-                 | 8                       | 2          | 6                    | 0                   | \-            | \-              |
| 3       | \-                 | 6                       | 3          | 3                    | 0                   | \-            | \-              |
| 4       | \-                 | 3                       | 2          | 1                    | 0                   | 11            | 1               |
| 5       | \-                 | 1                       | 3          | 0                    | 2                   | \-            | \-              |
| 6       | 11                 | 11                      | 4          | 7                    | 0                   | \-            | \-              |
| 7       | \-                 | 7                       | 1          | 6                    | 0                   | \-            | \-              |
| 8       | \-                 | 6                       | 2          | 4                    | 0                   | 8             | 2               |
| 9       | \-                 | 4                       | 5          | 0                    | 1                   | \-            | \-              |
| 10      | \-                 | 0                       | 3          | 0                    | 3                   | \-            | \-              |
| 11      | 8                  | 8                       | 2          | 6                    | 0                   | \-            | \-              |
| 12      | \-                 | 6                       | 1          | 5                    | 0                   | 7             | 0               |
| Total   | 19                 |                         | 32         | 46                   | 6                   | 26            |                 |

Orders placed:

> Day 4: 12 − 1 = 11 units, L = 1, arrives start of Day 4 + 1 + 1 = Day 6
>
> Day 8: 12 − 4 = 8 units, L = 2, arrives start of Day 8 + 2 + 1 = Day 11
>
> Day 12: 12 − 5 = 7 units, L = 0, arrives start of Day 13 (outside the 12-day run)

Shortages happen on Day 5 (2 units), Day 9 (1 unit) and Day 10 (3 units), because stock ran out before the replenishment arrived.

#### (b) Performance measures and cost

Sum of ending inventory = 8 + 6 + 3 + 1 + 0 + 7 + 6 + 4 + 0 + 0 + 6 + 5 = 46 units

**Average ending inventory = 46 / 12 = 3.83 units per day**

Total demand = 32 units, total lost sales = 2 + 1 + 3 = 6 units, so demand satisfied = 26 units.

**Service level = 26 / 32 = 0.8125 (81.25%)**

Assumptions: holding cost is charged on each day's ending inventory, and ordering cost is charged for every order placed in the 12 days (including the Day 12 order, even though it arrives on Day 13).

> Ordering cost = 3 orders × ₹120 = ₹360
>
> Holding cost = 46 unit-days × ₹3 = ₹138
>
> Shortage cost = 6 units × ₹25 = ₹150

**∴ Total cost = 360 + 138 + 150 = ₹648**

(Without the Day 12 order it would be ₹528.)

#### (c) Disadvantages vs limitations of simulation

Disadvantages are practical drawbacks of using simulation, and they can be reduced with more skill, money, time or better software. Limitations are built into the method itself and stay there even if the model is built perfectly.

**Disadvantages (practical, can be reduced):**

> 1\. Needs special training: model building is partly an art, and two people can build quite different models of the same system.
>
> 2\. Results are hard to interpret: outputs are random variables, so it is hard to say whether a result comes from the system's logic or just from randomness.
>
> 3\. Time and cost: data collection, coding, validation and output analysis take a lot of effort. Cutting corners gives a model that cannot be trusted.
>
> 4\. Misuse: simulation is sometimes used where a simple analytical (queuing or inventory) formula would give the answer faster.

These are reduced today by simulation packages with ready templates, faster computers and built-in output analysis tools.

**Inherent limitations (cannot be removed):**

> 1\. It does not optimise: a simulation only evaluates the alternatives we give it ("what if"). It never tells us directly which policy is best, so finding a good (M, N) means running and comparing many alternatives.
>
> 2\. Answers are only estimates: every output has sampling error, so we always need replications and confidence intervals. We never get an exact value.
>
> 3\. Only as good as the model and data: wrong assumptions or poor input distributions give wrong answers no matter how long we run it (garbage in, garbage out).
>
> 4\. Results are specific: each run answers one set of inputs. Unlike an analytical model, it gives no general formula showing how the output depends on the parameters.

### Question 2: Statistical Testing of Pseudo-Random Number Generators

#### (a) Chi-square test

**H₀:** the numbers are uniformly distributed on \[0, 1\].

**H₁:** the numbers are not uniformly distributed on \[0, 1\].

With N = 20 and n = 4 equal intervals, the expected count in each interval is Eᵢ = N/n = 20/4 = 5.

| **Interval**   | **Numbers falling in it**                | **Oᵢ** | **Eᵢ** | **(Oᵢ − Eᵢ)²/Eᵢ** |
|----------------|------------------------------------------|--------|--------|-------------------|
| \[0.00, 0.25)  | 0.23, 0.14, 0.19                         | 3      | 5      | 0.8               |
| \[0.25, 0.50)  | 0.32, 0.45, 0.38, 0.42, 0.28             | 5      | 5      | 0.0               |
| \[0.50, 0.75)  | 0.58, 0.74, 0.61, 0.67, 0.50, 0.71, 0.63 | 7      | 5      | 0.8               |
| \[0.75, 1.00\] | 0.89, 0.82, 0.91, 0.85, 0.77             | 5      | 5      | 0.0               |
| Total          |                                          | 20     | 20     | 1.6               |

χ²₀ = Σ (Oᵢ − Eᵢ)²/Eᵢ = (4 + 0 + 4 + 0)/5 = **1.6**

Degrees of freedom = n − 1 = 3, critical value χ²(0.05, 3) = 7.815.

Since 1.6 \< 7.815, **we fail to reject H₀**. At α = 0.05 there is no evidence that the numbers are non-uniform.

#### (b) Runs up and down test

**H₀:** the numbers are independent. **H₁:** the numbers are not independent.

A '+' is written when a number is larger than the one before it and a '−' when it is smaller (19 signs for 20 numbers):

| i    | 1    | 2    | 3    | 4    | 5    | 6    | 7    | 8    | 9    | 10   |
|----------|------|------|------|------|------|------|------|------|------|------|
| **R(i)** | 0.32 | 0.58 | 0.74 | 0.89 | 0.45 | 0.61 | 0.23 | 0.14 | 0.67 | 0.82 |
| **Sign** |      | \+   | \+   | \+   | −    | \+   | −    | −    | \+   | \+   |

| i    | 11   | 12   | 13   | 14   | 15   | 16   | 17   | 18   | 19   | 20   |
|----------|------|------|------|------|------|------|------|------|------|------|
| **R(i)** | 0.91 | 0.50 | 0.38 | 0.71 | 0.85 | 0.42 | 0.19 | 0.63 | 0.77 | 0.28 |
| **Sign** | \+   | −    | −    | \+   | \+   | −    | −    | \+   | \+   | −    |

Sign sequence: + + + \| − \| + \| − − \| + + + \| − − \| + + \| − − \| + + \| −

Counting the groups of identical signs gives **a = 10 runs**.

For N = 20, the number of runs a is approximately normal with:

> Mean μₐ = (2N − 1)/3 = (40 − 1)/3 = 13
>
> Variance σₐ² = (16N − 29)/90 = (320 − 29)/90 = 3.2333, so σₐ = 1.7981

Z₀ = (a − μₐ)/σₐ = (10 − 13)/1.7981 = **−1.668**

Since \|Z₀\| = 1.668 \< 1.96, **we fail to reject H₀**. There is no evidence against independence at α = 0.05 (though there are slightly fewer runs than expected).

#### (c) Why passing the tests is not proof

Failing to reject H₀ only means the sample did not give enough evidence against it. It is not proof that H₀ is true. Some specific reasons here:

> 1\. Small sample: with only 20 numbers the tests have low power, so a fairly bad generator can still pass.
>
> 2\. Only two properties checked: chi-square checks 1-D frequency and runs up/down checks one kind of ordering. Other patterns such as autocorrelation at lag k, gaps, poker patterns or the multi-dimensional lattice structure (like RANDU) are not tested at all.
>
> 3\. Deterministic by design: a pseudo-random generator produces the same sequence from the same seed, so it is never truly random. The most we can say is that it has not failed the tests we tried.
>
> 4\. Type II error: at α = 0.05 there is always some chance of accepting a bad generator.

**Mersenne Twister vs LCG:** MT19937 has an extremely long period of 2<sup>19937</sup> − 1 and is equidistributed in up to 623 dimensions. A classical LCG has period at most m (around 2<sup>31</sup> to 2<sup>32</sup>) and its consecutive tuples fall on a limited number of hyperplanes, which can cause problems in large or multi-dimensional simulations.

### Question 3: Special and Transformation Methods for Non-Uniform Variates

Given: U = {0.25, 0.60, 0.45, 0.72, 0.90, 0.55}

#### (a) Box-Muller method

Box-Muller transform (angle in radians):

> Z₁ = √(−2 ln U₁) × cos(2πU₂), Z₂ = √(−2 ln U₁) × sin(2πU₂)

With U₁ = 0.25 and U₂ = 0.60:

> −2 ln(0.25) = −2 × (−1.38629) = 2.77259, so √2.77259 = 1.66511
>
> 2π × 0.60 = 3.76991 rad, cos(3.76991) = −0.80902, sin(3.76991) = −0.58779

Z₁ = 1.66511 × (−0.80902) = **−1.3471**

Z₂ = 1.66511 × (−0.58779) = **−0.9787**

Scaling to N(μ = 50, σ² = 64), so σ = 8, using X = μ + σZ:

X₁ = 50 + 8 × (−1.3471) = **39.22**

X₂ = 50 + 8 × (−0.9787) = **42.17**

#### (b) Poisson variate

Method (acceptance-rejection on products of uniforms): start with n = 0 and P = 1. Keep multiplying P by the next uniform. As soon as P \< e^(−α), stop and return N = n. Otherwise increase n by 1 and continue.

Here α = 1.5 and e^(−1.5) = 0.2231. Starting from U₃:

| **n** | **Uniform used** | **P = P × U** | **P \< 0.2231 ?** | **Action**    |
|-------|------------------|---------------|-------------------|---------------|
| 0     | U₃ = 0.45        | 0.4500        | No                | n = 1         |
| 1     | U₄ = 0.72        | 0.3240        | No                | n = 2         |
| 2     | U₅ = 0.90        | 0.2916        | No                | n = 3         |
| 3     | U₆ = 0.55        | 0.1604        | Yes               | Accept, N = 3 |

**∴ N = 3 arrivals in the hour.** (4 uniforms were used, i.e. one more than N.)

#### (c) Weibull and Erlang

**Weibull:** set U = F(X) and solve for X.

> U = 1 − exp\[−(X/α)^β\]
>
> exp\[−(X/α)^β\] = 1 − U
>
> (X/α)^β = −ln(1 − U)

**X = α \[−ln(1 − U)\]^(1/β)**

Since 1 − U is also Uniform(0, 1), this can be written as X = α\[−ln U\]^(1/β). As a check, β = 1 gives X = −α ln U, which is the exponential with mean α.

**Erlang-k by convolution:** an Erlang-k variable is the sum of k independent exponential phases, each with rate λ. Each phase can be generated as Xᵢ = −(1/λ) ln Uᵢ, so

> X = Σ −(1/λ) ln Uᵢ = −(1/λ) \[ln U₁ + ln U₂ + ... + ln Uₖ\]

Because the sum of logs is the log of the product:

**X = −(1/λ) ln(U₁ × U₂ × ... × Uₖ)**

So we multiply the k uniforms first and take only one logarithm instead of k, which saves computation. The mean of X is k/λ. (If the Erlang is specified by its overall mean 1/θ instead, each phase has rate kθ and the formula becomes X = −(1/(kθ)) ln ∏Uᵢ.)

### Question 4: Finite Automata, Petri Net Reachability, and Cellular Traffic Modeling

#### (a) Parking ticket machine

Each state stores the total amount inserted so far. Since output depends only on the state, this is a Moore machine.

> **Q** = {q0, q5, q10, q15, q20, q25}, where qk means ₹k has been inserted
>
> **Σ** = {5, 10} (₹5 coin and ₹10 coin)
>
> **q₀** = q0 (no money inserted)
>
> **F** = {q20, q25} (enough money, pass is issued)
>
> **δ**: Q × Σ → Q as given in the table below
>
> **Output alphabet** Δ = {Nothing, Pass, Pass + ₹5 change}, with output function λ: Q → Δ

The largest amount possible is ₹25 (₹15 followed by a ₹10 coin), so the machine only ever has to return ₹5. After dispensing, the machine resets, so q20 and q25 behave like q0 for the next coin.

| **State**  | **Money inserted** | **Next state on ₹5** | **Next state on ₹10** | **Output λ(q)**           |
|------------|--------------------|----------------------|-----------------------|---------------------------|
| q0 (start) | ₹0                 | q5                   | q10                   | Nothing                   |
| q5         | ₹5                 | q10                  | q15                   | Nothing                   |
| q10        | ₹10                | q15                  | q20                   | Nothing                   |
| q15        | ₹15                | q20                  | q25                   | Nothing                   |
| q20        | ₹20                | q5                   | q10                   | Dispense pass             |
| q25        | ₹25                | q5                   | q10                   | Dispense pass + return ₹5 |

Example: 10 → 5 → 10 goes q0 → q10 → q15 → q25, so the machine dispenses the pass and returns ₹5.

#### (b) Behavioural properties of Petri nets

**(i) k-Boundedness and Safeness:** a place p is k-bounded if M(p) ≤ k for every marking M reachable from M₀. The net is k-bounded if every place is k-bounded. A net is safe if it is 1-bounded, i.e. no place ever has more than one token. (The mutex net from Assignment 1 is safe.)

**(ii) Liveness:** a transition t is live if, from every reachable marking, some firing sequence can still enable t. The net is live if all its transitions are live. This means no part of the system can permanently stop working.

**(iii) Deadlock:** a deadlock is a reachable marking in which no transition is enabled, so the net cannot fire anything again. A live net is always deadlock-free, but a deadlock-free net need not be live (some transition may die while others keep firing).

**Concurrency vs. conflict:**

> 1\. Concurrency: two transitions are both enabled and do not compete for the same tokens. Firing one does not disable the other, so they can fire in either order or at the same time.
>
> 2\. Conflict: two transitions are both enabled but share an input place that does not have enough tokens for both. Firing one disables the other, so a choice must be made. For example, in the mutex net, "A enters" and "B enters" are in conflict over the single mutex token.

#### (c) Nagel-Schreckenberg model

Road: 12 cells (0 to 11), periodic, v_max = 4, p = 0.25. Call the vehicles A (cell 1, v = 3), B (cell 5, v = 2) and C (cell 9, v = 4).

Gap d = number of empty cells in front of the vehicle (all computed from positions at time t):

> A: next vehicle B at cell 5, d = 5 − 1 − 1 = 3
>
> B: next vehicle C at cell 9, d = 9 − 5 − 1 = 3
>
> C: next vehicle A at cell 1 (wraps around), d = (1 + 12) − 9 − 1 = 3

The four rules are applied to all vehicles in parallel:

| **Vehicle** | **Cell at t** | **v(t)** | **Gap d** | **1. Accelerate min(v+1, 4)** | **2. Brake min(v, d)** | **3. Randomise** | **4. New cell**    |
|-------------|---------------|----------|-----------|-------------------------------|------------------------|------------------|--------------------|
| A           | 1             | 3        | 3         | 4                             | 3                      | 3 (no dawdle)    | 1 + 3 = 4          |
| B           | 5             | 2        | 3         | 3                             | 3                      | 2 (dawdles)      | 5 + 2 = 7          |
| C           | 9             | 4        | 3         | 4                             | 3                      | 3 (no dawdle)    | (9 + 3) mod 12 = 0 |

**State at t + 1:** A at cell 4 with v = 3, B at cell 7 with v = 2, C at cell 0 with v = 3.

No two vehicles land in the same cell, and the new gaps are A: 2, B: 4, C: 3. C had to brake from 4 to 3 because A was only 3 cells ahead of it, and B dropped to 2 due to random dawdling.

**Why randomisation is needed:** without the random step the model is fully deterministic. Cars just accelerate to the highest safe speed and settle into a smooth pattern, so jams only appear if we force them in through a bottleneck or the starting positions. Real traffic jams often appear with no obvious cause.

The randomisation step models human imperfection such as over-braking, distraction or uneven speed. When one car dawdles in dense traffic, the car behind gets a smaller gap and has to brake in the next step, the car behind that brakes too, and so on. This braking wave travels backwards, and a jam forms out of nowhere and moves upstream. This is the phantom (stop-and-go) jam seen on real highways, and it also gives the realistic drop in flow above the critical density in the fundamental diagram.

### Question 5: Batch Means Analysis, Variance Reduction, and Simulator V&V

#### (a) Batch means CI

k = 8 batches (after deleting the 5,000-minute warm-up). Grand mean Ȳ = 24.8 / 8 = 3.1 minutes.

| **Batch j** | **Ȳⱼ (min)** | **Ȳⱼ − Ȳ** | **(Ȳⱼ − Ȳ)²** |
|-------------|--------------|------------|---------------|
| 1           | 3.1          | 0.0        | 0.00          |
| 2           | 2.7          | -0.4       | 0.16          |
| 3           | 3.4          | +0.3       | 0.09          |
| 4           | 2.9          | -0.2       | 0.04          |
| 5           | 3.6          | +0.5       | 0.25          |
| 6           | 2.8          | -0.3       | 0.09          |
| 7           | 3.2          | +0.1       | 0.01          |
| 8           | 3.1          | 0.0        | 0.00          |
| Sum         | 24.8         | 0.0        | 0.64          |

> Sample variance of batch means S² = 0.64 / (8 − 1) = 0.09143, so S = 0.30237
>
> Standard error = S / √k = 0.30237 / √8 = 0.10690
>
> Half-width = t(7, 0.975) × SE = 2.365 × 0.10690 = 0.2528

95% CI = 3.1 ± 0.2528, i.e. **2.847 ≤ μ ≤ 3.353 minutes**

So we are 95% confident that the true steady-state mean waiting time is between about 2.85 and 3.35 minutes. This assumes the batches are long enough for the batch means to be roughly independent and normal.

#### (b) Antithetic variates

Let X<sup>(1)</sup> and X<sup>(2)</sup> have Var = σ² each and Corr = ρ, so Cov(X<sup>(1)</sup>, X<sup>(2)</sup>) = ρσ². Using Var(aY) = a²Var(Y) and Var(Y + W) = Var(Y) + Var(W) + 2Cov(Y, W):

> Var\[(X<sup>(1)</sup> + X<sup>(2)</sup>)/2\] = (1/4) \[Var(X<sup>(1)</sup>) + Var(X<sup>(2)</sup>) + 2Cov(X<sup>(1)</sup>, X<sup>(2)</sup>)\]
>
> = (1/4) \[σ² + σ² + 2ρσ²\]
>
> = (1/4) × 2σ²(1 + ρ)

**= (σ²/2)(1 + ρ)** Hence proved.

If the two runs were independent, ρ = 0 and the variance would be σ²/2. So AV helps only when ρ \< 0, and the more negative ρ is, the bigger the reduction. If ρ \> 0, AV actually makes things worse.

**Condition:** the simulation response must be a monotone function of the input random numbers (either increasing or decreasing in each Uᵢ, in the same direction), and the second run must use 1 − Uᵢ in place of Uᵢ for the same purpose, with the streams kept synchronised. Then a large U in one run corresponds to a small 1 − U in the other, the outputs move in opposite directions, and ρ \< 0 is guaranteed.

#### (c) Verification vs validation

**Verification** asks: is the computer program a correct implementation of the conceptual model? ("Are we building the model right?") It is about the code and logic, not the real system.

**Validation** asks: does the model represent the real system accurately enough for its intended purpose? ("Are we building the right model?") It compares the model with reality.

**Techniques for verification:**

> 1\. Trace and debug: print the event list, clock and state variables after each event and check them against a hand simulation (like the inventory table in Q1).
>
> 2\. Test against known results: run special cases with an analytical answer, e.g. set exponential inter-arrival and service times and check that L and W match the M/M/1 formulas, or check Little's law L = λW.

(Other options: structured walkthroughs of the code, animation, and reasonableness checks on outputs.)

**Techniques for validation:**

> 1\. Face validity: people who know the real system review the model logic and outputs and judge whether they look realistic (a Turing-type test can also be used).
>
> 2\. Comparison with real data: run the model with historical inputs and compare its output, e.g. mean waiting time, with the actual system using a statistical test or a confidence interval on the difference.

(Other options: checking input assumptions with goodness-of-fit tests, and sensitivity analysis.)
