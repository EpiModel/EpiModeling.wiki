Who this is for: anyone running long `netsim()` simulations that could be interrupted. Before you start: [[Running R Batch Jobs with sbatch|Running-R-with-a-batch-job-with-sbatch]], and for project runs, [[Running Project Workflows on the HPC|Running-Project-Workflows-on-the-HPC]].

A checkpointed simulation saves its state at regular intervals and can restart from the last save if it is interrupted (for example, a job that is canceled, requeued, or killed at its time limit).

Since EpiModel 2.3.0, `netsim()` has a built-in checkpoint system. Turn it on with two arguments to `control.net()` (or `control_msm()`):

- `.checkpoint.steps`: the number of time steps between saves
- `.checkpoint.dir`: the folder for the checkpoint files

```r
# Minimal checkpoint example with the built-in SI model
library(EpiModel)

nw <- network_initialize(n = 50)
est <- netest(
  nw,
  formation = ~edges,
  target.stats = 24,
  coef.diss = dissolution_coefs(~ offset(edges), 10, 0),
  verbose = FALSE
)

param <- param.net(inf.prob = 0.3, act.rate = 0.5)
init <- init.net(i.num = 10)

control <- control.net(
  type = "SI", nsims = 3, nsteps = 1000, ncores = 2, verbose = FALSE,
  .checkpoint.dir = "cp_tmp", .checkpoint.steps = 100
)

mod <- netsim(est, param, init, control)
```

Each simulation is saved as `cp_tmp/<simulation number>.rds` at step 1 and then every 100 steps. If the run is interrupted, run the same code again with the same settings: `netsim()` finds the files and prints, for example, `Simulation 1 - Restarting from step 701`. Simulations that had already finished are not rerun. A resumed simulation is statistically valid but not identical to an uninterrupted run with the same seed, because the random number stream restarts.

**Use a dedicated folder.** When all simulations finish, `netsim()` deletes the whole `.checkpoint.dir` folder and everything in it. Never point it at a folder that holds other files (such as `data/run/`). Set `.checkpoint.keep = TRUE` to keep the files, for example to inspect them while debugging.

By default checkpoints are written with `saveRDS(compress = TRUE)`, which is gzip. Set `.checkpoint.compress` to another `saveRDS()` value (for example `"xz"` or `FALSE`) to change this.

## Checkpoints on the HPC

In a plain `sbatch` array job, give each array task its own checkpoint folder before calling `netsim()`:

```r
if (!is.null(control[[".checkpoint.dir"]])) {
  batch_num <- Sys.getenv("SLURM_ARRAY_TASK_ID")
  control[[".checkpoint.dir"]] <- paste0(
    control[[".checkpoint.dir"]], "/batch_", batch_num
  )
}
mod <- netsim(est, param, init, control)
```

With `--array=1-2` this uses `cp_tmp/batch_1` and `cp_tmp/batch_2`. If the job is canceled, resubmitting the same script resumes each task from its last save.

With [`EpiModelHPC::step_tmpl_netsim_scenarios()`](https://epimodel.github.io/EpiModelHPC/reference/step_tmpl_netsim_scenarios.html) you only set `.checkpoint.dir` and `.checkpoint.steps`; the step creates one subfolder per scenario and batch (`sim__<scenario>__<batch>`).

When does this help on our cluster? `slurmworkflow` does not resubmit a failed or timed-out task, so checkpoints pay off when a task is requeued (the `CIDMATH` partition can preempt and requeue jobs) or when you resubmit a task yourself. Note that Slurm here lets a job run up to 10 minutes past its time limit before killing it.

## Checkpoints are not restart points

Our project templates also use restart points: the saved end state of a calibrated burn-in, created with `EpiModel::make_restart_point()` and used by later runs through `initialize.FUN = reinit_msm` (see `R/C-calibration/README.md` in the [EpiModelHIV-Template](https://github.com/EpiModel/EpiModelHIV-Template/blob/HEAD/R/C-calibration/README.md)). Restart points are permanent inputs to later runs; the runs that create them need `save.run = TRUE`, while scenario campaigns use `save.run = FALSE`. Checkpoints are temporary crash protection inside a single `netsim()` call and disappear when it finishes.
