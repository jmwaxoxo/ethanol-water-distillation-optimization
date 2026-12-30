# Ethanol–Water Distillation | Process Simulation & Energy Optimization

**Joshua Mwashi** · Chemical Engineering, North Carolina State University · Class of 2028  
December 2026 · Aspen Plus V12.1 · Independent engineering project

> I developed this model using NC State’s academic Aspen access. Before making this repository public, I will review the university’s [Aspen licensing guidance](https://it.engr.ncsu.edu/get-software/engineering-software/aspen/) and obtain any required approval to share the simulation files, results and documentation.

## Project overview

I built a steady-state ethanol–water distillation model to investigate how reflux ratio and feed location affect separation and energy demand. My goal was to reduce specific reboiler energy without dropping below my baseline ethanol purity and recovery of 81.0902%.

**My result:** I reduced simulated reboiler duty by **17.83% (263.81 kW)** at a molar reflux ratio of 1.4 and feed stage 19. I confirmed **81.1407 mol%** ethanol purity and **81.1407%** recovery in a separate run. This was the best feasible configuration I tested, not a proven global optimum.

## Model configuration

| Specification | Value |
|---|---|
| Simulation software | Aspen Plus V12.1 |
| Thermodynamic method | NRTL |
| Unit operation | RadFrac, equilibrium, vapor–liquid |
| Condenser / reboiler | Total / kettle |
| Model stages | 20 (stage 1 condenser, stage 20 reboiler) |
| Feed | 100 kmol/h, 40 mol% ethanol, 60 mol% water |
| Feed temperature / pressure | 25 °C / 1.01325 bar |
| Stage pressure drop | 0 bar |
| Distillate flow | 40 kmol/h |
| Baseline reflux ratio / feed stage | 2.0 / 10 |
| Optimized reflux ratio / feed stage | 1.4 / 19 |
| Feed convention | Above-Stage |

```mermaid
flowchart LR
    A["S1: ethanol + water"] --> B["B1: RadFrac"]
    B --> C["S5: ethanol-rich distillate"]
    B --> D["S6: water-rich bottoms"]
    E["Reboiler heat input"] --> B
    B --> F["Condenser heat removed"]
```

I selected NRTL to account for nonideal ethanol–water liquid behavior and used the binary interaction parameters from Aspen’s database.

## Engineering calculations

For feed F, distillate D, bottoms B, ethanol feed fraction z and product fractions x:

- Overall molar balance: F = D + B.
- Ethanol balance: Fz = D x_D + B x_B.
- Ethanol purity (%) = 100 x_D.
- Ethanol recovery (%) = 100 D x_D / (Fz).
- Energy balance: Q_reb + Q_cond = H_D + H_B - H_F (condenser duty is negative).
- Specific reboiler energy (kWh/kg) = Q_reb (kW) / ethanol product mass flow (kg/h).
- Duty reduction (%) = 100 (Q_base - Q_opt) / Q_base.
- Conversion: 1 Gcal/h = 1162.222 kW.

I fixed D at 40 kmol/h, equal to the ethanol feed flow, so purity and recovery coincide numerically in my model.

## Sensitivity analysis

I ran three sensitivity studies in Aspen for a total of 39 evaluations (7 + 8 + 24, including overlapping conditions and excluding additional reference rows). I ran the baseline and final validation separately.

### 1. Reflux ratio (feed stage 10)

| Reflux ratio | Ethanol purity (mol%) | Reboiler duty (Gcal/h) |
|---:|---:|---:|
| 0.5 | 72.3100 | 0.707016 |
| 1.0 | 77.2237 | 0.895685 |
| 1.5 | 79.6554 | 1.08449 |
| 2.0 | 81.0822 | 1.27328 |
| 2.5 | 82.0173 | 1.46200 |
| 3.0 | 82.6802 | 1.65070 |
| 4.0 | 83.5632 | 2.02802 |

I found that increasing reflux improved separation, but with diminishing gains in purity and an approximately linear increase in energy demand.

### 2. Feed stage (reflux ratio 2.0)

| Feed stage | Ethanol purity (mol%) | Reboiler duty (Gcal/h) |
|---:|---:|---:|
| 4 | 74.8121 | 1.27631 |
| 6 | 78.0881 | 1.27456 |
| 8 | 79.9221 | 1.27372 |
| 10 | 81.0845 | 1.27327 |
| 12 | 81.8880 | 1.27302 |
| 14 | 82.4495 | 1.27283 |
| 16 | 82.8980 | 1.27269 |
| 18 | 83.1913 | 1.27261 |

I found that moving the feed downward improved purity with relatively little change in duty.

### 3. Combined optimization

I tested reflux ratios of 1.0, 1.2, 1.4, 1.6, 1.8 and 2.0 at feed stages 16, 17, 18 and 19. I summarized the highest-purity point at each reflux ratio below.

| Reflux ratio | Feed stage | Purity (mol%) | Reboiler duty (Gcal/h) | Meets baseline target? |
|---:|---:|---:|---:|---|
| 1.0 | 18 | 78.6920 | 0.895343 | No |
| 1.2 | 19 | 80.0722 | 0.970802 | No |
| **1.4** | **19** | **81.1430** | **1.04626** | **Yes — selected** |
| 1.6 | 19 | 81.9905 | 1.12170 | Yes |
| 1.8 | 19 | 82.6841 | 1.19715 | Yes |
| 2.0 | 19 | 83.2492 | 1.27258 | Yes |

## Standalone validation

| Metric | Baseline | Optimized |
|---|---:|---:|
| Reflux ratio | 2.0 | 1.4 |
| Feed stage | 10 | 19 |
| Ethanol purity (mol%) | 81.0902 | 81.1407 |
| Ethanol recovery (%) | 81.0902 | 81.1407 |
| Ethanol product flow (kmol/h) | 32.43608 (calculated) | 32.4563 |
| Ethanol product mass (kg/h) | ≈1494.3 | 1495.23 |
| Reboiler duty (Gcal/h) | 1.27325 | 1.04626 |
| Condenser duty (Gcal/h) | -1.13494 | -0.907988 |
| Reboiler power (kW) | 1479.80 | 1215.99 |
| Specific reboiler energy (kWh/kg ethanol) | ≈0.990 | ≈0.813 |

My baseline simulation converged without errors or warnings, and I checked its overall molar, mass and energy balances to the reported precision. I checked the optimized overall and component material balances as well, but did not capture a separate optimized enthalpy balance. I calculated a reduction of approximately 17.88% in specific reboiler energy. My predicted and standalone purity values differed by 0.0023 percentage points.

## My simulation workflow

1. In Aspen Plus, I created a Chemicals with Metric Units simulation and added ETHANOL and WATER as conventional components.
2. I selected NRTL and retained the retrieved binary interaction parameters.
3. I placed a RadFrac block B1 and connected S1 feed and liquid product outlets S5 (distillate) and S6 (bottoms).
4. I specified the configuration in the model table above and ran the baseline.
5. I created a sensitivity study with B1 Block-Var MOLE-RR (COL-SPECS) and reflux values listed above.
6. I defined the output variables: PURITY (S5 MIXED ETHANOL Mole-Frac), ETHFLOW (S5 MIXED ETHANOL Mole-Flow), QREB (B1 REB-DUTY, RESULTS), QCOND (B1 COND-DUTY, RESULTS). I tabulated all four.
7. I made a second sensitivity study varying FEED-STAGE (B1, FEEDS, ID1=S1) over the listed feed stages; I used the same outputs.
8. I made a third combined sensitivity study using the six reflux ratios and four feed stages. I selected the minimum specific-energy case that met baseline purity and recovery.
9. In a separate simulation copy, I disabled the studies, set R=1.4 and feed stage=19, and ran the simulation. I compared the stream and block results against the baseline.

## Limitations and next work

- I used a steady-state equilibrium-stage model; I did not establish physical tray count, hydraulic feasibility, equipment size, utility costs or experimentally validated savings.
- The ethanol–water azeotrope limits ordinary distillation at a fixed pressure; I did not attempt dehydration beyond that limit.
- The optimized purity margin is small (0.0505 percentage points); I would next test a finer grid, tighter tolerances and robustness.
- I would evaluate feed-temperature changes, pressure drop, tray efficiencies and utility economics before proposing industrial implementation.

## Suggested repository structure (after authorization)

```text
ethanol-water-distillation/
├── README.md
├── docs/
│   ├── Ethanol_Water_Distillation_Technical_Report.pdf
│   └── Portfolio_Documentation.md
└── simulations/
    ├── Ethanol_Water_Distillation_Optimization.apw
    └── Ethanol_Water_Distillation_Optimized.apw
```

I keep my Aspen simulation files in university storage. I will only include them in a public repository if the license permits sharing.

## Skills demonstrated

Aspen Plus, RadFrac, thermodynamic model selection, vapor–liquid equilibrium, mass and energy balances, numerical convergence, sensitivity analysis, constrained operating-point selection and technical communication.

## Data provenance

I recorded these values from my Aspen Plus V12.1 simulation outputs on December 30, 2026. I calculated the baseline ethanol mass flow and specific energy from the reported flow, composition and duties. These results are from a simulation, not plant measurements.
