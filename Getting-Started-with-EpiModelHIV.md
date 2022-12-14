This tutorial describes the general steps to getting started with new applied HIV modeling project. These are projects that use EpiModelHIV. 

### Project Repository 
Our modeling projects always involve two repositories: a *project repo* and a *software repo*. The software repository for all HIV modeling projects will be [EpiModelHIV-p](https://github.com/EpiModel/EpiModelHIV-p). This repo is organized with a main branch that contains all the current base model code, and many [other branches](https://github.com/EpiModel/EpiModelHIV-p/branches) that contain code for applied projects. Note that the `-p` in the project name refers to the fact that this is a private repository; we keep the repository private prior to publication of scientific products that use this software tool. Even though the repo name is `EpiModelHIV-p`, the name of the R package will be just `EpiModelHIV`. 

The project repo contains all the R and other scripts for your project; many of these scripts will call EpiModelHIV in the software repo. An example of a project repo can be found [here](https://github.com/EpiModel/SexualDistancing).

Your first step in creating new applied HIV modeling project will be to create a project repo and test out running EpiModelHIV with it. Follow these steps:

1. Create a new project repo based on the [EpiModelHIV-Template](https://github.com/EpiModel/EpiModelHIV-Template). Click the "Use this template" button, select "Create a new repository". When making a new repo name, use something simple and descriptive. Good examples are `SexualDistancing` or `MoodHIV`. Make sure to select "EpiModel" as the owner (this will get the repo in our organization list), add a description for the project (one brief line what it is), and select the Private option. 
2. Clone this repo by clicking on the green Code button, and select "Open in Github Desktop". Make sure to clone the repository in a location on your computer that is not auto-synced (e.g., don't clone in a Dropbox or OneDrive folder location).
3. Go to this folder on your computer. Find the `EpiModelHIV-Template.Rproj` file, and rename this file to match the name of your repository itself (e.g., `SexualDistancing.Rproj`). Double click this `.Rproj` file, and a new Rstudio project will be launched. 
4. Install all the needed packages for the project using the `renv` package manager. This first requires installing `renv` itself if you have never used `renv` (i.e., call `install.packages("renv")`). Next, run `renv::init()` in the console window, and select the first option: "Restore the project from lockfile". Hopefully this will all install correctly on your computer. Three common reasons why this set of packages will not install are: 

    * Your version of R does not match the major version of R defined by `renv`; in general, make sure your version of R matches what you see [here](https://github.com/EpiModel/EpiModelHIV-Template/blob/main/renv.lock#L1-L10). 
    * You do not have the necessary compilation tools installed. For example, for Windows it is necessary to install the correct version of Rtools that corresponds to your version of R (see details [here](https://github.com/EpiModel/EpiModeling/wiki/Assorted-Tips-and-Tricks-for-Windows-Users#rtools-and-r-package-compilation)). For Macs, you need to install Xcode and GNU Fortran as detailed [here](https://mac.r-project.org/tools/).
    * You do not yet have access to the ARTnetData package; if this is the case you will likely see an error messsage about ARTnet or ARTnetData, with a general message `The requested URL returned error: 401`. This means you have not yet followed the instructions [here](https://github.com/EpiModel/ARTnet#data-use-agreement); do that before proceeding. 
    * With those two issues resolved, try rerunning `renv::init()`. Once all of the packages are installed correctly, restart Rstudio (Session menu --> Restart R). `renv` should provide a message that `The project is already synchronized with the lockfile`.

5. Test out running EpiModelHIV by running R scripts 01, 02, 03, and 04a in the R folder of your project repo. This will estimate the network models (`netest`), diagnose them (`netdx`), and then run a basic HIV transmission model (`netsim`). Note at the bottom of the 04a file, it provides an example of how to run EpiModelHIV in debug/browser mode; don't run that step quite yet.

Congrats, your project repository is now set up! Keep your Rstudio window with the project repo open for now.

### Software Repository
Here we will clone the EpiModelHIV-p repository needed to test and edit your model. 

1. Clone EpiModelHIV-p. Go to the software repository [here](https://github.com/EpiModel/EpiModelHIV-p), click Code and Open with Github Desktop. Save this in a similar location but a different subfolder than your project repo (e.g., all your github repositories might go in a home directory called `git`). 
2. Find this cloned repository locally, and open the `.Rproj` file to open up the new EpiModelHIV project. Now you should have two parallel Rstudio windows, one with EpiModelHIV and one with your project repo. This is how you should plan to work on your code, with these two projects open in parallel. 
3. We won't use `renv` in your software repo (only in your project repo). The default libraries for running EpiModelHIV in its own project will follow your system libraries as defined in `.libPaths()`. To make sure you have all the latest R packages needed to EpiModelHIV outside of `renv`, we recommend you use the `pak` package to quickly set this up. First `install.packages("pak")` and then call `pak::pak()` inside your software repo console. This will ask you to install all the necessary versions of the packages. You can test this out by running (Build --> Install Packages).
4. Continue your testing, by going back to the 04a file in your **project repo** and run the [lines at the bottom](https://github.com/EpiModel/test7890/blob/main/R/04a-test_netsim.R#L76-L90) that load the local version of EpiModelHIV (where you just cloned it) and run the model in debug/browser mode. This uses the `pkgload::load_all` function to "soft load" EpiModelHIV where you have it install locally; note you will need to update the file path in that line. Further details about working with R in debug mode are provided [here](https://github.com/EpiModel/EpiModeling/wiki/Writing-and-Debugging-EpiModel-Code). This approach will be the general way to internally develop and test your model: working with the scripts in your project repo and the software functions in the software repo, side by side. 

Ok, your software repository is now all set up!

### Creating a New Branch
Before you make any edits to EpiModelHIV, you will need to make a new branch. A branch is a version of the software that will be unique to your project. There are several ways to do this, but it is easiest with Github Desktop.

1. In Github Desktop, in the middle dropdown menu you will see a listing of the current branches. Click "New Branch", and then create one with the same title as your repo (e.g., if you named your project repo `SexualDistancing`, then name your new branch `SexualDistancing`); this name matching is not required but it's a helpful naming convention to keep your project and EpiModelHIV branch straight. 
2. Push this new branch up to Github by clicking the publish. Note your branch will not include any additional changes from the main branch at this point. 
3. Go back over to your project repo in Rstudio and link your `renv.lock` file with your new branch of EpiModelHIV. You can do this with: `remotes::install_github("EpiModel/EpiModelHIV-p@BranchName", force = TRUE)`, where `BranchName` is your actual branch name.
4. Save this updated version of EpiModelHIV in `renv` with `renv::snapshot`. This will ask you whether you want to update EpiModelHIV, with a message like this:

```r
# GitHub =============================
- EpiModelHIV   [ref: main -> BranchName]
```
Note, you can feel free to update the other packages `renv` may ask you to update as well. No harm in using all the latest package versions. 

Now you have your project and software repos set up, have them linked together locally with `pkgload` and remotely through `renv`. 

### Software Development Exercise
In this exercise, you will add a small update to the aging module in EpiModelHIV, test it locally, and push it to Github. Each module does different processes in the broader HIV model, and the aging module unsurprisingly handles the aging process of nodes. In this exercise, we will add a new summary statistic that calculates the mean age of all nodes and stores it in the correct place. 

1. Open the `R/mod.aging.R` file in your software repo. Note the existing structure of the function: getting current attributes and parameters from dat, processes related to aging, then setting the updated data back on dat. 
2. Add a new summary stat line that calculates mean of the age vector with:

```r
dat <- set_epi(dat, "meanAge", at, mean(age))
```
3. Save the R file in your software repo.
4. Go back to your project repo, and follow the general approach at the bottom of the 04a script: 

    * Source in the updated version of EpiModelHIV locally with `pkgload`, which updates all of the functions in EpiModelHIV for your project.
    * Rerun the control settings (the `control_msm` function), which pulls in the updated version of your functions for use in `netsim`.
    * Run netsim
    * Examine your new addition to EpiModelHIV: `plot(sim, y = "meanAge")`.


### Pull Request on Github

### Ongoing Development Tasks

