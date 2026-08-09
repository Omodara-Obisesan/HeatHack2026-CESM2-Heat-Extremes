# HeatHack2026: Statistical Modeling of Heat Extremes Using CESM2 Large Ensemble

## Overview

This repository contains the analysis developed during **HeatHack 2026** at the National Center for Atmospheric Research (NCAR).

The project investigates the question:

**Is the 100-year heat extreme getting more extreme?** using the CESM2 Large Ensemble (100 ensemble members) and Generalized Extreme Value (GEV) models.

## Study Region

U.S. Southwest

Period: **1951–2010**

Variable:
Daily Maximum 2-m Air Temperature (TREFHTMX)

## Methods

The analysis includes:

- Annual maximum daily temperature
- Stationary GEV analysis
- Nonstationary GEV analysis
- GEV parameter estimation (μ, σ, ξ)
- 100-year return levels
- Trend analysis
- Ensemble statistics
- Ridge plots
- Regional visualization

## Software

- Python
- xarray
- NumPy
- SciPy
- matplotlib
- Cartopy
- Jupyter Notebook

## Repository Structure

CESM2_Heat_Extremes_GEV.ipynb
figures/
README.md

## Example Results

### Nonstationary GEV Trends

![GEV μ Trend](figures/GEV_mu_trend.png)

![GEV σ Trend](figures/GEV_sigma_trend.png)

![GEV ξ](figures/GEV_xi_map.png)

![100-year Return Level](figures/GEV_100yr_return_level_trend.png)

### Distributional Shift

![Ridge Plot](figures/ridge_plot_median_SW.png)

### Stationary GEV Analysis

![Stationary GEV](figures/Stationary_GEV_AllVariables_at_HighestMuGridCell.png)

## Author

**Omodara Obisesan**

HeatHack 2026
