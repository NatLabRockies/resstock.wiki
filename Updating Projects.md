Once you have successfully run the rake tests described in [[Rake Tasks]], you are ready to update your PAT project(s) and run ResStock analyses.

Because copying residential files from the [OpenStudio-BEopt](https://github.com/NREL/OpenStudio-BEopt) may have resulted in discrepancies between top-level measures and project-level measures, you will need to:
* [Check for Updates](#check-for-updates)
* [Refresh Outputs](#refresh-outputs)

Once these two items have been completed, you are ready to start an AWS server and run your project. (See the [documentation](https://resstock.readthedocs.io/en/latest/tutorial/run_project.html) for more information.) Datapoint failures may be dealt with using instructions found in [[Debugging]].

### Check for Updates

You want project-level measures to be up-to-date with top-level measures. To ensure this, click the blue "Check for Updates" button:

[[/images/check_for_updates_button.png]]

Then select any icons that appear in the Update column, as in the following example:

[[/images/check_for_updates_dialogue.png]]

Click "Update Project" after each icon click. Click "OK" when done.

### Refresh Outputs

If you made changes to either the [Building Characteristics Report](https://github.com/NREL/OpenStudio-BuildStock/tree/master/measures/BuildingCharacteristicsReport) or [Simulation Output Report](https://github.com/NREL/OpenStudio-BuildStock/tree/master/measures/SimulationOutputReport) measures, you will need to make updates on the Outputs tab. To do this remove the measure(s) from the project and re-add them, while making sure they occupy the original place in the workflow order. Then navigate to the Outputs tab, select the measure(s) you've re-added, and then choose the outputs to include. Click "OK" when done.

[[/images/refresh_outputs.png]]