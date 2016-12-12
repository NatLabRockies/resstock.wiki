Methodology
===========

The ResStock methodology generally involves the following steps:
 
[1. Housing Stock Characterization](#1-housing-stock-characterization)  
[2. Statistical Sampling](#2-statistical-sampling)  
[3. Baseline Building Simulations](#3-baseline-building-simulations)  
[4. Validation/Calibration](#4-validation)  
[5. Efficiency Upgrade Simulations](#5-efficiency-upgrade-simulations)  
[6. FUTURE: Visualizations and Reports](#6-future-visualizations-and-reports)  

## 1. Housing Stock Characterization
 
Multiple data sources for building characteristics (e.g., [EIA RECS](http://www.eia.gov/consumption/residential/), [RBSA](http://neea.org/resource-center/regional-data-resources/residential-building-stock-assessment), [NAHB](http://www.homeinnovation.com/trends_and_reports/data/new_construction), [ACS](https://www.census.gov/programs-surveys/acs/)) have been combined into conditional probability distributions for, e.g., location, vintage, equipment types and efficiency levels, envelope insulation levels, etc.
 
For example, there may be probability distributions of wall insulation R-values that are specific to each location/vintage of home.
 
Conditional probability distribution files can be found for conditional probability distributions for [National](https://github.com/NREL/OpenStudio-ResStock/tree/master/resources/inputs/national) and [Pacific Northwest](https://github.com/NREL/OpenStudio-ResStock/tree/master/resources/inputs/pnw) analyses.
 
## 2. Statistical Sampling

A sampling technique is applied to the conditional probability distributions to generate thousands (up to hundreds of thousands) of OpenStudio building models via [OpenStudio measures](http://nrel.github.io/OpenStudio-user-documentation/getting_started/about_measures/). These building models are used to represent the existing housing stock.
 
## 3. Baseline Building Simulations
 
OpenStudio models are run through DOE's flagship [EnergyPlus simulation engine](http://energyplus.net) via [Amazon cloud](https://aws.amazon.com) or other computing resources. Sub-hourly EnergyPlus simulations are used that describe all components of the building (space heating/cooling, water heating, lighting, appliances, plug loads, etc.).
 
## 4. Validation/Calibration
 
Modeled energy results for the baseline building simulations are compared to established data sources of residential building consumption. Investigation of discrepancies can lead to further refinement of housing characteristic inputs, improvements to EnergyPlus technology models, bug fixes, and/or model calibration.
  
## 5. Efficiency Upgrade Simulations
 
Upgrade measures or packages can be applied to subsets of the housing stock (e.g., add insulation to only those homes with empty cavity walls or install ductless heat pumps only to those homes with electric baseboard heating) based on OpenStudio measures and user-specified logic.
 
## 6. FUTURE: Visualizations and Reports
 
A number of tabular reports, output visualizations (e.g., geographic maps, heat maps, supply curves), or other calculations (e.g., economic potential) can be obtained.