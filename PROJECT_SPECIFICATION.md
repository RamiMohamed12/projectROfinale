# VRP Project Specification - Liverable 02

**Date:** November 5, 2025  
**Status:** Agreed & Finalized  
**Grade Target:** A (Base version + 2 base constraints + statistical study)

---

## 1. Problem Definition & Constraints

### 1.1 Problem Type
**Vehicle Routing Problem with Time Windows (VRPTW) — Base Version**

We solve a multi-vehicle routing problem where:
- A fleet of **k identical vehicles** departs from a central depot (node 0)
- Each vehicle must service a set of customers and return to depot
- **No capacity constraints** (simplification)
- **No service times** ($s_i$ ignored)

### 1.2 Chosen Constraints (2 Base Versions)

#### **Constraint 1: Time Windows [8:00 - 17:00]**
- **Working hours:** 8am (480 minutes) to 5pm (1020 minutes)
- **Interpretation:** 
  - Vehicles start operations at 8:00 AM from the depot
  - First customer must be served at 8:00 AM or later
  - Last delivery must occur before 5:00 PM
  - **No waiting allowed** — if vehicle arrives before 8am, it violates constraint
  - Each customer $V_i$ has time window $[a_i, b_i] = [480, 1020]$ (in minutes from midnight)

#### **Constraint 2: Heterogeneous Fleet (k Identical Vehicles)**
- Fleet consists of **k identical trucks** (k varies by instance)
- Each vehicle has same capacity (ignored in calculations)
- Each vehicle can handle any customer
- All vehicles depart from depot at 8:00 AM

---

## 2. Data Structure

### 2.1 Input Data Per Instance

**Nodes (Customers + Depot):**
```
For each node i ∈ V = {0, 1, 2, ..., n}:
  - (x_i, y_i)  : Geographic coordinates
  - d_i         : Demand (ignored in constraints, included for completeness)
  - [a_i, b_i]  : Time window = [480, 1020] for all customers (8am-5pm)
                   Depot: [0, ∞) (always available)
```

**Derived Matrices:**
```
Distance Matrix C[n×n]:
  - c_ij = Euclidean distance between nodes i and j
  - Used in objective function

Travel Time Matrix T[n×n]:
  - t_ij = travel time from i to j (in minutes)
  - Assumption: t_ij = c_ij (assuming unit speed, e.g., 1 km = 1 minute)
  - Used in time window feasibility checks
```

### 2.2 Decision Variables

**Binary variables:**
$$x_{ijk} = \begin{cases} 
1 & \text{if vehicle } k \text{ travels from node } i \text{ to node } j \\
0 & \text{otherwise}
\end{cases}$$

**Continuous variables:**
$$\text{arrival}_i = \text{arrival time at node } i \text{ (in minutes from 8:00 AM)}$$

---

## 3. Mathematical Formulation (CORRECTED)

### 3.1 Objective Function

**PRIMARY OBJECTIVE: Minimize Makespan (Last Vehicle Return Time)**

$$\text{Minimize } T_{\text{max}} = \max_{k \in K} \left( \text{arrival}_{0}^{(k)} \right)$$

Where:
- $T_{\text{max}}$ = makespan = the time when the last vehicle returns to depot
- $\text{arrival}_{0}^{(k)}$ = return time of vehicle k to depot
- **Goal:** All deliveries completed as quickly as possible (minimize worst-case return time)

**SECONDARY OBJECTIVE: Minimize Total Distance (Tiebreaker)**

$$\text{Minimize } \sum_{k \in K} \sum_{i \in V} \sum_{j \in V} c_{ij} \, x_{ijk}$$

When two solutions have the same makespan, prefer the one with minimum total distance.

**RATIONALE:**
- In real logistics, operational efficiency is measured by **when all deliveries are done** (makespan)
- Minimizing total distance is secondary but important for fuel costs
- **Lexicographic optimization:** First priority = minimize makespan, second = minimize distance

**FORMULATION COMPARISON:**

| Objective | Formula | Interpretation |
|-----------|---------|-----------------|
| **Makespan (PRIMARY)** | $\min \max_k (\text{return\_time}_k)$ | When is last truck back? |
| **Total Distance** | $\min \sum_k \sum_i \sum_j c_{ij} x_{ijk}$ | Total fuel cost (secondary) |
| Original (INCORRECT) | $\min \sum_k \sum_i \sum_j (c_{ij} + t_{ij}) x_{ijk}$ | Doesn't prioritize completion time |

---

### 3.2 Constraints

#### **C1: Flow Conservation - Each Customer Visited Exactly Once**
$$\sum_{k \in K} \sum_{i \in V, i \neq j} x_{ijk} = 1 \quad \forall j \in V \setminus \{0\}$$

Each customer (except depot) has exactly one incoming edge.

#### **C2: Flow Continuity - If Vehicle Enters, It Must Exit**
$$\sum_{i \in V, i \neq j} x_{ijk} = \sum_{i \in V, i \neq j} x_{jik} \quad \forall k \in K, j \in V$$

For each vehicle k, if it visits node j, it must leave node j.

#### **C3: Vehicles Start and End at Depot**
$$\sum_{j \in V, j \neq 0} x_{0jk} = 1 \quad \forall k \in K$$
$$\sum_{i \in V, i \neq 0} x_{i0k} = 1 \quad \forall k \in K$$

Each vehicle leaves depot once and returns to depot once.

#### **C4: Time Window Constraints**
$$\text{arrival}_{ij} = \text{arrival}_i + t_{ij} \quad \forall i, j$$

$$a_j \leq \text{arrival}_j \leq b_j \quad \forall j \in V$$

- Vehicles must arrive within time window $[8:00, 17:00]$ for all customers
- Starting time at depot: $\text{arrival}_0 = 0$ (reference time = 8:00 AM)
- All customers must have $\text{arrival}_j \in [480, 1020]$ (in absolute minutes) = $[0, 540]$ (relative to 8am)

#### **C5: Subtour Elimination (Miller-Tucker-Zemlin)**
$$\text{arrival}_i - \text{arrival}_j + 1440 \cdot x_{ijk} \leq 1440 - t_{ij} \quad \forall i,j,k$$

Prevents sub-tours in feasible solutions.

---

## 4. Solution Methodology

### 4.1 Algorithm Architecture

**Hybrid Approach: Construction → Local Search → Metaheuristic**

```
ALGORITHM: Greedy + Local Search + Simulated Annealing
```

#### **Phase 1: Greedy Construction (Initial Solution)**
- **Nearest Neighbor heuristic** per vehicle
- Start from depot at 8:00 AM
- For each vehicle k:
  - Find nearest unvisited customer respecting time windows
  - Add to route
  - Update arrival time
  - If no feasible customer, start new vehicle route
- Output: Feasible initial solution

#### **Phase 2: Local Search (Solution Improvement)**
- **2-opt moves:** Reverse segment of route within vehicle
- **Relocate moves:** Move customer from one route to another
- **Exchange moves:** Swap two customers between routes
- Perform until no improving move found
- Output: Local optimum

#### **Phase 3: Simulated Annealing (Escape Local Optima)**
- Accept worse solutions with probability $P = e^{-\Delta/T}$
  - $\Delta$ = cost difference (worse solution has $\Delta > 0$)
  - $T$ = temperature (cooling schedule)
- Cooling schedule: $T_{t+1} = \alpha \cdot T_t$ (geometric decay, $\alpha \approx 0.95$)
- Continue until stopping criterion (time limit or $T$ too small)
- Output: Best solution found

### 4.2 Evaluation Metrics

**Primary:**
- **Makespan** = time when last vehicle returns to depot (minutes from 8:00 AM)
- **Gap vs optimal:** $\text{gap}(\%) = 100 \times \frac{\text{my\_makespan} - \text{optimal\_makespan}}{\text{optimal\_makespan}}$

**Secondary:**
- Total distance traveled (all vehicles combined)
- Execution time (seconds)
- Number of vehicles used
- Route feasibility (time windows respected)

### 4.3 Vrplib Integration

Use `vrplib` library for:
- Download standard benchmark instances (A-n32-k5, X-n101-k25, M-n200-k17)
- Download optimal solutions
- Parse .vrp format files
- Calculate gaps vs literature

---

## 5. Implementation Plan

### 5.1 Core Modules

```python
1. DataLoader
   - Parse .vrp files from vrplib
   - Build distance/time matrices
   
2. VRPInstance
   - Store problem data
   - Validate constraints
   
3. GreedyConstructor
   - Nearest neighbor algorithm
   - Time window feasibility check
   
4. LocalSearch
   - 2-opt, Relocate, Exchange moves
   - Neighborhood exploration
   
5. SimulatedAnnealing
   - Temperature control
   - Acceptance criteria
   
6. VRPSolver
   - Orchestrate all phases
   - Track best solution
   
7. Evaluator
   - Calculate costs
   - Verify feasibility
   - Compute gaps with vrplib
```

### 5.2 Testing Framework

```python
Benchmark Instances (from vrplib):
- A-n32-k5 (32 customers, 5 vehicles)
- X-n101-k25 (101 customers, 25 vehicles)
- M-n200-k17 (200 customers, 17 vehicles)

For each instance:
- Run 20 times (collect statistics)
- Measure: cost, time, gap %
- Generate: convergence curves, boxplots
```

### 5.3 Validation Criteria

- **Gap < 5%** for instances < 100 clients ✓
- **Gap < 7%** average for instances < 200 clients ✓
- **Execution time** documented and reasonable
- **20 runs per instance** with statistical analysis

---

## 6. Key Assumptions & Simplifications

| Item | Assumption |
|------|-----------|
| **Speed** | Unit speed: 1 km distance = 1 minute travel time |
| **Coordinates** | Euclidean distance used |
| **Service Time** | Ignored (not included in arrival calculations) |
| **Capacity** | Ignored (no weight/volume constraints) |
| **Demand** | Included in data but not used in constraints |
| **Time Windows** | All customers: [8:00, 17:00], Depot: [0, ∞) |
| **Waiting** | Not allowed (no vehicle can wait before opening) |
| **Fleet** | k identical vehicles (vary by instance) |

---

## 7. Objective Function Assessment

### UPDATED FORMULATION: ✅ **Makespan Minimization**

$$\text{Minimize } T_{\text{max}} = \max_{k \in K} \left( \sum_{(i,j) \in \text{route}_k} t_{ij} \right)$$

**Why This is Better:**
- **Real-world relevance:** Logistics focuses on "when are all deliveries done?"
- **Load balancing:** Spreads work across vehicles naturally
- **Operational efficiency:** Minimizes idle time at distribution center
- **Customer satisfaction:** All customers served by same deadline

**Example:**
- Solution A: Vehicle 1 returns at 4:00 PM, Vehicle 2 at 4:30 PM → Makespan = 4:30 PM ✓
- Solution B: Vehicle 1 returns at 3:00 PM, Vehicle 2 at 5:30 PM → Makespan = 5:30 PM ✗
- Solution A is better (completes faster) even if B has lower total distance

**Secondary Objective (Tiebreaker):**
When makespan is equal, minimize total distance:
$$\text{Minimize } \sum_{k \in K} \sum_{i \in V} \sum_{j \in V} c_{ij} \, x_{ijk}$$

---

## 8. Next Steps

✅ **APPROVED FOR IMPLEMENTATION**

Proceed to:
1. **Step 1:** Remodel problem & fix errors (update Liverable 01)
2. **Step 2:** Describe methodology (detailed pseudocode)
3. **Step 3:** Implement algorithm (Python modules)
4. **Step 4:** Testing framework (vrplib integration)
5. **Step 5:** Functional demonstration (run on instances)
6. **Step 6:** Experimental analysis (statistics & report)

---

## Signed Agreement

- **Project Specification:** Finalized ✓
- **Constraints:** Time Windows [8-17] + k Identical Vehicles ✓
- **Objective Function:** Makespan minimization (last truck return time) + distance tiebreaker ✓
- **Methodology:** Greedy + Local Search + SA ✓
- **Ready to Code:** YES ✓

**Ready to proceed with Step 1 (Remodeling)?**
