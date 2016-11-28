OpenStudio-ResStock Documentation
=================================

ResStock, built on the [OpenStudio platform](http://openstudio.net), is a project geared at modeling the residential building stock for, e.g., national, regional, or local analysis. 

ResStock is unique in the high level of granularity used to represent the diversity of housing stock characteristics and climates across the contiguous United States. ResStock brings together the use of large public and private data sets, statistical sampling, detailed sub-hourly building energy simulations, and high-performance computing resources.

## Getting Started
This ResStock repository includes project files that are used to run simulations for, e.g., the entire national housing stock and evaluate example efficiency upgrades. Currently the execution of these projects requires command line access.

See the [Getting Started](Getting Started) section for more information on:
 * [Setup](Getting Started#Setup)
 * [Running Simulations](Getting Started#Running Simulations)
 * [Defining Efficiency Upgrades](Getting Started#Defining Efficiency Upgrades)
 * [Viewing/Downloading Results](Getting Started#Viewing/Downloading Results)

## Methodology

The ResStock methodology generally involves the following steps:
 1. [Housing Stock Characterization](Methodology#Housing Stock Characterization) - Hierarchical structure of conditional probability tables that define more than 100 components of a building, as synthesized from multiple data sources.
 2. [Statistical Sampling](Methodology#Statistical Sampling) - Sampling technique that constructs homes, representative of the residential building stock, from the building components' probability tables.
 3. [Baseline Building Simulations](Methodology#Baseline Building Simulations) - Detailed sub-hourly annual EnergyPlus building energy simulations run on cloud computing.
 4. [Validation](Methodology#Validation) - Comparison of modeled energy to established data sources of residential building consumption.
 5. [Efficiency Upgrade Simulations](Methodology#Efficiency Upgrade Simulations) - Efficiency upgrades, defined for the appropriate subset of the housing stock.
 6. [Technical and Economic Potential Calculations](Methodology#Technical and Economic Potential Calculations) - Calculations of technical potential (i.e., aggregate annual savings in all homes to which an upgrade applies) and economic potential (i.e., aggregate annual savings in the subset of homes that pass a cost-effectiveness threshold).

Please see the [Methodology](Methodology) section for more information on these areas.

## Development

ResStock currently makes use of [OpenStudio Analysis Spreadsheets](https://github.com/NREL/openstudio-analysis-spreadsheet), which allow large-scale cloud analyses using OpenStudio measures. The project is structured in a flexible manner to allow extension or modification of, e.g., housing characteristics, building models, or output results.

Please see the [Development](Development) section for more information.