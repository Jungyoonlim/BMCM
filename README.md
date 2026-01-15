## Urban Heat Island Mitigation via Reinforcement Learning

This 2022 project develops a **reinforcement-learning–based decision system** to optimize the **placement and staging of urban greenery** to mitigate the **Urban Heat Island (UHI)** effect under real-world constraints such as **limited budget**, **phased execution**, and **social equity**.

The core goal is to produce an **actionable, location-level planting strategy** (where to plant, in what order, and how much), rather than only reporting abstract performance metrics.

### Contest / venue

This report was prepared for Brown’s **Brown Math Contest for Modeling (BMCM)**: [BMCM page](https://www.dam.brown.edu/siam/bmcm.html).

### Paper

- **Full report (PDF)**: `BMCM_Urban_Heat_Island___Team_6.pdf`

### Motivation

UHI impacts disproportionately harm **low-income communities**, increasing heat exposure and associated health risks. City governments face a constrained optimization problem:

- **Where** should greenery be planted?
- **In what order**, given annual/phase budgets?
- **How** should environmental benefit be balanced with social equity?

### Problem formulation (MDP)

We model urban planning as a **Markov Decision Process (MDP)**:

- **State** (per location / census block):
  - percent greenspace
  - estimated land area
  - local poverty level
  - geographic coordinates
- **Action**:
  - increase greenspace at a chosen block by a fixed increment (**+7%**)
- **Reward** (composite utility):
  - marginal reduction in nighttime temperature (**environmental benefit**)
  - weighted benefit to low-income populations (**equity**)
  - implementation cost (area-dependent, nonlinear)
- **Constraint**:
  - fixed municipal budget (≈ **$27M**, based on Durham, NC public data)

### Model overview

#### 1) Greenspace → temperature reduction (predictive component)

We estimate a relationship between greenspace percentage and nighttime temperature reduction using **OLS regression**, selecting an **exponential model without intercept** based on statistical fit and interpretability. This component is used **predictively** inside planning, and is **not presented as a causal claim**.

#### 2) Sequential optimization via Q-learning

Rather than solving a one-shot allocation, we treat greenery deployment as a **multi-step policy**:

- each action changes the future state of the city (and thus future returns)
- the planner must handle **diminishing returns** and **budget exhaustion**
- long-term planning is captured with **discounted** cumulative utility

We implement an **on-policy, function-approximation–based Q-learning** framework to learn a planting strategy that maximizes total discounted utility under the budget constraint.

### Key results (from the project report)

Under a **$27.2M** budget constraint, the learned policy:

- selects **15** priority locations for greenery development
- allocates different magnitudes of greenspace increase per location
- achieves average nighttime temperature reduction of **~0.72°C**
- systematically prioritizes **low-income** census blocks, even when accounting for cost

The model output is a concrete plan: **where to plant, how much to plant, and why**.

### Why reinforcement learning?

While this problem can be approximated as static optimization, RL aligns well with real governance constraints:

- staged, time-extended execution (e.g., annual budgets)
- naturally supports changing states during rollout
- learns **policies** rather than one-off allocations

### Limitations

- spatial spillovers between neighboring blocks are not explicitly modeled
- greenspace is treated as homogeneous (no vegetation type/species detail)
- area is approximated using a circular nearest-neighbor method due to data limitations

### Future work

- incorporate spatial adjacency / graph-based spillover effects
- extend reward design with public health or energy-demand metrics
- compare against greedy or integer-programming baselines
- apply the framework to other cities with similar climate/demographics

### Project context

This project was originally developed for a mathematical modeling competition, and is presented as a standalone applied research / policy modeling project suitable for:

- applied ML / RL portfolios
- urban analytics research
- public-interest AI case studies

### Authors

Team 6:

- Jiashu Huang
- Jungyoon Lim
- Tianyu Zhou

Brown University

