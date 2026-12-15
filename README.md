# Vectorized Monte Carlo Option Pricing & Black-Scholes Validation

A high-performance MATLAB implementation for pricing European Call options using Monte Carlo simulations under Geometric Brownian Motion (GBM), validated against the exact analytical Black-Scholes-Merton formula.

## Overview

While analytical solutions like the Black-Scholes model exist for standard European options, numerical methods such as Monte Carlo simulation are essential for pricing path-dependent and exotic derivatives. This project builds a fast, scalable simulation engine from scratch in MATLAB, simulating **1,000,000 independent price paths** over 252 trading days and verifying convergence against the closed-form solution.

## Mathematical Framework

Asset prices are modeled using **Geometric Brownian Motion (GBM)** under the risk-neutral measure:

$$dS_t = r S_t dt + \sigma S_t dW_t$$

Applying Itô's Lemma yields the exact discretized transition equation for a time step $dt$:

$$S_{t+dt} = S_t \exp\left(\left(r - \frac{1}{2}\sigma^2\right)dt + \sigma\sqrt{dt}Z\right), \quad Z \sim \mathcal{N}(0,1)$$

For a European Call option with strike price $K$ and maturity $T$, the risk-neutral price is the discounted expected payoff:

$$C = e^{-rT} \, \mathbb{E}\left[\max(S_T - K, 0)\right]$$

## Why It Was Built This Way (Design & Optimization)

* **Vectorized Computation Instead of Nested Loops:** Standard Monte Carlo implementations often use nested `for` loops (paths × time steps), which create severe overhead in MATLAB. Here, the loop iterates only over the 252 time steps while updating all **1,000,000 paths simultaneously** via element-wise matrix operations (`.*`).
* **Memory Pre-allocation & Batch RNG:** The full $N \times (\text{steps} + 1)$ price matrix `S` is pre-allocated using `zeros`, and the entire standard normal matrix `Z` is generated in one batch via `randn`. This eliminates dynamic memory resizing overhead during execution.
* **Zero Toolbox Dependencies:** To ensure the script runs on any base MATLAB installation without requiring the Statistics Toolbox, the Black-Scholes cumulative normal distribution $N(d)$ is computed directly using the built-in error function (`erf`):
  $$N(d) = \frac{1}{2}\left[1 + \text{erf}\left(\frac{d}{\sqrt{2}}\right)\right]$$

## Simulation Parameters & Results

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Initial Asset Price | $S_0$ | $100 |
| Strike Price | $K$ | $105 |
| Time to Maturity | $T$ | 1 year |
| Risk-Free Interest Rate | $r$ | 5% |
| Volatility | $\sigma$ | 25% |
| Time Steps | `steps` | 252 (trading days) |
| Simulated Paths | $N$ | 1,000,000 |

### Validation Output

| Pricing Method | Option Price |
| :--- | :---: |
| **Monte Carlo Simulation ($N = 10^6$)** | `9.9877` |
| **Black-Scholes Analytical** | `10.0022` |
| **Absolute Error** | `0.0145` |

The script also generates two diagnostic plots:
1. **Simulated Asset Price Paths (GBM):** Displays the first 100 sample paths alongside the overall mean trajectory.
2. **Price Distribution at Maturity:** A histogram of terminal prices $S_T$ highlighting the log-normal distribution relative to the strike price $K$.

## Repository Structure

```text
├── monte_carlo_pricing.m        # Main vectorized MATLAB simulation & validation script
├── Burak_Aydin_Documentation.pdf # Detailed technical report
├── Presentation.pdf             # Project overview slides
└── README.md                    # Project documentation
