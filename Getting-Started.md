Getting Started
===============

 * [Setup](#setup)
 * [Running Simulations](#running-simulations)
 * [Defining Efficiency Upgrade Scenarios](#defining-efficiency-upgrades-scenarios)
 * [Viewing/Downloading Results](#viewingdownloading-results)

## Setup

 1. Install [Ruby 2.0](http://www.ruby-lang.org/en/downloads/).
 2. Install the bundler gem from the command line: `gem install bundler`
 3. Clone the OpenStudio-ResStock repository:
  * Install [Git](https://git-scm.com/downloads) and run `git clone https://github.com/NREL/OpenStudio-ResStock.git`, or
  * Download and unzip the [latest ResStock zip file](https://github.com/NREL/OpenStudio-ResStock/archive/master.zip)
 4. Create an [Amazon Web Services (AWS) account](http://aws.amazon.com/) for running simulations on Amazon cloud resources.
  * TODO: Put AWS account info in file or export environment variables

## Running Simulations

Project files are already setup for running ResStock simulations. Simply execute:

* National analysis: `bundle exec ruby cli.rb -p projects/resstock_national.xlsx -t aws -c`
* Pacific Northwest analysis: `bundle exec ruby cli.rb -p projects/resstock_pnw.xlsx -t aws -c`

The commands above will use Amazon cloud computing and attempt to download the CSV results. See `bundle exec ruby cli.rb -h` for other uses.

Upon issuing this command, ResStock will:
 1. **Spin up the Amazon instances.** The number/type of instances can be defined in the Setup tab of, e.g., [projects/resstock_national.xlsx](https://github.com/NREL/OpenStudio-ResStock/blob/master/projects/resstock_national.xlsx). This step can take 5 minutes or so.
 2. **Upload a zip file to Amazon.** The zip file includes the necessary OpenStudio measures, weather files, housing characteristics data, etc. This step will vary based on your upload speed. The zip file being uploaded is found in the .temp directory.
 3. **Initiate the running of simulations.**
 4. **Save Amazon key-pair files.** These files (e.g., ec2_server_key.pem and ec2_worker_key.pem in the ResStock directory) allow subsequent ResStock simulations to be run without having to spin up new Amazon instances if the previous instances have not been terminated, saving time.
 5. **Provide a URL to view progress.** The URL will be something like ht<span>tp://ec2-XX-XX-XX-X.compute-1.amazonaws.com. The URL can also be obtained by getting the Public DNS of the OpenStudio-Server Amazon instance from the [AWS Management Console](https://aws.amazon.com/console/). Opening the URL in your browser provides real-time progress on the simulation process via the OpenStudio Cloud Management Console.

NOTE: After running simulations, always check the [AWS Management Console](https://aws.amazon.com/console/) to ensure that all instances have been terminated as expected.

## Viewing/Downloading Results

If the `-c` argument was used to run the simulations, ResStock will automatically attempt to download the CSV results file to the [analysis_results](https://github.com/NREL/OpenStudio-ResStock/tree/master/analysis_results) directory upon completion. If you need to manually download the file instead, browse to the OpenStudio Cloud Management Console, click 'View Analysis' for the analysis of interest, and then choose 'CSV (Results)' under the 'Downloads' section.

The CSV results file will include one row for every simulation that was run -- i.e., existing house simulations and/or any upgrade measures or packages. You may find it convenient to sort the CSV file by Building ID and upgrade measures/packages.

The image below shows 1 or more rows (simulations) for each existing building in the CSV file. Rows with the same Building ID are associated with the same existing building.

![CSV results 1](images/results_csv1.png "CSV results disaggregated by existing buildings")

If all of the Measure/Package upgrades for a given row are 0, then this is the existing building simulation. If any upgrade is 1, this is the upgrade simulation for that existing building. A missing row (e.g., R13 Wall Insulation upgrade for Building 1) implies that the upgrade was not applicable.

For each row, all housing characteristics (a subset shown in blue below) and simulation results (a subset shown in red below) are available. Simulation results include end use outputs, HVAC capacities, hours loads not met, etc.

![CSV results 2](images/results_csv2.png "CSV results disaggregated by columns")

Savings for each building can be quickly calculated by subtracting the upgrade measure/package simulation results from the existing building simulation results. In addition results can be quickly sliced by housing characteristics parameter (e.g., house size) if of interest.

## Defining Efficiency Upgrades Scenarios

Efficiency upgrade scenarios can be quickly defined by the user. Upgrade scenarios are defined in the Variables worksheet in the [project file](https://github.com/NREL/OpenStudio-ResStock/blob/master/projects/) being run.

TODO
