## Contents
1. [Description](#description)
2. [Get the workflow](#get-the-workflow)
   * Clone the repository
   * Check out source components (manage_external) 
3. [Build the programs](#build-the-programs)
4. Setup the workflow
   * Real-time workflow
   * Retrospective (or research) runs
5. Run FV3CAM forecast
   * Default run (without DA)
   * Runs with CCPP physical implementations
   * DA specific issues
6. Post-processing
7. Verification


## Description

This is the application for regional FV3 forecast and preprocessing as well as post-process at convection-allowing scale.

## Get the workflow

To retrieve the repository from GitHub, following these steps (let current working directory be `BASEDIR`):
1. Clone the **regional_workflow** repository  
  `$> git clone https://${GITHUBUSER}@github.com/NOAA-EMC/regional_workflow`  
 or if you have forked the repository on Github (see [[for developers]])  
  `$> git clone https://${GITHUBUSER}@github.com/GITHUBUSER/regional_workflow`  
  Here, `${GITHUBUSER}` is your user name on Github.
2. Clone the authoritative repositories (currently hosted in VLab). A script named _checkout.sh_ will perform these cloning operations.
  `$> cd sorc`  
  `$> checkout.sh`

## Build the programs

On any supported platform (i.e. **Jet**/**Theia**/**WCOSS-Phase3**/**Cheyenne**/**Odin**/**Stampede**), run this command to build all programs

  `$> cd sorc`  
  `$> build_all.sh`

After the programs are built successfully, users can run the script `install_all.sh` to install the programs to the `exec` subdirectory as
 
  `$> install_all.sh`

and then link the static files to prepare for later FV3 runs.

  `$> link_fix.sh`

