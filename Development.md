This wiki describes the process for developing residential measures on a branch of the [OpenStudio-BEopt](https://github.com/NREL/OpenStudio-BEopt) repository, and subsequently pulling them into the ResStock workflow for building and testing residential building models.

At this point in the wiki, it is assumed that you have checked out a new branch that is up-to-date with the **master branch** of the [OpenStudio-BuildStock](https://github.com/NREL/OpenStudio-BuildStock) repository. Optionally, you may have created a new PAT project folder (i.e., copied an existing project folder) and modified the set of tsv files in its ```housing_characteristics``` folder.

Follow these instructions:
* [[Installer Setup]]
* [[Rake Tasks]]
* [[Options Lookup]]
* [[Updating Projects]]
* [[Debugging]]

If your changes are intended to be merged into the master branch of the [OpenStudio-BuildStock](https://github.com/NREL/OpenStudio-BuildStock) repository, a pull request review is required.