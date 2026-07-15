# Used Car Price Analysis

## Overview

This project applies the CRISP-DM framework to understand what factors affect used car prices. The goal is to help used car dealers make better inventory and pricing decisions.

## Data

The dataset contains used car listings with features such as price, year, manufacturer, condition, mileage, fuel type, transmission, drive type, vehicle type, and location.

## Methods

The analysis includes data cleaning, exploratory visualizations, feature preprocessing, and regression modeling. I compared Linear Regression, Ridge Regression, Lasso Regression, and Random Forest using cross-validated RMSE.

## Key Findings

- Random Forest performed best, with a cross-validated RMSE of about $5,661 and a test RMSE of about $5,559.
- Vehicle year, mileage, fuel type, drive type, cylinders, manufacturer, condition, transmission, and vehicle type were important pricing factors.
- Newer, lower-mileage vehicles in better condition generally have higher prices.
- Vehicles with weaker title status, poor condition, or high mileage should be priced more conservatively.

## Recommendations

Dealers should prioritize newer, lower-mileage vehicles in good condition. Manufacturer and vehicle type should also be considered when deciding what to stock and how to price inventory.

## Notebook

[View the analysis notebook](practical_application_II_starter/prompt_II.ipynb)
