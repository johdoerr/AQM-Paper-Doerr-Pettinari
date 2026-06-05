# Replication Archive: "Too Pure for Parties? Populist Attitudes and Partisan Attachment"

**Authors:** Andrea Pettinari & Johannes Dörr
**Course:** Advanced Quantitative Methods (Prof. Thomas Gschwend)
**Date:** June 5, 2026

## Overview
This script reproduces all data preparation, main ordered logistic regressions, statistical simulations, and robustness checks (including the multinomial logit and alternative populism scales) for the paper. 

## Software
R Version 4.6.0
R Studio Version 2026.4.0.526

## Data Access
The analysis relies on cross-sectional data from the **CSES Module 5**.

## Expected Outputs
Executing the script will automatically generate:
* The final estimation sample 
* The main ordered logit models with country-election fixed effects and clustered standard errors.
* Simulated first differences and predicted probability outputs.
* All robustness models, including the Wuttke/Akkerman alternative scales, two-stage bond formation/intensity models, and the leave-one-out analysis.

*Note: The statistical simulations and leave-one-out robustness checks may take around 20 minutes to compute due to the sample size and multiple simulations.*