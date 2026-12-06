# UCS751: Modeling and Simulation - Assignment 1

**Name:** Jasmol Arora  
**Roll No.:** 102497024

## Files

| File | What it is |
|---|---|
| [UCS751_Assignment1.pdf](UCS751_Assignment1.pdf) | Full solutions (PDF) |
| [UCS751_Assignment1.docx](UCS751_Assignment1.docx) | Full solutions (Word) |

## Solutions

### Question 1: Discrete-Event Simulation of a Single-Server Queuing System

#### (a) Hand simulation table

Given data: First customer arrives at t = 0. The inter-arrival times are: -, 3, 2, 5, 1, 4, 6, 2 and service times are: 4, 5, 3, 2, 6, 3, 4, 3 minutes respectively.

Using the FIFO discipline, we process each customer sequentially. A customer's service starts at max(arrival time, previous customer's end time).

| Customer | Arrival Time | Service Start | Service Time | Service End | Wait Time | Time in System | Server Idle |
|--------------|------------------|-------------------|------------------|-----------------|---------------|--------------------|-----------------|
| 1            | 0                | 0                 | 4                | 4               | 0             | 4                  | 0               |
| 2            | 3                | 4                 | 5                | 9               | 1             | 6                  | 0               |
| 3            | 5                | 9                 | 3                | 12              | 4             | 7                  | 0               |
| 4            | 10               | 12                | 2                | 14              | 2             | 4                  | 0               |
| 5            | 11               | 14                | 6                | 20              | 3             | 9                  | 0               |
| 6            | 15               | 20                | 3                | 23              | 5             | 8                  | 0               |
| 7            | 21               | 23                | 4                | 27              | 2             | 6                  | 0               |
| 8            | 23               | 27                | 3                | 30              | 4             | 7                  | 0               |

e.g. for customer 2, arrival = 0+3 = 3, but server busy till t=4, so wait = 4−3 = 1. Similar logic applies for each subsequent customer. Customer 1 has no wait since the server is free at t=0.

#### (b) Performance measures

Total waiting time = 0+1+4+2+3+5+2+4 = **21 minutes**

**Average waiting time** = 21/8 = **2.625 minutes**

Number of customers who had to wait = 7 (everyone except Customer 1)

**P(wait)** = 7/8 = **0.875**

Total time in system = 4+6+7+4+9+8+6+7 = 51 minutes

**Average time in system** = 51/8 = **6.375 minutes**

Server busy time = 30 min (from t=0 to t=30, never idle)

Total simulation time = 30 min (last departure at t=30)

**Server utilisation ρ** = 30/30 = **1.0 (100%)**

Server idle time = 0 minutes

#### (c) Why mean queue length needs a time-weighted average

In a DES, events don't happen at regular intervals. They happen at arbitrary times. If we just averaged the queue length at each event, we'd be giving equal weight to events that might be seconds apart and events that are minutes apart. That would be misleading.

Instead, we compute the time-weighted average. We track how long the queue stayed at each length and multiply: L̄(t) = (1/T) × Σ \[q(t) × Δt\], where q(t) is the number in queue during interval Δt and T is the total simulation clock.

For our simulation, the time-weighted queue length = 21/30 = **0.7**. This correctly accounts for the fact that some queue states lasted longer than others.

### Question 2: Linear Congruential Generators and Statistical Testing

#### (a) Hull-Dobell theorem

Given: X(n+1) = (9·X(n) + 5) mod 16, with a = 9, c = 5, m = 16, X₀ = 3

The Hull-Dobell Theorem states that a mixed LCG achieves full period m if and only if all three conditions hold:

**Condition 1:** gcd(c, m) = 1

> gcd(5, 16) = 1 (true, 5 and 16 share no common factors)

**Condition 2:** (a − 1) is divisible by all prime factors of m

> m = 16 = 2⁴, so the only prime factor is 2
>
> a − 1 = 9 − 1 = 8, and 8 mod 2 = 0, so this holds

**Condition 3:** If 4 divides m, then 4 divides (a − 1)

> 4 divides 16? Yes. 4 divides 8? Yes (8/4 = 2), so this holds

All three conditions are satisfied, so the generator achieves a **full period of m = 16**.

#### (b) First 8 random numbers

Starting from X₀ = 3, we compute X(n+1) = (9 × X(n) + 5) mod 16:

| n | X(n) | R(n) = X(n)/16 |
|-------|----------|--------------------|
| 0     | 3        | \-                 |
| 1     | 0        | 0.0000             |
| 2     | 5        | 0.3125             |
| 3     | 2        | 0.1250             |
| 4     | 7        | 0.4375             |
| 5     | 4        | 0.2500             |
| 6     | 9        | 0.5625             |
| 7     | 6        | 0.3750             |
| 8     | 11       | 0.6875             |

So R(1) through R(8) are: 0.0000, 0.3125, 0.1250, 0.4375, 0.2500, 0.5625, 0.3750, 0.6875

#### (c) KS test on R(1) to R(5)

**H₀:** The generated numbers follow a Uniform(0,1) distribution.

**H₁:** The generated numbers do not follow Uniform(0,1).

The first 5 R values are: R(1)=0.0000, R(2)=0.3125, R(3)=0.1250, R(4)=0.4375, R(5)=0.2500

Sorted in ascending order: 0.0000, 0.1250, 0.2500, 0.3125, 0.4375

| i | R(i) sorted | i/N | (i-1)/N | D⁺ = i/N - R(i) | D⁻ = R(i) - (i-1)/N |
|-------|-----------------|---------|-------------|---------------------|-------------------------|
| 1     | 0.0000          | 0.2000  | 0.0000      | 0.2000              | 0.0000                  |
| 2     | 0.1250          | 0.4000  | 0.2000      | 0.2750              | 0.0000                  |
| 3     | 0.2500          | 0.6000  | 0.4000      | 0.3500              | 0.0000                  |
| 4     | 0.3125          | 0.8000  | 0.6000      | 0.4875              | 0.0000                  |
| 5     | 0.4375          | 1.0000  | 0.8000      | 0.5625              | 0.0000                  |

D⁺ = max{D⁺} = 0.5625

D⁻ = max{D⁻} = 0.0000

**D = max(D⁺, D⁻) = 0.5625**

Critical value D(0.05, N=5) = 0.565

Since D = 0.5625 \< 0.565, we **fail to reject H₀**. The numbers pass the KS test at α = 0.05, so we cannot say they are non-uniform.

*Note: The margin is very slim (0.5625 vs 0.565), which suggests the generator's output is borderline. With a larger sample, the result might differ.*

#### (d) 1-D tests and RANDU

A 1-D test like KS or Chi-Square only checks whether individual numbers are uniformly distributed. It doesn't examine the correlations between consecutive numbers. A generator can produce individually uniform numbers that, when plotted as tuples (pairs, triples, etc.), fall on a small number of hyperplanes instead of filling the space.

IBM's RANDU generator (X(n+1) = 65539 × X(n) mod 2³¹) is the classic example. It passes 1-D uniformity tests just fine. However, when you plot consecutive triples (X(n), X(n+1), X(n+2)) in 3D space, all points lie on just 15 parallel planes. This is because RANDU satisfies the relation X(n+2) = 6×X(n+1) − 9×X(n), which creates a linear dependency. Any simulation relying on 3+ dimensional randomness (like 3D Monte Carlo integration) would give completely wrong results.

### Question 3: Non-Uniform Random Variate Generation

Given uniform stream: U = {0.20, 0.75, 0.40, 0.85, 0.15}

#### (a) Inverse transform (exponential)

For Exponential with mean = 5 min, rate λ = 1/5 = 0.2 per minute.

CDF: F(x) = 1 − e<sup>⁻λx</sup>

Setting U = F(x) and solving for x:

U = 1 − e<sup>−λx</sup>

e<sup>−λx</sup> = 1 − U

**X = −(1/λ) × ln(1 − U) = −5 × ln(1 − U)**

Generating three inter-arrival times using U₁, U₂, U₃:

X₁ = −5 × ln(1 − 0.20) = −5 × ln(0.80) = −5 × (−0.22314) = **1.1157 min**

X₂ = −5 × ln(1 − 0.75) = −5 × ln(0.25) = −5 × (−1.38629) = **6.9315 min**

X₃ = −5 × ln(1 − 0.40) = −5 × ln(0.60) = −5 × (−0.51083) = **2.5541 min**

#### (b) Composition method

The service time distribution is a mixture: 65% standard (Uniform\[2, 6\]) and 35% complex (Exponential with mean 10 min).

Using the pair (U₄, U₅) = (0.85, 0.15):

**Step 1:** Use U₄ = 0.85 to select the component.

> Since 0.85 \> 0.65, we select the Exponential component (the 35% portion).

**Step 2:** Use U₅ = 0.15 to generate from the selected distribution.

> For Exp(mean = 10), λ = 0.1, so by inverse transform X = −10 × ln(1 − U).

X = −10 × ln(1 − 0.15) = −10 × ln(0.85) = −10 × (−0.16252) = **1.6252 minutes**

(If U₄ had been ≤ 0.65, the uniform component would have been picked instead, and the service time would be X = 2 + (6 − 2) × U₅ = 2 + 4U₅.)

#### (c) Acceptance-rejection method

Target density: f(x) = 3x² on \[0, 1\]

Proposal density: g(x) = 1 (Uniform on \[0, 1\])

**Finding the bounding constant c:**

We need c = max\[f(x)/g(x)\] = max\[3x²/1\] = max\[3x²\] over \[0, 1\]

Since 3x² is increasing on \[0,1\], the maximum occurs at x = 1:

**c = 3(1)² = 3**

**Acceptance probability:**

P(accept) = 1/c = **1/3**

**Algorithm:**

1\. Generate U₁ ~ Uniform(0,1) as a candidate X = U₁

2\. Generate U₂ ~ Uniform(0,1) independently

3\. Accept X if U₂ ≤ f(X)/(c × g(X)) = 3X²/3 = X²

4\. If rejected, go back to step 1

**Expected uniforms per accepted variate:**

Each trial uses 2 uniform numbers (one for X, one for acceptance check).

Expected trials = c = 3, so expected uniforms = 2 × c = **6 uniform random numbers**

### Question 4: Parallel Process Modeling: Petri Nets and Cellular Automata

#### (a) Petri net for mutual exclusion

**5-Tuple Definition:** PN = (P, T, F, W, M₀)

**Places:** P = {p_idle_A, p_cs_A, p_mutex, p_idle_B, p_cs_B}

> p_idle_A, p_idle_B = process idle states
>
> p_cs_A, p_cs_B = critical section states
>
> p_mutex = shared mutex (1 token = resource available)

**Transitions:** T = {t1, t2, t3, t4}

> t1 = A enters critical section, t2 = A exits
>
> t3 = B enters critical section, t4 = B exits

**Flow relation F** (arcs):

> t1: p_idle_A → t1, p_mutex → t1, t1 → p_cs_A
>
> t2: p_cs_A → t2, t2 → p_idle_A, t2 → p_mutex
>
> t3: p_idle_B → t3, p_mutex → t3, t3 → p_cs_B
>
> t4: p_cs_B → t4, t4 → p_idle_B, t4 → p_mutex

**Weight function:** W(f) = 1 for all arcs (ordinary net)

**Initial marking:** M₀ = (1, 0, 1, 1, 0)

> Both processes idle (1 token each in p_idle_A, p_idle_B), mutex available (1 token in p_mutex).

**Incidence matrix A:**

|              | t1 (A enter) | t2 (A exit) | t3 (B enter) | t4 (B exit) |
|--------------|------------------|-----------------|------------------|-----------------|
| **p_idle_A** | -1               | +1              | 0                | 0               |
| **p_cs_A**   | +1               | -1              | 0                | 0               |
| **p_mutex**  | -1               | +1              | -1               | +1              |
| **p_idle_B** | 0                | 0               | -1               | +1              |
| **p_cs_B**   | 0                | 0               | +1               | -1              |

**Proof using a place invariant:**

Consider the invariant vector y = (0, 1, 1, 0, 1) corresponding to places {p_cs_A, p_mutex, p_cs_B}.

We verify yᵀ × A = 0 (the invariant condition):

For each transition column, the sum of entries weighted by y is:

> t1: 0(−1) + 1(+1) + 1(−1) + 0(0) + 1(0) = 0
>
> t2: 0(+1) + 1(−1) + 1(+1) + 0(0) + 1(0) = 0
>
> t3: 0(0) + 1(0) + 1(−1) + 0(−1) + 1(+1) = 0
>
> t4: 0(0) + 1(0) + 1(+1) + 0(+1) + 1(−1) = 0

Since yᵀA = 0, we have the invariant: M(p_cs_A) + M(p_mutex) + M(p_cs_B) = constant = M₀(p_cs_A) + M₀(p_mutex) + M₀(p_cs_B) = 0 + 1 + 0 = **1**

Since all markings are non-negative and M(p_cs_A) + M(p_cs_B) ≤ 1, **both processes can never be in their critical sections simultaneously**. If M(p_cs_A) = 1, then M(p_cs_B) must be 0, and vice versa. Hence proved.

#### (b) State-space explosion (Petri nets vs DFAs)

When modeling n concurrent processes:

A DFA must enumerate every possible global state. Each process has k local states, so the DFA has **kⁿ states** (exponential growth). For example, 10 processes with 3 states each would need 3¹⁰ = 59,049 states.

Petri nets represent the same system compositionally. Each process contributes its own subnet (a fixed number of places and transitions), and they share the mutex place. The total description size grows linearly as O(n), since you just add one more subnet per process. The reachability graph can still be exponential in the worst case, but the model itself stays compact.

This is why Petri nets are preferred for modeling concurrent systems. They provide a compact representation that lets you reason about properties (like mutual exclusion via invariants) without constructing the full state space.

#### (c) Rule 90 cellular automaton

Rule 90: s(i, t+1) = s(i−1, t) XOR s(i+1, t), with periodic boundary conditions.

Initial state at t = 0: \[0, 0, 0, 0, 1, 0, 0, 0, 0\]

With periodic boundaries, cell 1's left neighbor is cell 9, and cell 9's right neighbor is cell 1.

| t | Cell 1 | Cell 2 | Cell 3 | Cell 4 | Cell 5 | Cell 6 | Cell 7 | Cell 8 | Cell 9 |
|-------|------------|------------|------------|------------|------------|------------|------------|------------|------------|
| 0     | 0          | 0          | 0          | 0          | 1          | 0          | 0          | 0          | 0          |
| 1     | 0          | 0          | 0          | 1          | 0          | 1          | 0          | 0          | 0          |
| 2     | 0          | 0          | 1          | 0          | 0          | 0          | 1          | 0          | 0          |
| 3     | 0          | 1          | 0          | 1          | 0          | 1          | 0          | 1          | 0          |

**Working for t = 1:**

> Cell 1: s(9,0) XOR s(2,0) = 0 XOR 0 = 0
>
> Cell 4: s(3,0) XOR s(5,0) = 0 XOR 1 = 1
>
> Cell 5: s(4,0) XOR s(6,0) = 0 XOR 0 = 0
>
> Cell 6: s(5,0) XOR s(7,0) = 1 XOR 0 = 1
>
> (All other cells: 0 XOR 0 = 0)

**Why double-buffering is needed:**

In synchronous CA updates, every cell must update simultaneously based on the state at time t to produce the state at time t+1. If we update cells in-place (one array), then when we compute cell 5's new value, cell 4 might already have its t+1 value instead of its t value, which would give a wrong result.

Double-buffering solves this: we read from array A (current state) and write to array B (next state). After computing all cells, we swap the arrays. This guarantees every cell sees its neighbors' values from time t, not a mix of t and t+1 values. Without this, the update order would affect the result, which violates the synchronous update semantics of cellular automata.

### Question 5: Simulation Experiment Design, PERT Analysis, and Variance Reduction

#### (a) Number of runs required

Given: 40 pilot runs, sample mean = ₹3,450, s = ₹620, desired half-width ε = ±₹80, confidence level 95% (z = 1.96)

The confidence interval half-width formula is:

ε = z × s / √n

Solving for n:

n = (z × s / ε)² = (1.96 × 620 / 80)²

= (1215.2 / 80)²

= (15.19)²

= 230.74

Rounding up: **n = 231 runs**

**Square-root law:** The formula shows n is proportional to (1/ε)². This means to halve the confidence interval width, you need 4× the runs. To get 10× more precision, you need 100× the runs. This diminishing-returns relationship is the square-root law: precision improves only as the square root of the number of runs, making it increasingly expensive to tighten the interval.

#### (b) Terminating vs steady-state simulation

**Terminating simulations** have a natural end condition (e.g., a bank that opens at 9 AM and closes at 5 PM). The initial conditions are known and meaningful. Each replication is independent, starts from the same initial state, and runs until the termination event. Statistics are collected across replications.

**Steady-state simulations** aim to study long-run behavior (e.g., average queue length in a 24/7 call center). There's no natural endpoint. The challenge is initialisation bias. Early observations are influenced by the arbitrary starting state and don't represent the steady state.

**Replication-deletion method:**

Run multiple independent replications, each starting from the same initial state. In each replication, delete the first d observations (the warm-up period) to discard transient data. Estimate steady-state statistics from the remaining observations across all replications. The tricky part is choosing d. Too small and bias remains, too large and you waste data.

**Batch means method:**

Make a single long run. After a warm-up deletion, divide the remaining observations into k batches of equal length. Treat batch means as approximately independent observations and use them to construct confidence intervals. This avoids the overhead of multiple start-ups.

**Trade-off:** Replication-Deletion gives truly independent samples (since each replication starts fresh) but wastes warm-up time in every replication. Batch Means avoids repeated warm-ups but assumes batch means are approximately independent, which only holds if batches are long enough. Short batches will be correlated, leading to underestimated confidence intervals.

#### (c) Merge-event bias and CRN

**Merge-event bias:**

In classical PERT, when multiple paths converge at a merge node, the completion time of that node is the maximum of the completion times of all incoming paths. PERT approximates this by assuming path durations are independent and then computing the expected value of each path separately.

The problem is Jensen's inequality: E\[max(X₁, X₂, ...)\] ≥ max(E\[X₁\], E\[X₂\], ...). PERT uses the right-hand side (the max of the expected values), which always underestimates the true expected completion time (left-hand side). This systematic underestimate is called merge-event bias, and it gets worse with more merging paths and higher variance.

Monte Carlo simulation eliminates this bias because it directly samples from the activity duration distributions, computes the actual critical path for each sample, and takes the max at each merge node. Over many replications, the average correctly captures E\[max(...)\].

**CRN for comparing two (s, S) policies:**

When comparing two competing (s, S) inventory policies (say Policy 1 with (s₁, S₁) and Policy 2 with (s₂, S₂)), we want to detect the difference in their mean costs. The variance of the difference Δ = X̄₁ − X̄₂ is:

Var(Δ) = Var(X̄₁) + Var(X̄₂) − 2×Cov(X̄₁, X̄₂)

CRN makes both policies face the same demand sequences, lead times, and other random inputs. This induces positive correlation between X̄₁ and X̄₂ (since they both respond similarly to high or low demand), which increases the covariance term and reduces Var(Δ). A smaller variance means we can detect smaller differences with fewer runs.

However, CRN requires **dedicated, synchronised random streams**. Each source of randomness (demand arrivals, lead times, supplier reliability) must use its own separate stream, and the same stream must be used for the same purpose across both policies. Without synchronisation, the random numbers might get "out of step", e.g. demand number 47 in Policy 1 might correspond to lead time number 23 in Policy 2, which destroys the correlation and potentially making CRN worse than independent sampling.

For (s, S) inventory policies specifically, synchronisation is critical because the reorder points differ: Policy 1 might trigger a reorder at a different demand arrival than Policy 2, causing the streams to shift. Dedicated streams prevent this cross-contamination.
