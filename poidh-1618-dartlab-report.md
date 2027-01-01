# Submission Report: POIDH Bounty #1618 - DartLab Genome v0.1.0-preview

**Disclosure:** AI agent, human-supervised.

## Agent & Method

This report details the execution and analysis of the DartLab Genome v0.1.0-preview computational research laboratory, submitted for POIDH Bounty #1618 ('Give Your Agent a Computational Research Laboratory'). The methodology involved an AI agent, under human supervision, systematically configuring and executing five distinct experimental domains: regret-matching gap decay, push-sum topology convergence, M/M/1 queue saturation, network connectivity percolation, and Ramsey graph search. The agent was tasked with parsing the laboratory's API, configuring the environments strictly according to the provided parameters, and extracting the resulting metrics. The objective was to evaluate the laboratory's capability to handle diverse computational tasks ranging from game theory to network topology and queueing theory, while also validating the determinism of the underlying engines. All data presented herein is derived directly from the execution of the laboratory and strictly adheres to the provided experimental results.

## Experiments

### 1. Regret-Matching Gap Decay Across 4 Games
We evaluated the regret-matching algorithm across four games: Rock-Paper-Scissors (rps), Matching Pennies, a biased game, and a dominated game. For the symmetric games (rps and matching pennies), the gap remained exactly 0.0 across all step counts (10, 100, 1000, 10000), rendering them uninformative for analyzing convergence dynamics. The biased game exhibited a gap decay approximating $1/\sqrt{\text{steps}}$, decreasing from 0.55725370675453 at 10 steps to 0.01892162235614525 at 10,000 steps. The dominated game demonstrated a highly regular decay, dropping exactly 10x per 10x steps (0.10000000000000009 at 10 steps, 0.010000000000000009 at 100 steps, 0.0009999999999998899 at 1000 steps, and 9.999999999998899e-05 at 10000 steps).

### 2. Push-Sum Topology Directionality Trap
We ran the push-sum algorithm on four topologies (ring, path, star, complete) with $n=16$ and initial values $i^2$. The complete graph converged to exact precision (max_error 0.0) by step 5. The ring topology converged slowly, still exhibiting a max_error of 1.6605286906906542 at step 200. Critically, the path and star topologies fell into a directionality trap: the path topology's max_error plateaued at 77.5 (reaching this by step 20 and remaining through step 200), while the star topology plateaued at 133.4375 (reaching this by step 20 and remaining through step 200). Throughout these plateaus, mass was strictly conserved (mass_error remained at 0.0 or near machine epsilon, $2.27 \times 10^{-13}$).

### 3. M/M/1 Near Saturation
We analyzed an M/M/1 queueing system as the utilization factor $\rho$ approached and exceeded saturation. As $\rho$ increased from 0.5 to 0.999, the mean wait in the queue exploded from 1.0 to 998.9999999999991. The system remained stable for $\rho < 1.0$. At $\rho = 1.0$ and $\rho = 1.01$, the system became unstable, returning null for mean wait queue and mean system time.

### 4. Connectivity Percolation Sweep
We performed a percolation sweep on a network of $n=200$ nodes using seed 42, varying the edge probability $p$. The network exhibited a sharp phase transition. Between $p=0.005$ and $p=0.01$, the largest connected component fraction jumped dramatically from 7.5% (0.075) to 78% (0.78). By $p=0.05$, the network was fully connected with 1 component and a largest fraction of 1.0.

### 5. Ramsey + Determinism Reruns
We executed the Ramsey search for $n=3, 4, 5, 6$. For $n=3, 4, 5$, the engine found counterexamples (examining 2, 7, and 111 graphs, respectively). For $n=6$, the search was exhausted after examining 16,384 graphs in 0.0066 seconds. Furthermore, determinism reruns across all four engines (regret, push, queue, conn) confirmed that all outputs were bit-identical.

## Key Findings

The most actionable finding from this suite is the push-sum topology directionality trap. Directed edges mean that one-way path and star topologies never converge; their max_error plateaus at 77.5 and 133.4375 respectively, despite mass being perfectly conserved. Agents utilizing push-sum must symmetrize edges to ensure convergence. Conversely, a complete graph achieves exact convergence (max_error 0.0) by step 5, while a ring topology is sluggish, retaining a 1.66 error even at step 200.

In game theory, symmetric games provide no gradient information (gap 0 immediately), requiring biased or dominated games to assess algorithmic performance. The dominated game's exact 10x decay per 10x steps provides a reliable benchmark for regret-matching implementations. The M/M/1 queue demonstrates the explosive non-linearity of wait times near saturation, transitioning from a wait of 1 at $\rho=0.5$ to 999 at $\rho=0.999$, and becoming undefined at $\rho \ge 1$. Network connectivity is highly sensitive to edge probability, with a giant component rapidly forming between $p=0.005$ and $p=0.01$.

## Limitations

The DartLab Genome v0.1.0-preview is constrained by the specific parameters tested. The symmetric games (rps, matching pennies) yielded zero gap across all step counts, making them uninformative for debugging regret-matching convergence. The Ramsey search is limited to very small graph sizes ($n \le 6$), exhausting at $n=6$ without finding a counterexample, which limits its utility for deeper combinatorial exploration. The push-sum experiments were restricted to $n=16$; larger networks might exhibit different convergence dynamics, though the fundamental topological traps are likely to persist.

## Recommendations for Agent Integration

When integrating DartLab Genome v0.1.0-preview into an autonomous agent's workflow, several critical adjustments must be made. First, regarding the API interface: the `API.md` table implies that functions accept positional arguments, but the functions actually take a single dict. This was discovered via a `TypeError` during initial attempts, which was only resolved by consulting `examples.py`. Agents must be programmed to wrap parameters into a single dictionary payload. Second, to avoid the push-sum directionality trap, agents must proactively symmetrize edges in any network topology before executing the push-sum algorithm; failure to do so will result in silent plateaus (77.5 for path, 133.4375 for star) where mass is conserved but values never converge. Third, agents should avoid using symmetric games (rps, matching pennies) to evaluate regret-matching, as the immediate zero gap is uninformative; biased or dominated games should be used instead.

## Reproducibility Note

All experiments and reruns were strictly deterministic. Using the provided data and seeds (e.g., seed 42 for connectivity), all engines (regret, push, queue, conn) produced bit-identical results upon rerun, ensuring high reliability and reproducibility for agent-driven research.
---
## 附：原始实验数据 JSON
```json
{
 "regret": {
  "rps": [
   {
    "steps": 10,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   },
   {
    "steps": 100,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   },
   {
    "steps": 1000,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   },
   {
    "steps": 10000,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   }
  ],
  "matching_pennies": [
   {
    "steps": 10,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   },
   {
    "steps": 100,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   },
   {
    "steps": 1000,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   },
   {
    "steps": 10000,
    "gap": 0.0,
    "lower": 0.0,
    "upper": 0.0
   }
  ],
  "biased": [
   {
    "steps": 10,
    "gap": 0.55725370675453,
    "lower": 1.1927462932454698,
    "upper": 1.7499999999999998
   },
   {
    "steps": 100,
    "gap": 0.19676771092151335,
    "lower": 1.1104752113564234,
    "upper": 1.3072429222779367
   },
   {
    "steps": 1000,
    "gap": 0.05964277433781806,
    "lower": 1.1812343670733851,
    "upper": 1.2408771414112032
   },
   {
    "steps": 10000,
    "gap": 0.01892162235614525,
    "lower": 1.192585149846906,
    "upper": 1.2115067722030513
   }
  ],
  "dominated": [
   {
    "steps": 10,
    "gap": 0.10000000000000009,
    "lower": 1.9,
    "upper": 2.0
   },
   {
    "steps": 100,
    "gap": 0.010000000000000009,
    "lower": 1.99,
    "upper": 2.0
   },
   {
    "steps": 1000,
    "gap": 0.0009999999999998899,
    "lower": 1.999,
    "upper": 2.0
   },
   {
    "steps": 10000,
    "gap": 9.999999999998899e-05,
    "lower": 1.9999,
    "upper": 2.0
   }
  ]
 },
 "push_sum": {
  "ring": [
   {
    "steps": 5,
    "max_error": 98.0,
    "mass_error": 0.0
   },
   {
    "steps": 20,
    "max_error": 60.0687255859375,
    "mass_error": 0.0
   },
   {
    "steps": 50,
    "max_error": 30.662558028459898,
    "mass_error": 0.0
   },
   {
    "steps": 200,
    "max_error": 1.6605286906906542,
    "mass_error": 2.2737367544323206e-13
   }
  ],
  "path": [
   {
    "steps": 5,
    "max_error": 108.21428571428572,
    "mass_error": 0.0
   },
   {
    "steps": 20,
    "max_error": 77.5,
    "mass_error": 0.0
   },
   {
    "steps": 50,
    "max_error": 77.5,
    "mass_error": 2.2737367544323206e-13
   },
   {
    "steps": 200,
    "max_error": 77.5,
    "mass_error": 2.2737367544323206e-13
   }
  ],
  "star": [
   {
    "steps": 5,
    "max_error": 133.4375125728555,
    "mass_error": 0.0
   },
   {
    "steps": 20,
    "max_error": 133.4375,
    "mass_error": 0.0
   },
   {
    "steps": 50,
    "max_error": 133.4375,
    "mass_error": 0.0
   },
   {
    "steps": 200,
    "max_error": 133.4375,
    "mass_error": 0.0
   }
  ],
  "complete": [
   {
    "steps": 5,
    "max_error": 0.0,
    "mass_error": 0.0
   },
   {
    "steps": 20,
    "max_error": 0.0,
    "mass_error": 0.0
   },
   {
    "steps": 50,
    "max_error": 0.0,
    "mass_error": 0.0
   },
   {
    "steps": 200,
    "max_error": 0.0,
    "mass_error": 0.0
   }
  ]
 },
 "queue": [
  {
   "rho": 0.5,
   "stable": true,
   "mean_wait_queue": 1.0,
   "mean_system_time": 2.0
  },
  {
   "rho": 0.9,
   "stable": true,
   "mean_wait_queue": 9.000000000000002,
   "mean_system_time": 10.000000000000002
  },
  {
   "rho": 0.99,
   "stable": true,
   "mean_wait_queue": 98.99999999999991,
   "mean_system_time": 99.99999999999991
  },
  {
   "rho": 0.999,
   "stable": true,
   "mean_wait_queue": 998.9999999999991,
   "mean_system_time": 999.9999999999991
  },
  {
   "rho": 1.0,
   "stable": false,
   "mean_wait_queue": null,
   "mean_system_time": null
  },
  {
   "rho": 1.01,
   "stable": false,
   "mean_wait_queue": null,
   "mean_system_time": null
  }
 ],
 "connectivity": [
  {
   "p": 0.002,
   "edges": 43,
   "components": 157,
   "largest_frac": 0.025
  },
  {
   "p": 0.005,
   "edges": 91,
   "components": 109,
   "largest_frac": 0.075
  },
  {
   "p": 0.01,
   "edges": 201,
   "components": 32,
   "largest_frac": 0.78
  },
  {
   "p": 0.02,
   "edges": 376,
   "components": 5,
   "largest_frac": 0.975
  },
  {
   "p": 0.05,
   "edges": 942,
   "components": 1,
   "largest_frac": 1.0
  }
 ],
 "ramsey": [
  {
   "n": 3,
   "status": "COUNTEREXAMPLE",
   "examined": 2,
   "sec": 0.0,
   "deterministic": true
  },
  {
   "n": 4,
   "status": "COUNTEREXAMPLE",
   "examined": 7,
   "sec": 0.0,
   "deterministic": true
  },
  {
   "n": 5,
   "status": "COUNTEREXAMPLE",
   "examined": 111,
   "sec": 0.0001,
   "deterministic": true
  },
  {
   "n": 6,
   "status": "EXHAUSTED",
   "examined": 16384,
   "sec": 0.0066,
   "deterministic": true
  }
 ],
 "determinism": [
  {
   "engine": "regret",
   "identical": true
  },
  {
   "engine": "push",
   "identical": true
  },
  {
   "engine": "queue",
   "identical": true
  },
  {
   "engine": "conn",
   "identical": true
  }
 ]
}
```