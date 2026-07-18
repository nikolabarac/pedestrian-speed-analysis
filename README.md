# Pedestrian Crossing Speed Analysis

[![DOI](https://img.shields.io/badge/DOI-10.5937%2Ftehnika2603291B-blue)](https://doi.org/10.5937/tehnika2603291B)

This repository contains a Jupyter Notebook presenting part of the analysis conducted for my **Bachelor’s thesis**, which focuses on the study of **pedestrian crossing speeds**. The research investigates how various factors influence pedestrian speed when crossing signalized intersections.

> 📄 **Update:** The research and analysis originating from this Bachelor's thesis has been officially published in the journal ***Tehnika***! You can access the peer-reviewed paper:  
> [**Read the full paper**](https://doi.org/10.5937/tehnika2603291B)

## Overview

The dataset includes observed pedestrian speeds along with several descriptive characteristics, such as:

- **Sex**
- **Age group**
- **Group walking behavior** (individual or in a group)
- **Crossing length** (shorter or longer than 12 meters)
- **Signal phase** (whether pedestrians started or ended crossing during the green or clearance time)

This notebook showcases a subset of the overall analysis, focusing on statistical methods for estimating and comparing pedestrian speeds.

![Location Picture](https://github.com/nikolabarac/pedestrian-speed-analysis/blob/master/location.png)

## Analysis Steps

1. **Exploratory Analysis**  
   Examination of pedestrian speed distributions and summary statistics.

2. **Confidence Interval Estimation**  
   The **confidence interval for the mean speed** is estimated based on the **Central Limit Theorem**, using the *t*-distribution as an approximation that converges to the normal distribution for large samples.

3. **Bootstrapping Method**  
   Application of the **Bootstrapping method** to estimate confidence intervals for both the **mean** and the **15th percentile**, as the percentile statistic does not follow a simple sampling distribution.

4. **Hypothesis Testing**  
   Several **hypothesis tests** are performed to evaluate differences in mean speeds between various groups (e.g., male vs. female pedestrians, group vs. individual walkers, etc.).

---

## Citation

If you reference this dataset, analysis, or code in your own work, please cite the published paper:

```text
Barać, N. and Stanković, S. (2026). "Analysis of pedestrian speeds at signalized crosswalks." Tehnika, 81(3), pp. 291-297.
