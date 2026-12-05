# NIFTY-BSM-Options-Pricing
NIFTY-BSM-Options-Pricing
# NIFTY 50 Options Pricing Using Black-Scholes-Merton Model

## Overview

A Python-based implementation of the Black-Scholes-Merton (BSM) option pricing model to analyse NIFTY 50 call and put options.

This project uses historical volatility as a constant input across all strike prices to calculate theoretical option prices and examine their differences from observed market prices.

## Objectives

- Estimate annualised historical volatility using daily log returns.
- Calculate theoretical call and put prices using the BSM model.
- Compare theoretical valuations with observed market prices.
- Calculate and visualise option Greeks.
- Examine market-implied volatility across different strike prices.

## Methodology

**Volatility estimation:** 30-day historical volatility, annualised using the square root of 252 trading days.

**Volatility assumption:** A constant historical volatility of 15.67% across all strikes.

**Pricing model:** Black-Scholes-Merton.

**Underlying:** NIFTY 50.

## Key Analysis

1. Historical volatility estimation
2. Theoretical option pricing
3. Market vs theoretical price comparison
4. Delta, Gamma, Vega, Theta and Rho analysis
5. Implied volatility skew visualisation

## Tools & Libraries

Python | Jupyter Notebook | NumPy | Pandas | SciPy | Matplotlib

## Limitations

- Historical volatility is backward-looking.
- Constant volatility does not capture the market's strike-specific implied volatility surface.
- Last traded prices may not represent executable market prices.
- The model relies on simplifying assumptions underlying BSM.

## Disclaimer

This project is for educational and analytical purposes only. It does not constitute investment or trading advice.
