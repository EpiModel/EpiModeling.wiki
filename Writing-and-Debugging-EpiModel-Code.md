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
It is helpful to walk through this approach to writing code with a specific example. Let's say we are working on a EpiModelCOVID project and we want to update the disease progression module, which is currently within a function called `progress_covid`. Here is a listing of our control settings that show all the modules and associated functions:

```r
pkgload::load_all("~/git/EpiModelCOVID")
control <- control.net(nsteps = 100,
                       nsims = 1,
                       ncores = 1,
                       initialize.FUN = init_covid_corporate,
                       aging.FUN = aging_covid,
                       departures.FUN = deaths_covid_corporate,
                       arrivals.FUN = arrival_covid_corporate,
                       resim_nets.FUN = resim_nets_covid_corporate,
                       infection.FUN = infect_covid_corporate,
                       recovery.FUN = progress_covid,
                       dx.FUN = dx_covid,
                       vax.FUN = vax_covid,
                       prevalence.FUN = prevalence_covid_corporate,
                       module.order = c("aging.FUN",
                                        "departures.FUN",
                                        "arrivals.FUN",
                                        "resim_nets.FUN",
                                        "infection.FUN",
                                        "recovery.FUN",
                                        "dx.FUN",
                                        "vax.FUN",
                                        "prevalence.FUN"),
                       resimulate.network = TRUE,
                       tergmLite = TRUE)
sim <- netsim(est, param, init, control)
```

Here you can see my local location of the `EpiModelCOVID` package, referenced in that `load_all` function call. We will use a locally loaded version of the package using `load_all` because it will be updated a bit in our coding. To start, we run this model as is, and it runs without error out to 100 time steps, as requested and expected.

Next, to "see inside" the progression module, we can "debug" that specific function. Before running `netsim` again, we run:

```r
debug(progress_covid)
sim <- netsim(est, param, init, control)
```