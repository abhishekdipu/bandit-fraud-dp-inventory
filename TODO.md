# DRL Lab 1: TODO

Due **Sat 12 Dec 2026** (no due time on Taxila, so don't leave it to the last evening). Two PDFs: "Team # – MAB" and "Team # – DP".

## Layout (plan)
```
notebooks/01_mab_fraud.ipynb      # Part 1
notebooks/02_dp_inventory.ipynb   # Part 2
data/                             # datasets (git-ignored)
screenshots/                      # timestamped, from the Prayogshala VM
report/                           # exported PDFs
```

## 0. Setup
- [ ] Confirm G = 158 → L = 5, n = 4, seed = 158
- [ ] Download both datasets (BITS email) into `data/`
- [ ] Prayogshala VM access; first cell prints timestamp + VM ID
- [ ] Take timestamped screenshots throughout

## 1. MAB: credit-card fraud (6 marks)
- [ ] Data: amt / category / is_fraud, drop PII, L clusters (report ranges), arm = cluster × M + category, drop empty arms
- [ ] T1: show G, L, M, valid arms, first 10 rows, per-arm counts + μ_k; `CardFraud` env; bandit vs MDP
- [ ] T2: Random + Greedy (each arm once first), 50,000 rounds
- [ ] T3: ε-Greedy, ε = 0.01 / 0.05 / 0.10 + analysis
- [ ] T4: UCB, c = 2 + one small value (0.1–0.5) + analysis
- [ ] T5: ≥ 5 seeds × 7 configs; cumulative reward + regret plots; results table; discussion
- [ ] Export "Team # – MAB" PDF

## 2. DP: inventory (6 marks)
- [ ] Data: demand + avg cost per product × month; missing-value fill; pick n products with seed G
- [ ] Per product: C, initial inventory, X_max, Δ (rounding rules)
- [ ] T1: env (reset, step, get_valid_actions, model); MDP explanation; ≥ 3 hand-checked examples (PDF example = −8460)
- [ ] T2A: Value Iteration (θ = 1e-3): sweeps, final Δ, runtime, V, policy
- [ ] T2B: Policy Iteration (consistent tie-break): improvements, eval sweeps, runtime, V, policy
- [ ] T3: heatmaps per product; ≥ 100 shared demand trajectories; costs, unmet demand, fulfilment %
- [ ] T4: VI vs PI table + 6 discussion questions + re-solve with shortage penalty = 5 × cost
- [ ] Export "Team # – DP" PDF

## 3. Submit
- [ ] Both PDFs have seeds, parameters, commented code, iteration outputs, convergence plots
- [ ] Submit both PDFs on Taxila
