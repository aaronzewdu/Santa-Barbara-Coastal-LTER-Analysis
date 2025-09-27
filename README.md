# Time-Series Analysis of Beach Wrack Cover and Biomass

## Overview

This project analyzes temporal patterns of beach wrack accumulation along the Santa Barbara coastline using advanced time series analysis techniques. Beach wrack, consisting primarily of detached marine algae and seagrasses, plays a crucial ecological role in coastal ecosystems by transferring nutrients between marine and terrestrial environments.

## Background

The study contributes to the Santa Barbara Coastal Long Term Ecological Research (LTER) program's broader objective of understanding material transport processes in kelp forest ecosystems. Giant kelp (*Macrocystis pyrifera*) forests dominate the shallow rocky reefs of the Santa Barbara Channel and are influenced by both physical and oceanic processes due to their proximity to shore.

## Dataset

**Source**: Santa Barbara Coastal LTER program, funded by the National Science Foundation  
**Temporal Coverage**: 2008 to present  
**Sample Size**: ~64,000 observations across multiple sites  
**Collection Method**: Monthly shore-normal transects at multiple sites along the Santa Barbara Channel  

### Variables Included:
- **Temporal**: Year and month
- **Spatial**: Site codes and transect identifiers
- **Physical**: Beach characteristics (high tide series distance, water table outcrop)
- **Biological**: Wrack measurements (cover percentage, volume, biomass)
- **Taxonomic**: Genus, species, and functional group classifications

### Study Sites:
- **ABB**: Arroyo Burro
- **AQB**: Arroyo Quemado
- **CCB**: Carpinteria City Beach
- **CSB**: Carpinteria State Beach
- **EBCH**: East Santa Barbara City Beach
- **EUCB**: East Campus
- **IVWB**: Isla Vista
- **SCLB**: Santa Claus Lane

## Methodology

### 1. SARIMA Modeling
**Model**: Seasonal Autoregressive Integrated Moving Average (SARIMA)  
**Notation**: SARIMA(p,d,q)×(P,D,Q)s

**Parameters**:
- p: Non-seasonal autoregressive (AR) order
- d: Non-seasonal differencing order
- q: Non-seasonal moving average (MA) order
- P: Seasonal AR order
- D: Seasonal differencing order
- Q: Seasonal MA order
- s: Seasonality period (12 for monthly data)

**Best Model**: SARIMA(1,0,0)(1,1,1)[12] for Arroyo Quemado site

### 2. Seasonal Decomposition
**Model**: Additive decomposition Y(t) = T(t) + S(t) + R(t)
- **Y(t)**: Observed value at time t
- **T(t)**: Trend component
- **S(t)**: Seasonal component
- **R(t)**: Residual component

## Key Findings

### Seasonal Patterns
- **Strong seasonal cycles**: Wrack cover peaks in summer (June-August) and reaches minimum levels in winter
- **Consistent timing**: All sites show similar seasonal timing despite varying amplitudes
- **Site-specific variations**: Different beaches show unique seasonal amplitudes, likely due to local factors

### Site Comparisons
- **Arroyo Quemado (AQB)**: Consistently higher wrack values
- **Variable correlations**: Cover-biomass correlations range from -0.73 to 0.52 across sites
- **Local factors**: Beach topography and proximity to kelp forests influence accumulation patterns

### Forecasting
- **24-month predictions**: Model successfully forecasts continued seasonal patterns
- **Prediction intervals**: Widen with time but maintain seasonal structure
- **Ecological stability**: Patterns suggest stable kelp forest dynamics under current conditions

## Technical Requirements

### R Packages
```r
library(tidyverse)    # Data manipulation and visualization
library(lubridate)    # Date handling
library(forecast)     # Time series forecasting
library(tseries)      # Time series analysis
library(ggplot2)      # Advanced plotting
library(gridExtra)    # Plot arrangements
library(zoo)          # Time series objects
library(knitr)        # Report generation
```

### System Requirements
- R version 3.6.0 or higher
- Minimum 4GB RAM recommended
- Storage: ~100MB for data and outputs

## File Structure

```
project/
├── Time-Series-Analysis--Wrack-.pdf    # Main analysis report
├── project_data.csv                    # Raw wrack data
├── README.md                           # This file
└── analysis_code.R                     # Complete R analysis script
```

## Usage

### 1. Data Preparation
```r
# Load and format data
wrack_data <- read.csv("project_data.csv")
wrack_data <- wrack_data %>%
  mutate(date = as.Date(paste(YEAR, MONTH, "15", sep = "-"), 
                        format = "%Y-%m-%d"))
```

### 2. Exploratory Analysis
```r
# Aggregate by site and month
monthly_data <- wrack_data %>%
  group_by(YEAR, MONTH, SITE) %>%
  summarize(mean_cover = mean(COVER, na.rm = TRUE))
```

### 3. SARIMA Modeling
```r
# Fit SARIMA model
best_model <- Arima(ts_cover, 
                    order = c(1,0,0), 
                    seasonal = c(1,1,1))
```

### 4. Forecasting
```r
# Generate 24-month forecast
forecast_values <- forecast(best_model, h = 24)
```

## Key Results Summary

| Metric | Finding |
|--------|---------|
| **Seasonal Pattern** | Summer peaks (June-August), winter lows |
| **Best SARIMA Model** | SARIMA(1,0,0)(1,1,1)[12] |
| **Model Fit** | AIC: -232.09, BIC: -222.22 |
| **Stationarity** | Confirmed (p < 0.05) |
| **Forecast Horizon** | 24 months with confidence intervals |

## Applications

### Scientific Research
- Understanding coastal ecosystem dynamics
- Kelp forest material transport processes
- Climate change impact assessment

### Coastal Management
- Predicting seasonal wrack accumulation
- Beach maintenance planning
- Nutrient cycling monitoring

### Environmental Monitoring
- Long-term ecosystem health assessment
- Species habitat availability
- Marine-terrestrial connectivity

## Future Research Directions

1. **Climate Change Impacts**: Investigate how changing oceanographic conditions might alter seasonal wrack deposition patterns

2. **Cross-Correlation Analysis**: Explore relationships between wrack accumulation and environmental factors (wave height, temperature, upwelling events)

3. **Multi-Site Modeling**: Develop unified models incorporating spatial dependencies between sites

4. **Machine Learning**: Apply modern ML techniques for improved pattern recognition and forecasting

## Data Access

The dataset is available through the Santa Barbara Coastal LTER data portal:
- **DOI**: https://pasta.lternet.edu/package/metadata/eml/knb-lter-sbc/40/11
- **License**: Creative Commons (appropriate attribution required)
- **Update Frequency**: Monthly

## Citation

If you use this analysis or data, please cite:

```
Zewdu, A. (2024). Time-Series Analysis of Beach Wrack Cover and Biomass 
at Santa Barbara Coastal LTER. Santa Barbara Coastal LTER Program.

Santa Barbara Coastal LTER, & Jenifer E Dugan. (2018). SBC LTER: Beach: 
Time-series of beach wrack cover and biomass, ongoing since 2008. 
LTER Network Member Node.
```

## Contact

**Author**: Aaron Zewdu  
**Email**: aaronzewdu@ucsb.edu  
**Institution**: University of California, Santa Barbara

## Acknowledgments

- Santa Barbara Coastal LTER program
- National Science Foundation funding
- Field research teams and data collectors
- R community for statistical tools
