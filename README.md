# ⚡ 5-Bus Power System: Y-Bus and Load Flow Analysis in PowerWorld

Modeling and analysis of a 5-bus power system in **PowerWorld Simulator**, completed for the **EEE 321L Power System I Laboratory** course at BRAC University (Summer 2026).

## Overview

The system has two generators, two transformers, three transmission lines and two loads. The project covers three tasks:

1. Drawing the system in PowerWorld Simulator
2. Finding the **Y-bus** matrices
3. Running a **load-flow analysis** with the **Gauss-Seidel** method

## System Description

| Bus | Type | Connected to |
| Bus 1 | Slack (swing) | Generator G1 |
| Bus 2 | Load (PQ) | Load: 800 MW, 280 Mvar |
| Bus 3 | Voltage-controlled (PV) | Generator G2 and a load of 80 MW, 40 Mvar |
| Bus 4 | Load (PQ) | Connection point |
| Bus 5 | Load (PQ) | Connection point |

- **Transformer 1** connects Bus 1 and Bus 5
- **Transformer 2** connects Bus 3 and Bus 4
- **Transmission lines** connect Bus 5–4, Bus 5–2 and Bus 4–2

## Method

### 1. Y-bus matrix
The positive, negative and zero-sequence Y-bus matrices were obtained from PowerWorld's fault analysis tool by applying a small fault impedance of **R = 0.01 p.u., X = 0.02 p.u.**

### 2. Load flow (Gauss-Seidel)
The load flow was solved in PowerWorld using the Gauss-Seidel method. The results below come from the solved case.



### State variables

| Bus | Bus type | Voltage magnitude | Voltage angle |
| Bus 1 | Slack | 1.0000 p.u. | 0.00° |
| Bus 2 | PQ | 0.8300 p.u. | −42.49° |
| Bus 3 | PV | 1.0700 p.u. | −20.73° |
| Bus 4 | PQ | 1.0400 p.u. | −22.86° |
| Bus 5 | PQ | 0.9600 p.u. | −24.32° |

### Transmission line losses

| Line | Active loss | Reactive loss |
| Line 1 (Bus 5–4) | 2.29 MW | −18.45 Mvar |
| Line 2 (Bus 5–2) | 17.28 MW | 121.37 Mvar |
| Line 3 (Bus 4–2) | 12.77 MW | −9.13 Mvar |
| **Total** | **32.34 MW** | **93.79 Mvar** |

### Transformer losses

| Transformer | Active loss | Reactive loss |
| Transformer 1 (Bus 1–5) | 2.58 MW | −0.10 Mvar |
| Transformer 2 (Bus 3–4) | 2.11 MW | −66.24 Mvar |
| **Total** | **4.69 MW** | **−66.34 Mvar** |

### Power consumed by loads

| Load | Active power | Reactive power | Apparent power |
| Bus 2 | 800 MW | 280 Mvar | 847.58 MVA |
| Bus 3 | 80 MW | 40 Mvar | 89.44 MVA |
| **Total** | **880 MW** | **320 Mvar** | **937.02 MVA** |

## Observations

- Bus 2, which carries the heaviest load (800 MW), has the lowest voltage at **0.83 p.u.**, well below the usual 0.95–1.05 p.u. range. This shows how a heavy load at the end of the network pulls the voltage down.
- Line 2 (Bus 5–2) feeds that load and has the largest line loss (17.28 MW).
- Some branches show negative reactive loss, which means they generate more reactive power (line charging) than they consume.

## What I Learned

- Building and simulating a power system in PowerWorld Simulator
- How Y-bus matrices are formed and how fault analysis can be used to obtain them
- Solving load flow with the Gauss-Seidel method
- Reading bus voltages, power flows and losses to judge system performance


To open the case file, use PowerWorld Simulator (a free educational version is available from PowerWorld).

## Course

EEE 321L, Power System I Laboratory, Summer 2026. Department of Electrical and Electronic Engineering, BRAC University, Dhaka, Bangladesh.
