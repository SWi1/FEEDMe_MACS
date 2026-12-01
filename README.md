# FEEDMe Fecal Monosaccharide Analysis Code

Stephanie M.G. Wilson, December 2026

## Summary

This repository contains scripts for the analysis of fecal monosaccharides from the **F**iber **E**ffectively **E**ducates & **D**irects the **M**icrobiom**e** (FEEDMe) Study. These scripts accompany the formal manuscript which has been submitted for peer-review.

-  Hernandez, B.M.<sup>&dagger;</sup>,  Wilson, S.M.G.<sup>&dagger;</sup>, Blecksmith, S.E., Garcia, J.K.A., Caliz, G., Cagney, O., Chan, C.N., Sweetman, K.J., Stevens, G., Waheed, M., Mills, D.A., Lemay, D.G., Lebrilla, C.B., Smilowitz, J.T<sup>\*</sup>. Fecal Monosaccharides are Biomarkers of Dietary Intake in a Food-Based, High-Arabinose Intervention Study. <sup>&dagger;</sup>contributed equally to this work, <sup>\*</sup>corresponding author


## Required Software

-   R 4.6.1 (or newer)
-   RStudio '2026.9.0.174' (or newer)

## Required Files

#### Data Availability:  Requests for data described in this manuscript should be made via an email to the corresponding author.

1. **Fecal Monosaccharide Data**, FEEDMe_MACS_formatted_Feb_2026.xlsx
    - Tab 1, All Replicates - long
    - Tab 2, Replicates Avg - long,
    - Tab 3, Replicates Avg - Wide
    - Tab 4, Changes - long
    
    All values are Total MACS in mg/mg. Free MACS is currently not available. Raw values ("value") from the Lebrilla Lab underwent the following adjustments:  
    - **Dilution**: value_1 = as.numeric(value) * 500
    - **Unit conversion (ng to mg)**: value_2 = value_1 / 1000000
    - **Convert units to mg/mg**: conc = value_2/10
 
2. **Product Intake & Perception (PIP) Data, Intake of Study Foods**, FEEDME_PIP_Nutrient_Intakes.xlsx
    -   Tab 1 arabinose_total, total arabinose intakes over entire intervention period for each participant, these are the numbers used for compliance checks
    -   Tab 2, arabinose_day, total arabinose intakes by day during intervention for each participant
    -   Tab 3, nutrient_total, total nutrient intakes over entire intervention period for each participant
    -   Tab 4, nutrient_day, total Nutrient per Day for each participant
    -  Tab 5, food_nutrient_day, total Nutrient per Food and Day for each participant

3. **24-hour recall data from ASA24 (version 2024)**, FEEDMe_2026-04-28_68471_Totals_260803_FINAL.xlsx

4. **Baseline 12-month Food Frequency Questionnaire**, BLOCK_data-2025-05-30-17-05-21-raw-data-and-results.csv

5. **Anthropometric Data**, Data_Anthropometrics Study Visits_FEEDMe_250824_260522_FINAL.xlsx

6. **FEEDMe Foods Matched to WWEIA Codes**, FEEDMe_WWEIA_Codes.xlsx


## Suggested Order of Scripts

### Data Preparation
- **A0_FEEDMe_Covariate_Prep.Rmd**, loads FFQ and anthropometric data and prepares it for downstream analysis and visualization scripts.	

### Monosaccharide Analyses

- **A1_FEEDMe_MACS_NMDS.Rmd**, Generates an ordination figure examining changes in fecal MACS profiles over time and performs PERMANOVA to confirm if compositional changes differ by time. 			
- **A2_FEEDMe_MACS_lme.Rmd**, Performs mixed effects model to examine if fecal monosaccharides change statistically over time and creates model visualizations		
- **A3_FEEDMe_MACS-diet_analysis.Rmd**, Assesses whether single-day, two-day, or multi-day arabinose or fiber intake predicts  fecal MACS in the intervention sample.	

### Data Visualizations

- **PLOT_FEEDMe_Compliance.Rmd**, Creates multi-panel plot to show A) total arabinose intake ranges during the intervention in comparison to target ranges and B) Contribution of study food groups to total arabinose intake.
- **PLOT_FEEDMe_MACS_stacked_barplots.Rmd**, Generates a stacked barplot of the 14 fecal MACS across participants for each period of time. This script does this both as concentrations (mg/mg) and as relative abundance.
- **PLOT_FEEDMe_Weight.Rmd**, loads anthropometric data and creates the supplementary plot of weight changes over time. 
- **TABLE_FEEDMe_MACS_CVs.Rmd**, generates a summary table of CVs for each compound including overall CV, then by study period

