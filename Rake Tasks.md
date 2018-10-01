Once you have completed instructions found in [[Installer Setup]], you can then [use the Rakefile](#using-the-rakefile) contained at the top level of this repository ([Rakefile](https://github.com/NREL/OpenStudio-BuildStock/blob/master/Rakefile)). First you will run a rake task for [copying measures and resource files](#copy-residential-files) from the [OpenStudio-BEopt](https://github.com/NREL/OpenStudio-BEopt) repository into the top-level``resources/measures`` folder. Then you will run rake task(s) for [performing integrity checks on project inputs](#integrity-checks).

### Using the Rakefile

Run ```bundle exec rake -T``` to see the list of possible rake tasks. The ```-T``` is replaced with the chosen task.

[[/images/bundle_exec_rake_T.png]]

### Copying Residential Files

To copy a set of residential measures and resource files to this repository's ``resources/measures`` folder, run ```bundle exec rake download_and_copy_beopt_files```. You will be prompted to supply the branch name containing the set of residential measures of interest.

[[/images/bundle_exec_rake_download_and_copy_beopt_files.png]]

If you get any SSL or otherwise -related errors preventing your branch download, use an Internet browser to manually download the desired branch zip file (https://codeload.github&#46;com/NREL/OpenStudio-BEopt/zip/<BRANCH_NAME>). Move the downloaded zip file into the top level of this repository. Then run ```bundle exec rake copy_beopt_files```. You will not be prompted to supply a branch name.

Be sure to delete the zip file once all files have been extracted and copied.

### Integrity Checks

Run ```bundle exec rake integrity_check_resstock_<PROJECT_NAME>```, where ```<PROJECT_NAME>``` matches the project you are working with. If no rake task exists for the project you are working with, extend the list of integrity check rake tasks to accommodate your project by copying-pasting and renaming, e.g., [the integrity_check_resstock_national rake task](https://github.com/NREL/OpenStudio-BuildStock/blob/master/Rakefile#L235-L239)). An example for running a project's integrity checks is given below:

[[/images/bundle_exec_rake_integrity_check_resstock_national.png]]

If the integrity check for a given project fails, you will need to update either your tsv files and/or the ```resources/options_lookup.tsv``` file. See [[Options Lookup]] for information about the ```options_lookup.tsv``` file.