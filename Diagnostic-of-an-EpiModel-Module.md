Who this is for: model developers working on EpiModelHIV modules. Before you start: [[Writing and Debugging EpiModel Code|Writing-and-Debugging-EpiModel-Code]].

Use this approach when a module does not crash but produces results that look wrong, and you want to inspect the simulation exactly as it is just before that module runs. If the model crashes, use `options(error = recover)` instead; see [[Writing and Debugging EpiModel Code|Writing-and-Debugging-EpiModel-Code]].

The example uses EpiModelHIV and the `position` module, in a project built from the [EpiModelHIV-Template](https://github.com/EpiModel/EpiModelHIV-Template) with the local network estimates from chapter A in `data/run/estimates/`. Start from a fresh R session in the project repo.

## 1. Run a short simulation and keep the raw `dat` object

```r
load_local_EpiModelHIV()   # or library(EpiModelHIV)

source("R/shared_variables.R", local = TRUE)
source("R/B-model_dev/z-context.R", local = TRUE)
source("R/netsim_settings.R", local = TRUE)   # creates param and init
est <- readRDS(path_to_est)

control <- control_msm(
  nsteps     = 52,
  ncores     = 1,
  raw.output = TRUE
)

dat_list <- netsim(est, param, init, control)
dat <- dat_list[[1]]
saveRDS(dat, "data/run/dat-debug.rds")
```

With `raw.output = TRUE`, `netsim()` skips its usual post-processing and returns a list with one raw `dat` object per simulation. `dat` is the object that every module receives and returns; here it is in its state at the end of the last time step. Saving it lets you come back to exactly this state later without rerunning the simulation. (`data/run/` is not tracked by git in the Template.)

## 2. Reload, and optionally run a few more steps

```r
dat <- readRDS("data/run/dat-debug.rds")
dat <- set_control(dat, "nsteps", get_control(dat, "nsteps") + 100)
dat <- EpiModel:::netsim_run_nsteps(dat, nsteps = 10, s = 1)
```

`netsim_run_nsteps()` is an internal EpiModel function (hence the three colons). It runs every module for the given number of steps and returns the updated `dat`, so assign the result. Raising `nsteps` first leaves room for the extra steps. Because the model is stochastic, each call produces a different state, which helps when a problem shows up only now and then.

You can keep a copy in memory with `dat_saved <- dat` and go back to it with `dat <- dat_saved`. If your model uses `record_attr_history()` or `record_raw_object()`, reload the `.rds` file instead, because those records are shared between copies.

## 3. Run the modules that come before the one you are debugging

```r
dat <- increment_timestep(dat)
at <- get_current_timestep(dat)

modules <- dat[["_modules_list"]]
names(modules)
#>  [1] "aging.FUN"        "departure.FUN"    "arrival.FUN"      "resim_nets.FUN"
#>  [5] "summary_nets.FUN" "acts.FUN"         "condoms.FUN"      "position.FUN"
#>  [9] "prep.FUN"         "hivtest.FUN"      "hivtx.FUN"        "hivprogress.FUN"
#> [13] "hivvl.FUN"        "hivtrans.FUN"     "sti.FUN"          "prev.FUN"
#> [17] "cleanup.FUN"

target <- which(names(modules) == "position.FUN")
for (mod in modules[seq_len(target - 1)]) {
  dat <- mod(dat, at)
}
```

This is what `netsim()` does at every time step: advance the clock, then pass `dat` through each module in order. Advancing the clock first matters, because some modules read the time step with `get_current_timestep(dat)` rather than from `at`. Selecting the target by name keeps the code correct when modules are added or reordered. (Before the modules, `netsim()` also applies any parameter updaters and end-horizon rules; if your model uses them, run `netsim_run_nsteps()` up to the step of interest instead.)

## 4. Run the module one line at a time

`dat` is now exactly what `position_msm()` will receive. Either step through the real function:

```r
debugonce(position_msm)
dat <- position_msm(dat, at)
```

or open `R/mod.position.R` in your EpiModelHIV-p clone and run the body of the function one line at a time from the project's console (select the lines and press Cmd+Enter), inspecting objects as you go:

```r
al <- dat[["temp"]][["acts_list"]]
role.class <- get_attr(dat, "role.class")
ins.quot   <- get_attr(dat, "ins.quot")
head(al)
table(role.class[al$p1], role.class[al$p2])
```

Running the code from the source file, rather than from a copy on a web page, guarantees that you are looking at the current version of the module. To look at a different random state, go back to step 2.
