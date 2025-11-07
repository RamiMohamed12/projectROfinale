**Project Evaluation (Final Deliverable) – Macro Grading Grid:**

**A** – Base version + 2 constraints
**B** – Base version **OR** base version + 2 constraints on instances that are too small
**C** – Base version without statistical study or only on very small instances
**D** – No problem resolution

**Note:**
Too small instances cannot receive an A grade.
Lack of statistical study cannot receive a B grade.

---

### **Mandatory Tasks:**

#### **Modeling and Implementation**

* Propose a **mathematical model** (linear/integer programming) **and** a **metaheuristic** (Simulated Annealing, Tabu Search, ALNS).
* Implement in **Python** a solver capable of handling **more than 1000 clients**.
* **Deliverable:** Structured code with documentation (Jupyter Notebook or Python script).

---

#### **Performance Analysis**

* Measure **execution time** and **solution quality** on increasing instance sizes (from **50 → 2000 clients**).
* Generate **convergence curves** and **boxplots** for **20 runs per instance**.

---

#### **Scientific Validation with vrplib**

```python
import vrplib
from your_solver import solve_vrp  # Your algorithm

# Download reference instances
instance = vrplib.download_instance("X-n101-k25.vrp")
optimal_sol = vrplib.download_solution("X-n101-k25.sol")

# Run your algorithm
my_solution = solve_vrp(instance)

# Compute optimality gap (evaluation criterion)
gap = 100 * (my_solution["cost"] - optimal_sol["cost"]) / optimal_sol["cost"]
print(f"Gap vs reference: {gap:.2f}%")  # Must be < 5% for instances < 100 clients
```

---

### **Instructions:**

* Test on **3 CVRPLIB instances** (e.g., `A-n32-k5`, `X-n101-k25`, `M-n200-k17`).
* Write a **report** comparing:

  * Total cost vs literature solution
  * Computation time vs reference methods
  * Analysis of discrepancies (**gap > 10% → justification required**)

---

### **Additional Constraints (choose at least 2; 1 advanced version = 2 constraints)**

| **Constraint**          | **Base Version**                       | **Advanced Version**                      |
| ----------------------- | -------------------------------------- | ----------------------------------------- |
| **Time windows**        | Delivery forbidden outside time window | Waiting allowed before opening            |
| **Heterogeneous fleet** | k identical trucks                     | 3D capacities + compatibility constraints |
| **Dynamic traffic**     | Constant travel times                  | Distance matrix varies by time interval   |
| **Collection points**   | Single depot                           | Multiple depots + object-specific rules   |

---

### **Additional Technical Requirements**

#### **Experimental Validation**

* Mandatory use of **vrplib** for test instances (install via `pip install vrplib`).
* Benchmarks to include in the report:

| **Instance** | **Optimal cost** | **Your cost** | **Gap (%)** | **Time (s)** |
| ------------ | ---------------- | ------------- | ----------- | ------------ |
| A-n32-k5     | 784              | 812           | 3.57%       | 45.2         |
| X-n101-k25   | 27591            | 28995         | 5.09%       | 182.7        |

**Success criterion:** Average gap **< 7%** on instances **< 200 clients**

---

#### **Industrial Recommendations**

* Justify your choice of added constraints using a **real-world case** (e.g., **e-commerce deliveries → narrow time windows + dynamic traffic**).
* Quantify **environmental impact** (e.g., **CO₂ reduction** via decreased travel distance).
