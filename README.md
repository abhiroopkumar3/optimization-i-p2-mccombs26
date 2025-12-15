# Marketing Budget Optimization using Integer Programming

## Project Overview
This project develops a **quantitative optimization framework** to determine optimal marketing budget allocations across multiple advertising channels. Using **linear programming (LP)**, **mixed-integer programming (MIP)**, and **multi-period optimization**, the models aim to **maximize return on investment (ROI)** while respecting realistic managerial and operational constraints.

The project progresses from a simple concave LP model to a tier-activated MIP formulation and finally to a **12-month rolling optimization model** with reinvestment and stability analysis, demonstrating how optimization models can be translated into implementable marketing plans.

---

## Objectives
- Maximize total marketing ROI under budget constraints  
- Model diminishing returns through concave, tiered ROI structures  
- Enforce realistic campaign rules using integer decisions  
- Evaluate robustness across different ROI assumptions  
- Extend the model to multi-period planning with reinvestment  
- Assess allocation stability for operational feasibility  

---

## Problem Setting
- **Total budget:** $10M  
- **Channels:** Multiple digital and traditional marketing platforms  
- **ROI structure:** Tiered and concave (diminishing returns)  
- **Constraints:** Platform caps, minimum spends, media-mix rules, and stability considerations  

---

## Methodology

### Part 1: Linear Programming (LP)
- Built a baseline LP model with continuous decision variables
- Introduced concave ROI via tiered spending
- Enforced managerial rules (media balance, platform caps)
- **Result:**  
  - Optimal ROI ≈ **$0.54M (5.4%)**
  - Major allocations to TV, Instagram, Email, and AdWords

---

### Part 2: Mixed-Integer Programming (MIP)
- Introduced **binary tier-activation variables**
- Enforced prefix logic (lower tiers must activate first)
- Improved realism at the cost of slight optimality loss
- **Result:**  
  - Optimal ROI ≈ **$0.45M (4.5%)**
  - Trade-off between mathematical optimum and implementability

---

### Part 3: Cross-Evaluation & Platform Cap Analysis
- Applied each company’s optimal allocation to the other’s ROI table
- Measured regret from using mismatched ROI assumptions
- Evaluated impact of a $3M per-platform cap

**Key Findings**
- ROI loss of **38–49%** when using the wrong ROI structure
- $3M platform cap caused only ~2.5% ROI loss
- Optimal allocations are **highly specialized** to their ROI environments

---

### Part 4: Minimum Spend Constraints
- Added per-platform minimum investment levels
- Captured real-world entry and fixed-cost considerations
- **Result:**  
  - ROI unchanged (~$0.45M)
  - Improved managerial realism with no meaningful performance loss

---

### Part 5: Rolling 12-Month Optimization
- Extended the MIP to a **12-month planning horizon**
- Implemented **50% reinvestment** of monthly returns
- Maintained tier logic and managerial constraints each month

**Outcome**
- Budgets grow modestly over time
- Platform allocations remain feasible and policy-compliant
- Demonstrates dynamic, compounding budget planning

---

### Part 6: Stability Analysis
- Measured month-to-month spending changes per platform
- Flagged instability beyond ±$1M thresholds

**Insights**
- Some platforms show operationally risky volatility
- Stability constraints or smoothing penalties could improve execution
- Small ROI sacrifices may yield more reliable marketing plans

---

## Key Takeaways
- LP models capture intuition but lack execution realism
- MIP models enforce structure and campaign logic
- Dynamic, multi-period optimization bridges strategy and operations
- Stability analysis is critical for real-world feasibility
- Optimization models must balance **ROI, realism, and robustness**

---

## Tools & Technologies
- **Python**
- **Gurobi Optimizer**
- **Pandas / NumPy** – Data handling
- **Matplotlib** – Visualization
- **Linear & Integer Programming**

---

## Team

- Jack Feen
- Abhiroop Kumar
- Radha Pawar
- Connor Therrien

---

## Disclaimer

This project is for academic purposes only and does not constitute marketing or financial advice.
