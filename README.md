# Policy Gradient Methods on Continuous Control

Course project, Foundations of Modern AI, IIT Kanpur (Aug–Nov 2026).

## Problem
Compared how policy-gradient methods trade stability against sample efficiency on continuous control.

## Approach
Implemented VPG, TRPO (conjugate gradient with line search) and PPO from scratch in PyTorch with a shared actor-critic and GAE, and ran them on MuJoCo HalfCheetah and Walker2d for 800K steps.

## Result
TRPO led on HalfCheetah (4241 vs. 1821 for VPG) and PPO on Walker2d (3436 vs. 458).

## Contents
- `policy_gradients.ipynb`: implementation and experiments
- `report.pdf`: report

---
Shrey Solanki, IIT Kanpur · [github.com/Scientific-Shrey](https://github.com/Scientific-Shrey)
