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

#### The debug function

Next, to "see inside" the progression module, we can "debug" that specific function. Before running `netsim` again, we run:

```r
debug(progress_covid)
sim <- netsim(est, param, init, control)
```

And now, when the model gets to the progression module, we enter into debug mode. The script for the function pops up:

<img width="437" alt="Screen Shot 2022-06-01 at 3 39 59 PM" src="https://user-images.githubusercontent.com/2521570/171488098-74378b41-f37c-4df3-9bd3-3655ba1f3424.png">

And in the console, we have some navigation controls for debug mode:

<img width="699" alt="Screen Shot 2022-06-01 at 3 40 12 PM" src="https://user-images.githubusercontent.com/2521570/171488327-b924ff21-8592-4ab3-adf5-911972885309.png">

By clicking the `Next` button, we can progress down through the code, line by line, to see how it is being evaluated. 

<img width="337" alt="Screen Shot 2022-06-01 at 3 43 54 PM" src="https://user-images.githubusercontent.com/2521570/171488743-9be5a4d5-78e2-4664-b60e-75dfdb4f6dbc.png">

And notice that as this is happening, the data is defined in the Environment window:

<img width="776" alt="Screen Shot 2022-06-01 at 3 44 02 PM" src="https://user-images.githubusercontent.com/2521570/171488824-eaafe1df-2911-45a7-a0f2-d7139d68d0b1.png">

And you can also examine specific objects in the console too, for example by printing out a vector.

<img width="996" alt="Screen Shot 2022-06-01 at 3 44 13 PM" src="https://user-images.githubusercontent.com/2521570/171488890-af317f4a-6f37-4450-8f23-5cd8ab9ccc99.png">

You can now edit the code in place in the function script window. 

<img width="409" alt="Screen Shot 2022-06-01 at 3 47 43 PM" src="https://user-images.githubusercontent.com/2521570/171489263-14a18fbc-79db-4327-9e74-75ee49f3ba7a.png">

And then continue running the function. Note, when the lines change, the Next function may not continue to work, but you can still execute each subsequent line in the function with Cmd+enter (Mac) or Control+enter (Windows).

When you are ready to exit this view into the function, click the Stop button on the debug mode browser. You can manually stop the debugging of any function with `undebug(function_name)`. 

If you run the model again, it will put you back into debugging that older version of the function. If you want to run the code you have updated, `load_all` the package, run the control settings, then `netsim`. 

#### The browser Function
