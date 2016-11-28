Getting Started
===============

 * [Setup](#setup)
 * [Running Simulations](#running-simulations)
 * [Defining Efficiency Upgrades](#defining-efficiency-upgrades)
 * [Viewing/Downloading Results](#viewingdownloading-results)

## Setup

TODO

## Running Simulations

Simply execute:

* National analysis: `bundle exec ruby cli.rb -p projects/resstock_national.xlsx -t aws -c`
* Pacific Northwest analysis: `bundle exec ruby cli.rb -p projects/resstock_pnw.xlsx -t aws -c`

The commands above will use Amazon cloud computing and download the results in a CSV file. See `bundle exec ruby cli.rb -h` for other uses.

The spreadsheets for [National](https://github.com/NREL/OpenStudio-ResStock/blob/master/projects/resstock_national.xlsx) or [Pacific Northwest](https://github.com/NREL/OpenStudio-ResStock/blob/master/projects/resstock_pnw.xlsx) analyses define the upgrade measures and/or packages to be applied.

## Defining Efficiency Upgrades

TODO

## Viewing/Downloading Results

TODO