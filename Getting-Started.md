Getting Started
===============

 * [Setup](#setup)
 * [Running Simulations](#running-simulations)
 * [Defining Efficiency Upgrades](#defining-efficiency-upgrades)
 * [Viewing/Downloading Results](#viewingdownloading-results)

## Setup

 1. Install [Ruby 2.0](http://www.ruby-lang.org/en/downloads/).
 2. Install the bundler gem from the command line: `gem install bundler`
 3. Clone the OpenStudio-ResStock repository:
  * Install [Git](https://git-scm.com/downloads) and run `git clone https://github.com/NREL/OpenStudio-ResStock.git`, or
  * Download and unzip the [latest ResStock zip file](https://github.com/NREL/OpenStudio-ResStock/archive/master.zip)
 4. Create an [Amazon Web Services (AWS) account](http://aws.amazon.com/) for running simulations on Amazon elastic cloud compute (EC2) resources.
  * TODO: Put AWS account info in file or export environment variables

## Running Simulations

Project files are already setup for running ResStock simulations. Simply execute:

* National analysis: `bundle exec ruby cli.rb -p projects/resstock_national.xlsx -t aws -c`
* Pacific Northwest analysis: `bundle exec ruby cli.rb -p projects/resstock_pnw.xlsx -t aws -c`

The commands above will use Amazon cloud computing and download the results in a CSV file. See `bundle exec ruby cli.rb -h` for other uses.

Upon issuing this command, ResStock will:
 1. **Spin up the Amazon instances.** The number/type of instances can be defined in the Setup tab of, e.g., [projects/resstock_national.xlsx](https://github.com/NREL/OpenStudio-ResStock/blob/master/projects/resstock_national.xlsx). This step can take 5 minutes or so.
 2. **Upload a zip file to Amazon.** The zip file includes the necessary OpenStudio measures, weather files, housing characteristics data, etc. This step will vary based on your upload speed. The zip file being uploaded is found in the .temp directory.
 3. **Initiate the running of simulations.**
 4. **Provide a link.** The link will be something like http://ec2-XX-XX-XX-X.compute-1.amazonaws.com. You can go to the link in your browser and get real-time progress on the simulation process via the OpenStudio Cloud Management Console. This console shows the status of the project, the number of simulations that have completed (or failed), and output results for each simulations.
 5. **Save certain files to the ResStock directory.** These files (e.g., ec2_server_key.pem, ec2_worker_key.pem, etc.) allow subsequent ResStock simulations to be run without having to spin up new Amazon instances if the previous instances have not been terminated.
 6. **Declare success!**

NOTE: After running simulations, always check the EC2 console dashboard to ensure that all instances have been terminated as expected.

## Defining Efficiency Upgrades

TODO

## Viewing/Downloading Results

TODO