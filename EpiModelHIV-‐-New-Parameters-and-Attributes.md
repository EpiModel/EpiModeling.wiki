Who this is for: anyone adding parameters, attributes, or modules to EpiModelHIV. Before you start: [[Writing and Debugging EpiModel Code|Writing-and-Debugging-EpiModel-Code]] and the [[EpiModelHIV code conventions|EpiModelHIV-‐-code-conventions]].

This page lists what to do when you change what EpiModelHIV simulates, whether you extend an existing module or write a new one. Work on your project's branch of EpiModelHIV-p, and follow the code conventions when you name things. The Template's "EpiModel Modules Modification Checklist" issue template summarizes the same steps.

## Adding New Parameters

Model parameters live in two CSV files with the same columns (`param`, `value`, `type`, `definition`, and a few columns that document sources):

- `inst/model_parameters.csv` in your EpiModelHIV-p branch holds the default value of every parameter the modules read. It is the base: the package tests and every project start from it.
- `data/input/model_parameters.csv` in your project repo holds only the project's overrides: the rows whose values differ from the package defaults, such as calibrated values. A new project's file has just the header row.

`read_model_params()` in the Template's `R/netsim_settings.R` combines them: it reads the package file (from the installed EpiModelHIV, or from your local clone after `load_local_EpiModelHIV()`), replaces the rows named in the project file, and passes the result to `param.net(data.frame.params = ...)`. In an override row, only the `param` and `value` cells need to be filled in; empty cells keep the package value. See the [Parameter Input via Table](https://epimodel.github.io/EpiModel/articles/model-parameters.html#parameter-input-via-table) section of the EpiModel vignette for the format.

To add a parameter:

1. Choose a name that follows the conventions (for example `xyz.screen.prob`).
2. Add a row to `inst/model_parameters.csv` in your EpiModelHIV-p branch. Fill in `param`, `value`, and `type` (`numeric`, `character`, or `logical`), and describe it, with units, in `definition`. A vector parameter takes one row per element, named `_1`, `_2`, `_3` (race-stratified parameters use 1 = Black, 2 = Hispanic, 3 = White).
3. Set the default so that the intervention is off. Running the model with the default values should reproduce the model without your feature.
4. Read it in your module with `get_param(dat, "xyz.screen.prob")`.
5. If your project needs a different baseline value, add a row for it to the project's `data/input/model_parameters.csv`. Otherwise leave the project file alone.
6. To switch the intervention on, change the value in a scenario rather than in the defaults; see [[Programmatically Defining Scenarios|Programmatically-Defining-Scenarios]].

If a project row names a parameter the package does not have (for example after a parameter is renamed in an engine update), `read_model_params()` stops with "... overrides parameters that EpiModelHIV ... does not have" and lists them. Fix or delete those rows.

Projects created before October 2026 keep a full copy of the package file in `data/input/model_parameters.csv` instead of just the overrides. In those projects, a parameter that exists in the package but not in the project file stops the model with "There is no parameter called ..." as soon as a module asks for it. After every engine update, compare the two files:

```r
pkg_csv  <- read.csv(system.file("model_parameters.csv", package = "EpiModelHIV"))
proj_csv <- read.csv("data/input/model_parameters.csv")
setdiff(pkg_csv$param, proj_csv$param)   # in the package, missing from the project
setdiff(proj_csv$param, pkg_csv$param)   # in the project, no longer used by the package
```

## Adding New Attributes

Attributes are the per-node variables in `dat` (for example `hiv.dx` or `syph.inf.last`). Every attribute must have a value for every node, including nodes that arrive during the simulation, so EpiModelHIV initializes all of them in one place: `R/default_attributes.R`.

### Default value (mandatory)

Add the new attribute and its default to the list in `get_default_attrs()`:

```r
get_default_attrs <- function() {
  list(
    active.sex = 1L,
    # ...
    prep.class = 0L, # adherence level on PrEP: 1 = low, 2 = medium, 3 = high
    xyz.screened = 0L,
    xyz.screen.last = -1e8L
  )
}
```

These values are given to every node at initialization and to every new arrival. Use `0L` for flags and counts and `-1e8L` for time steps, as in the rest of the list; avoid plain `NA` (see the [[code conventions|EpiModelHIV-‐-code-conventions]] for why). Your module then updates the attribute with `set_attr()`, usually with `posit_ids` to change only some nodes.

After adding attributes, run a short simulation with the type check turned on:

```r
control <- control_msm(nsteps = 10, ncores = 1, check.attrs.types = TRUE)
sim <- netsim(est, param, init, control)
```

It stops if any attribute changes type during the run (for example, a default of `NA` that later receives a time step).

### Computed initial values (optional)

If the initial value depends on other attributes or is random, also set it in `make_computed_attrs()` in the same file. That function fills a list, `n_attr`, for the `n_new` nodes being created, both at initialization (`post_init = FALSE`) and for arrivals (`post_init = TRUE`). Add your attribute to the second part of the list:

```r
n_attr <- c(n_attr, list(
  circ        = make_circ(dat, n_attr$race, race_lvls),
  age.grp     = cut(n_attr$age, age_breaks, labels = FALSE, right = FALSE),
  ins.quot    = make_ins_quot(n_attr$role.class),
  prep.class  = make_prep_class(dat, length(n_attr$race)),
  xyz.risk    = runif(length(n_attr$race))
))
```

A computed attribute still needs an entry in `get_default_attrs()`. For more complex examples, see the `make_*()` functions in the same file.

### Restart points

If you restart from a saved restart point (as in the Template's chapter D), nodes carried over from it do not get your new default: they get `NA` for the new attribute, and only new arrivals get the default. After adding attributes, either recreate the restart point or set the attribute for existing nodes explicitly before you use it.

## Adding a New Module

1. Write the module as `xyz_msm <- function(dat, at)` in `R/mod.xyz.R`, with roxygen documentation and `@export`, then run `devtools::document()`.
2. Add `xyz.FUN = xyz_msm` to the arguments of `control_msm()` in `R/params.R`, at the point in the list where the module should run (modules run in the order of the `.FUN` arguments), and document the new argument.

For a quick test you can pass a module from a project script with `control_msm(xyz.FUN = xyz_msm)`, but modules added this way run first in each time step, before `aging.FUN`.

## Before you push

- [ ] New parameters are in `inst/model_parameters.csv`, with defaults that keep the feature off. The project's `data/input/model_parameters.csv` lists only intentional overrides.
- [ ] New attributes are in `get_default_attrs()` with typed defaults, and a run with `check.attrs.types = TRUE` passes.
- [ ] New modules are in `control_msm()` in the right order.
- [ ] The model runs with the default values, and gives sensible results with extreme values.
- [ ] `lintr::lint_package()` reports no lints.

## Common errors

- `There is no parameter called ...`: the parameter is missing from the parameters `param.net()` read. Check that EpiModelHIV is the version you expect (`packageVersion("EpiModelHIV")`) and that the row is in `inst/model_parameters.csv`; in projects created before October 2026, the project's full copy of the file may be missing it.
- `Tibble columns must have compatible sizes` (often in `resim_nets.FUN` right after arrivals): an attribute was created with `set_attr()` but is missing from `get_default_attrs()`, so new arrivals did not get a value.
- ``The following `attributes` have not the same type as the default``: a module wrote a value of a different type than the default (only reported with `check.attrs.types = TRUE`).
- `... overrides parameters that EpiModelHIV ... does not have`: a row in the project's `data/input/model_parameters.csv` names a parameter the package does not have. Fix or delete it.
