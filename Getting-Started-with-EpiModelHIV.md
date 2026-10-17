Who this is for: new lab members starting an applied HIV modeling project. Before you start: [[Setting Up Your Computer|Setting-Up-Your-Computer]], and read [[Applied Modeling Project Structure|Applied-Modeling-Project-Structure]] for the big picture.

This tutorial sets up a new applied HIV modeling project. By the end you will have a project repository created from our template, its R packages installed, network models estimated and a first simulation run on your computer, your own branch of EpiModelHIV, and a first small change to the model running locally. Plan on about an hour the first time, mostly for setting up access and installing packages.

## Before you start

You need:

- R and RStudio, set up as in [[Setting Up Your Computer|Setting-Up-Your-Computer]]. Use the R version listed at the top of the Template's `renv.lock` file (same major and minor version).
- Tools for compiling R packages, since some packages are built from source during setup: [Rtools](https://cran.r-project.org/bin/windows/Rtools/) on Windows (see [[Tips for Windows Users|Assorted-Tips-and-Tricks-for-Windows-Users#rtools-and-r-package-compilation]]), or the Xcode command line tools and GNU Fortran on macOS ([instructions](https://mac.r-project.org/tools/)).
- Membership in the [EpiModel GitHub organization](https://github.com/EpiModel). Ask Sam to add you.
- Access to the private `ARTnetData` package (see [[ARTnetData|Home#artnetdata]]).
- A GitHub personal access token (PAT), which R uses to install our private packages (see [[Setting Up Your Computer|Setting-Up-Your-Computer#github-account-and-personal-access-token]]); section 2 shows where to put it for the project.
- [GitHub Desktop](https://desktop.github.com) or command-line `git`.
- An RSPH HPC account, but only for the later HPC steps (see [[Registering for and Logging in to the HPC|Registering-for-and-logging-in-to-HPC]]).

## How an applied project is organized

Every applied project uses two repositories, kept side by side on your computer:

- The **project repo**, created from [EpiModelHIV-Template](https://github.com/EpiModel/EpiModelHIV-Template). It holds the scripts, parameter files, scenario definitions, and results for your research question. It is what another researcher would clone to reproduce your paper.
- The **software repo**, [EpiModelHIV-p](https://github.com/EpiModel/EpiModelHIV-p), which contains the R package `EpiModelHIV` (the `-p` means the repository stays private until publication). Its default branch holds the current version of the base model: `v3.3.x` as of October 2026. Each applied project gets its own branch, created from the default branch and named after the project repo. The old `main` branch is no longer used.

[[Applied Modeling Project Structure|Applied-Modeling-Project-Structure]] describes the folders of the project repo and how work moves between your computer, GitHub, and the HPC.

## 1. Create the project repo

1. On the [EpiModelHIV-Template](https://github.com/EpiModel/EpiModelHIV-Template) page, click **Use this template**, then **Create a new repository**. Set the owner to **EpiModel**, use a short descriptive name (for example `DoxyPEP-Guidelines`), add a one-line description, and select **Private**.
2. Clone the new repo into a folder that is not synced by Dropbox, OneDrive, or iCloud, for example `~/git/`. In GitHub Desktop, use **Code > Open with GitHub Desktop**. Note the branch name shown in GitHub Desktop: a repo created from the template keeps the template's branch name (for example `v3.3.x`).
3. Optionally rename `EpiModelHIV-Template.Rproj` to match your repo (for example `DoxyPEP-Guidelines.Rproj`). Double-click the `.Rproj` file to open the project in RStudio.

## 2. Personalize the project

1. Create the project's `.Renviron` file. In the RStudio console, run `usethis::edit_r_environ("project")` (install `usethis` first if needed) and add these three lines with your own values:

   ```text
   GITHUB_PAT="ghp_your_token_here"
   EPIMODELHIV_DIR="/Users/you/git/EpiModelHIV-p"
   HPC_MAIL_USER="you@emory.edu"
   ```

   `EPIMODELHIV_DIR` is where you will clone EpiModelHIV-p in section 4, and `HPC_MAIL_USER` is where the HPC sends job failure emails. The file is ignored by git, so your token stays on your computer. Add the token here even if it is already in your personal `~/.Renviron`: when a project has its own `.Renviron`, R reads only that one, and without the token the next section fails with a GitHub download error. Save the file and restart R (**Session > Restart R**).
2. Leave `EMHIVp_branch` in `R/shared_variables.R` at its default for now. You will change it after you create your own branch in section 5.
3. `R/hpc_configs.R` needs no edits. When you build an HPC workflow, it reads your project's current git branch, and the HPC copy of the project must be on that same branch. (Projects created from the Template before October 2026 instead set `current_git_branch` in that file by hand.)

## 3. Install the packages and run a first model

1. Open `R/00-setup.R` and run it one line at a time; do not source the whole file. `renv::init()` asks what to do with the existing lockfile: choose `1: Restore the project from the lockfile.` The first time, renv downloads about 110 packages and compiles some of them, which takes a few minutes on a fast connection and can take much longer otherwise. Later projects reuse renv's package cache and take seconds.
2. Restart R as the script says, then run the remaining steps. They install `EpiModelHIV` from the branch named in `R/shared_variables.R`, record it in `renv.lock`, and check that `ARTnetData` loads. There is no parameter file to copy: the model reads the defaults that ship with EpiModelHIV and applies any project overrides listed in `data/input/model_parameters.csv`, which starts empty.
3. Run the network scripts. Before each one, restart R (`Ctrl+Shift+F10`, or `Cmd+Shift+0` on macOS), then run the whole script:
   - `R/A-networks/1-estimation.R` estimates the three partnership network models (main, casual, and one-off) for a 10,000-node population. It takes under a minute on a recent laptop.
   - `R/A-networks/2-diagnostics.R` simulates from the fitted models to check them.
   - `R/A-networks/3-assess.R` prints and plots the diagnostics. Run it section by section.
4. Restart R and run `R/B-model_dev/1-netsim_run.R` section by section. It runs a four-year epidemic simulation, plots HIV and syphilis infections, converts the output to a data frame, and repeats the run with two simulations on two cores.

Local runs use small networks so they finish quickly; full runs on the HPC use 100,000 nodes. Each chapter's `z-context.R` sets these sizes, and the `README.md` in each `R/` chapter folder explains its scripts.

If something fails:

- renv reports a GitHub download error (for example `error code 56`) or "GitHub authentication credentials are not available": R cannot see your token inside the project. Check the `GITHUB_PAT` line in the project `.Renviron` and restart R. A 401 or 404 error mentioning `ARTnetData` can also mean you do not have access to it yet.
- A package fails to compile: install the build tools listed under "Before you start".
- `renv::init()` stops partway: it rolls back what it installed and leaves the project half set up. Fix the cause, restart R, and run `renv::init()` again, choosing option 1. Do not run `renv::restore()` on its own in that state; because the project is not active yet, it installs packages into your personal R library instead of the project.
- `control_msm()` stops with "`edges.correct.attr` needs a version of EpiModel carrying the tie-eligible edges correction": the project's lockfile has an older EpiModel than the current EpiModelHIV branch needs (this happens in projects created from the Template before October 2026). Run `renv::install("EpiModel")` to get the current CRAN release, then `renv::snapshot()`, and restart R. The current release, EpiModel 2.7.0, needs EpiModelHIV 3.3.4 or later, so if your EpiModelHIV branch is older, update it from the default branch (see [Ongoing work](#ongoing-work)) and reinstall it with step 2 of `R/00-setup.R`.
- A module stops with "`set_epi()` got unexpected arguments. Its signature changed in EpiModel 2.7.0": the project has EpiModel 2.7.0 but an EpiModelHIV older than 3.3.4, or a module of your own still uses the old `set_epi(dat, name, at, value)` order. Update your EpiModelHIV branch from the default branch and reinstall it with step 2 of `R/00-setup.R`, and write your own calls as `set_epi(dat, name, value, at = at)`.

## 4. Set up the software repo

1. Clone [EpiModelHIV-p](https://github.com/EpiModel/EpiModelHIV-p) next to your project repo, at the path you used for `EPIMODELHIV_DIR` (for example `~/git/EpiModelHIV-p`). The clone opens on the default branch.
2. Open `EpiModelHIV-p.Rproj` in a second RStudio window. This is how you will work: model code in the software repo window, project scripts in the project repo window.
3. The software repo does not use `renv`. To run the package checks there, install its dependencies into your personal R library: in the software repo console, run `install.packages("pak")` and then `pak::pak()`. This also needs your GitHub token, which here is read from your personal `~/.Renviron`.

## 5. Create your branch and link it to the project

1. In GitHub Desktop, select EpiModelHIV-p with the default branch checked out, choose **Branch > New Branch**, and name the branch after your project repo (for example `DoxyPEP-Guidelines`). Then click **Publish branch**. From the command line, the equivalent is `git switch -c DoxyPEP-Guidelines` followed by `git push -u origin DoxyPEP-Guidelines`.
2. In the project repo, set `EMHIVp_branch` in `R/shared_variables.R` to your branch name.
3. Restart R and run step 2 of `R/00-setup.R` again (the `renv::install()` and `renv::snapshot()` lines). This installs EpiModelHIV from your branch and records the branch and commit in `renv.lock`. Use `renv::install()`, not `remotes::install_github()`: `remotes` is not in the project library.
4. Commit `renv.lock` and `R/shared_variables.R` in the project repo and push.

Your repos are now linked: locally through `EPIMODELHIV_DIR`, and on GitHub and the HPC through `renv.lock`.

## 6. Make a first change to the model

In this exercise you add a summary statistic, the mean age of the population, to the aging module.

1. In the software repo, open `R/mod.aging.R`. Like every module, it reads attributes and parameters from `dat`, updates them, and writes them back. Just before `return(dat)`, add:

   ```r
   # Summary statistics
   dat <- set_epi(dat, "meanAge", mean(age), at = at)
   ```

   Pass `at` by name, as the other modules do. This form works on EpiModel 2.6.x and 2.7.0; the older positional `set_epi(dat, "meanAge", at, mean(age))` stops with an error on 2.7.0. Save the file.
2. In the project repo, restart R and open `R/B-model_dev/2-debug_modules.R`. Run it from the top through the first `sim <- netsim(est, param, init, control)` line. `load_local_EpiModelHIV()` loads EpiModelHIV from your clone with `pkgload::load_all()`, so your edit is used without reinstalling the package. Keep `ncores = 1`: parallel workers load the installed package, not your local copy.
3. Look at the new statistic:

   ```r
   plot(sim, y = "meanAge")
   as.data.frame(sim)$meanAge
   ```

   The first value is `NA` because aging starts at the second time step; after that the mean age changes slowly.
4. The last two lines of the script, `debugonce(hivtrans_msm)` and a second `netsim()` call, step through the transmission module in the debugger. See [[Writing and Debugging EpiModel Code|Writing-and-Debugging-EpiModel-Code]].
5. In GitHub Desktop, commit the change to `R/mod.aging.R` in EpiModelHIV-p with a message such as "Add meanAge summary statistic", then push.

## 7. Open your pull request

1. On [EpiModelHIV-p](https://github.com/EpiModel/EpiModelHIV-p), open a pull request from your branch into the default branch. Use a descriptive title with your name, for example "DoxyPEP Guidelines (Jane Doe)".
2. Assign yourself and add the label **Applied Project**.
3. Never merge this pull request. It stays open as a running record of the differences between your branch and the base model, and it runs the automatic checks.
4. Two checks run on every push: **R-CMD-check**, a full package check, and **lint**, a code style check that fails if `lintr` finds any issue. You can run the same checks in the software repo with `devtools::check()` and `lintr::lint_package()`; the local output is easier to read.

## Ongoing work

- Every week or two, bring in changes from the default branch: click **Update branch** on your pull request, or use **Branch > Update from v3.3.x** in GitHub Desktop (the menu names the default branch), then pull. Changes flow from the default branch into yours, never the other way. If you get merge conflicts, resolve them or ask for help.
- When a new version branch becomes the default (for example `v4.0.x`), talk with Sam before moving your project to it. A new base version changes parameters and usually means recalibrating.
- After changing roxygen documentation in the software repo, run **Build > Document** (or `devtools::document()`) and commit the updated `.Rd` files.
- New model parameters go in `inst/model_parameters.csv` in the software repo; your project's `data/input/model_parameters.csv` lists only the values your project changes. See [[EpiModelHIV ‐ New Parameters and Attributes|EpiModelHIV-‐-New-Parameters-and-Attributes]].

## Next steps

Work through the template's chapters in order using the `README.md` in each folder: `R/A-networks`, `R/B-model_dev`, `R/C-calibration`, and `R/D-interventions`. When you are ready to run at full scale, continue with the HPC pages, starting at [[Registering for and Logging in to the HPC|Registering-for-and-logging-in-to-HPC]].
