# Statistical Engineering & Simulation Project

## Overview
This project implements a statistical engine from scratch using pure Python. It calculates central tendency, dispersion, and detects outliers. It also simulates server crashes using Monte Carlo methods.

## Mathematical Logic

### Variance
Variance is calculated as:

- Population: sum((x - mean)^2) / n
- Sample: sum((x - mean)^2) / (n - 1)

### Median
- Odd: middle value
- Even: average of two middle values

## Setup

```bash
git clone <your-repo-link>
cd statistical_engine
python main.py