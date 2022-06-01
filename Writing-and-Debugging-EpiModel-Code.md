This page details one suggested strategy for interactively writing and/or debugging EpiModel code. In practice, it is often helpful to write new EpiModel while inside an EpiModel function, so you can view and test the data structures interactively. R's debugging tools facilitate this, and Rstudio's debugging browsers make this even easier. 

### Reloading Updated EpiModel Code
In our typical approach, we have our EpiModel extension software repository (EpiModelHIV or EpiModelCOVID) and we have a project repository. When writing code, it is helpful to have two Rstudio windows open, with a Rstudio project for each window (this is your `XXX.Rproj` file in the root directory). When making any updates to the software repo, you then have them pulled into the project repo for them to be "seen" by your project repo scripts. There are two ways of doing this:

#### Longer-Term Approach
1. Update the software repo (e.g., add code to a module in EpiModelHIV)
2. Commit those changes to your branch of the software repo on Github
3. Switch over to your project repo
4. Restart Rstudio in the project repo (command-shift-0 on a Mac)
5. Use `renv::update`, which will pull the new version of your software repo
6. Restart Rstudio in the project repo
7. Run your code from the top of the script

#### Shorter-Term Approach
1. Update the software repo (e.g., add code to a module in EpiModelHIV)
2. Switch over to your project repo
3. “Soft reload” the updated version of the software with `pkgload::load_all(local/path/to/EpiModelHIV)`. This `load_all` is a handy function that reloads in place an updated R package, without even the need to restart R. One downside is that the updated version needs to be reloaded in this way if you restart R. 
4. Run the script from the control settings onward. Instead of rerunning your entire script, you only need to rerun the control settings (e.g., `control.net` or `control_msm` again), as this ensures any updated module code gets pulled in to `netsim` simulations. 

The benefits of the shorter-term approach is that it is much quicker and flexible, if you are making lots of minor edits or updates and want to test them interactively. But the downsides are that the version of the R package loaded with `pkg_load` will not carry over if you restart R, or if you switch computers (e.g., from your local computer to the HPC). For that, you will need to use the longer-term approach, which ensures that the specific version of the software gets stored in a way that is accessible to you on other computers or in the future. 

### Writing Code in Debug/Browser Mode in R

