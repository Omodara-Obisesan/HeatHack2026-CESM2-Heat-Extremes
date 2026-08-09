# HeatHack2026: Statistical Modeling of Heat Extremes Using the CESM2 Large Ensemble

![GEV Summary](figures/GEV_summary_maps.png)

## Overview

This repository contains the analysis developed during **HeatHack 2026** at the **National Center for Atmospheric Research (NCAR)**.

The project investigates how extreme heat has evolved across the U.S. Southwest using the **CESM2 Large Ensemble (100 ensemble members)** and **Generalized Extreme Value (GEV)** models. The goal is to quantify changes in the intensity, variability, and frequency of rare heat events.

## Research Question

> **Is the 100-year heat extreme getting more extreme?**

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

## Key Findings

- The GEV location parameter (μ) generally increased across the study region, indicating that annual temperature extremes have become hotter.
- The estimated 100-year return level increased over much of the Southwest, suggesting increasingly severe rare heat events.
- Ridge plots show a rightward shift in the distribution of annual maximum temperatures between the early and late analysis periods.
- Stationary GEV analyses reveal both substantial interannual variability and long-term changes in extreme temperature characteristics.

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

## Acknowledgements

This work was developed during **HeatHack 2026** at the **National Center for Atmospheric Research (NCAR)**. I sincerely thank **Professor Karen McKinnon**, the organizers, mentors, and fellow participants for creating an engaging and collaborative learning experience.

## Author

**Omodara Obisesan**

HeatHack 2026
