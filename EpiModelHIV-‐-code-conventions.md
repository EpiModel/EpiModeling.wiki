Who this is for: anyone writing or reviewing module code in EpiModelHIV-p. Before you start: [[Writing and Debugging EpiModel Code|Writing-and-Debugging-EpiModel-Code]] shows how to load and test your changes.

These are the conventions we follow when writing modules for EpiModelHIV-p, and that reviewers check on pull requests. lintr checks layout and style automatically, but it does not check names (our `.lintr` turns the name linter off), so the naming rules below are enforced by people. When in doubt, copy what the existing code does; `R/mod.hivtest.R` is a good reference module.

## General principles

- Fail early: it is better to stop with an error now than to discover a wrong result months later.
- Fail clearly: when code stops, the message should say what went wrong and where.
- Write for the reader: code is read far more often than it is written, and the next reader is often you in a few weeks.
- Make it work first, then make it fast, and only where speed matters.

If you are new to R, [R for Data Science](https://r4ds.hadley.nz/) is a good foundation, and the [tidyverse style guide](https://style.tidyverse.org/) describes the layout rules that lintr applies.

## Naming at a glance

| What | Style | Examples |
|---|---|---|
| Parameters | `lower.dot.case` | `hiv.test.rate`, `syph.sympt.tx.prob` |
| Attributes | `lower.dot.case` | `hiv.dx`, `syph.inf.last` |
| Epi trackers | `lower.dot.case` | `hiv.dx.incid`, `hiv.dx.B` |
| Local variables inside functions | `lower_snake_case` | `elig_ids`, `time_since_test` |
| Functions | `lower_snake_case` | `make_circ()`, `update_windowed_counter()` |
| Modules | `<name>_msm()` in `R/mod.<name>.R` | `hivtest_msm()` in `R/mod.hivtest.R` |

The split between dots and underscores is deliberate. Anything read from or written to `dat` uses dots, and everything computed inside a function uses underscores, so you can tell at a glance where a value came from. When you read an attribute or parameter with `get_attr()` or `get_param()`, keep its exact name for the local copy (`hiv.dx <- get_attr(dat, "hiv.dx")`).

Underscores in parameter names are reserved: in `model_parameters.csv` and in scenario tables, `_1`, `_2`, `_3` mark the positions of a vector parameter (`hiv.test.rate_1`, `hiv.test.rate_2`, `hiv.test.rate_3`). Any other underscore in a parameter name makes `param.net()` stop with "The following flat parameter names are malformed".

## Parameters

Suffixes tell the reader what kind of number to expect:

- `.prob`: a probability in [0, 1], per event or per time step (`syph.sympt.prob`, `hiv.circ.prob`).
- `.rate`: a per-time-step quantity in existing parameters. Most often a per-step probability (`hiv.test.rate`, `tx.init.rate`), but sometimes a change per step (`vl.tx.down.rate`, in log10 copies per step) or a per-capita rate (`a.rate`). Keep these names as they are. For a new parameter that is a per-step probability, use `.prob` instead, and keep `.rate` for true rates. Always state the unit in the `definition` column of `model_parameters.csv`.
- `.int`: an interval or mean duration, in time steps (`prep.discont.int`, `gono.tx.recov.int`).
- `.or`: an odds ratio (`hiv.acute.or`, `hiv.cond.eff.or`); `.rr`: a relative ratio applied to another effect (`hiv.syph.dual.rr`).
- `.scale`: a calibration multiplier (`acts.scale`, `hiv.trans.scale`).
- `.dist`: a distribution across categories, given as a vector (`prep.adhr.dist`).
- `.start`: the time step at which something begins (`prep.start`, `sti.screen.prep.start`).

Race-stratified parameters are vectors indexed by race: 1 = Black, 2 = Hispanic, 3 = White.

## Attributes

Use a common prefix for everything about the same condition: `hiv.`, `prep.`, `gono.`, `chla.`, `syph.`, `sti.`. Bacterial STIs add the anatomic site (`gono.rect`, `gono.uret`).

For a new disease `xyz`, follow the pattern of the existing STIs:

| Attribute | Meaning | Default |
|---|---|---|
| `xyz.inf` | currently infected (0 or 1) | `0L` |
| `xyz.sympt` | symptomatic (0 or 1) | `0L` |
| `xyz.dx` | diagnosed (0 or 1) | `0L` |
| `xyz.tx` | on treatment (0 or 1) | `0L` |
| `xyz.stage` | stage of infection, 0 when not infected | `0L` |
| `xyz.inf.last` | time step of the most recent infection | `-1e8L` |
| `xyz.inf.count` | number of infections so far | `0L` |
| `xyz.test.last` | time step of the most recent test | `-1e8L` |
| `xyz.dx.last` | time step of the most recent diagnosis | `-1e8L` |

`.last` marks the time step of the most recent occurrence of a repeatable event, and `.time` marks when a one-time state began (`hiv.inf.time`, `hiv.dx.time`). `.count` is the number of times something has happened (`syph.inf.count`, `prep.start.count`).

Common building blocks: `inf` (infection, infected), `dx` (diagnosis, diagnosed), `ndx` (not diagnosed), `tx` (treatment, treated), `ntx` (untreated), `test` (diagnostic test or screening), `sympt` (symptomatic), `asympt` (asymptomatic), `indic` (indication, as in `prep.indic`).

### Default values

Every attribute needs a default in `get_default_attrs()` (see [[EpiModelHIV ‐ New Parameters and Attributes|EpiModelHIV-‐-New-Parameters-and-Attributes]]). Defaults also fix the attribute's type, so choose them carefully:

- Flags and counts: `0L` (for example, an HIV-negative node has `hiv.dx = 0L`, not `NA`, so code never has to check for missing values).
- Time steps: `-1e8L`, meaning "a very long time ago". It keeps the integer type, and `at - xyz.test.last` stays a valid, large number.
- Avoid `NA`. If a missing value is truly needed, use a typed one (`NA_integer_` or `NA_real_`): a plain `NA` is logical and changes type as soon as a module writes a number into it.
- Use integer literals (`0L`, `1L`) in defaults and in comparisons such as `hiv.dx == 1L`.

To confirm that no attribute changes type during a run, run a short simulation with `control_msm(..., check.attrs.types = TRUE)`.

## Epi trackers

Name trackers in `lower.dot.case`, following the attribute they summarize. Counts of people in a state use the attribute name (`hiv.dx`), counts of new events in the current time step end in `.incid` (`hiv.dx.incid`, `syph.incid`), and race-stratified versions add `.B`, `.H`, or `.W` (`hiv.dx.B`). `set_epi()` stores one number per time step, so summarize before you store it (`length(dx_ids)`, `sum(...)`, `mean(...)`). Write it as `set_epi(dat, name, value, at = at)`, with `at` by name, which works on EpiModel 2.6.x and 2.7.0. Some older trackers (`nNew`, `elig_indexes`) predate these rules; do not copy them.

## Module structure

Every module takes `dat` and `at`, reads its inputs, does its work with local variables, writes its outputs, and returns `dat`:

```r
xyz_testing_msm <- function(dat, at) {

  ## Inputs
  # Attributes
  active        <- get_attr(dat, "active")
  xyz.inf       <- get_attr(dat, "xyz.inf")
  xyz.dx        <- get_attr(dat, "xyz.dx")
  xyz.test.last <- get_attr(dat, "xyz.test.last")

  # Parameters
  xyz.test.rate <- get_param(dat, "xyz.test.rate")
  xyz.test.int  <- get_param(dat, "xyz.test.int")

  ## Process
  time_since_test <- at - xyz.test.last
  elig_ids <- which(
    active == 1L &
      xyz.dx == 0L &
      time_since_test >= xyz.test.int
  )
  tested_ids <- elig_ids[runif(length(elig_ids)) < xyz.test.rate]
  dx_ids <- tested_ids[xyz.inf[tested_ids] == 1L]

  ## Output
  # Attributes
  dat <- set_attr(dat, "xyz.test.last", at, posit_ids = tested_ids)
  dat <- set_attr(dat, "xyz.dx", 1L, posit_ids = dx_ids)
  dat <- set_attr(dat, "xyz.dx.last", at, posit_ids = dx_ids)

  # Epi trackers
  dat <- set_epi(dat, "xyz.test.n", length(tested_ids), at = at)
  dat <- set_epi(dat, "xyz.dx.incid", length(dx_ids), at = at)

  return(dat)
}
```

Local variables that hold positional IDs end in `_ids`; positions in the act list end in `_acts`; a variable holding the name of something (not the thing) ends in `_name`.

## Selecting nodes

A common task is to get the positional IDs of the nodes that meet several conditions, for example: diagnosed with HIV, not on PrEP, circumcised, infected with syphilis, and treated for syphilis.

The simplest version lists every condition:

```r
elig_ids <- which(
  hiv.inf == 1L &
    hiv.dx == 1L &
    prep == 0L &
    circ == 1L &
    syph.inf == 1L &
    syph.tx == 1L
)
```

Some conditions imply others in this model: an HIV diagnosis implies HIV infection, PrEP is stopped at HIV diagnosis, and syphilis treatment implies syphilis infection. So this gives the same result:

```r
elig_ids <- which(
  hiv.dx == 1L &
    circ == 1L &
    syph.tx == 1L
)
```

When one condition is rare, it is faster to start from it and narrow down:

```r
elig_ids <- which(syph.tx == 1L)
elig_ids <- elig_ids[circ[elig_ids] == 1L]
elig_ids <- elig_ids[hiv.dx[elig_ids] == 1L]
```

On a 100,000-node population, this last version was about four times faster when the first condition applied to 1% of nodes and slower when it applied to 60%; either way the difference was well under a millisecond per call. So write the simplest version first and optimize only code that runs very often. Only drop a condition when the model guarantees it, not because it seems obvious; when in doubt about whether two conditions are redundant, keep both.

## Style and linting

- EpiModelHIV-p has a `.lintr` file (120-character lines; name and `return()` linters off). Run `lintr::lint_package()` before you push: the GitHub checks on pull requests fail on any lint.
- Indent with two spaces, never tabs.
- Project repos built from the Template include an `air.toml` (80-character lines), so you can format project scripts with [Air](https://posit-dev.github.io/air/).
