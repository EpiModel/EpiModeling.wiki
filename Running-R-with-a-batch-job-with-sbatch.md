Who this is for: anyone running R on the HPC. Before you start: [[Running R Interactively with srun|Running-R-interactively-with-srun]], including installing EpiModel in your R 4.6 library on the HPC from an `srun` session.

An interactive session is for trying things out. Simulation work runs as batch jobs: you write a script, submit it with `sbatch`, and Slurm runs it when resources are free, while you log out. This page walks through a complete small example: a simple network model run as a job array, with its parameters passed in from the `sbatch` command line, then a second job that combines the results. Do it once before starting project work.

A batch job has two parts:

1. An R script that does the work and saves its results to files.
2. A job script (`.sbatch`) that tells Slurm what resources to reserve, loads R, and runs the R script.

All the files are in the [sbatchExample](https://github.com/EpiModel/EpiModeling/tree/main/sbatchExample) folder of our EpiModeling repository. They ran end to end on the cluster on 10/12/26.

## Get the example

On the HPC login node:

```bash
cd /projects/epimodel/<netid>
git clone https://github.com/EpiModel/EpiModeling.git
cd EpiModeling/sbatchExample
mkdir -p logs output
```

The `logs` folder must exist before you submit: if Slurm cannot write the log file, the job fails at once and leaves no log at all.

## The R script

`sim.R` simulates one batch of a simple SIS network model and saves a small data frame:

```r
## sim.R: simulate one batch of a simple SIS network model and save the results

suppressPackageStartupMessages(library(EpiModel))

## Settings come from environment variables. Slurm sets the SLURM_ ones, and
## submit_all.sh passes INF_PROB and ACT_RATE with `sbatch --export`. The
## defaults are used when a variable is not set, for example on your computer.
task_id  <- as.integer(Sys.getenv("SLURM_ARRAY_TASK_ID", unset = "1"))
ncores   <- as.integer(Sys.getenv("SLURM_CPUS_PER_TASK", unset = "1"))
inf_prob <- as.numeric(Sys.getenv("INF_PROB", unset = "0.2"))
act_rate <- as.numeric(Sys.getenv("ACT_RATE", unset = "1"))

set.seed(task_id)
cat(R.version.string, "on", Sys.info()[["nodename"]], "\n")
cat("Task", task_id, "| inf_prob =", inf_prob, "| act_rate =", act_rate, "\n")

## Network model: 500 nodes, 150 partnerships, mean duration 20 time steps
nw <- network_initialize(n = 500)
est <- netest(
  nw,
  formation = ~edges,
  target.stats = 150,
  coef.diss = dissolution_coefs(dissolution = ~offset(edges), duration = 20),
  verbose = FALSE
)

## Epidemic model: one simulation per core
param <- param.net(inf.prob = inf_prob, act.rate = act_rate, rec.rate = 0.02)
init <- init.net(i.num = 10)
control <- control.net(
  type = "SIS", nsteps = 100,
  nsims = ncores, ncores = ncores, verbose = FALSE
)
sim <- netsim(est, param, init, control)

## Save a small data frame, not the whole netsim object
out <- as.data.frame(sim)
out$inf_prob <- inf_prob
out$act_rate <- act_rate
out$task_id <- task_id
dir.create("output", showWarnings = FALSE)
fn <- paste0("sim_ip", inf_prob, "_ar", act_rate, "_", task_id, ".rds")
saveRDS(out, file.path("output", fn))

last <- out[out$time == max(out$time), ]
cat("Saved output/", fn, " | simulations = ", ncores,
    " | mean prevalence at the last step = ",
    round(mean(last$i.num / last$num), 3), "\n", sep = "")
```

The script reads its settings from environment variables. Slurm sets `SLURM_ARRAY_TASK_ID` and `SLURM_CPUS_PER_TASK`; `INF_PROB` and `ACT_RATE` are ones we pass in ourselves. The defaults let the same script run on your own computer: try `Rscript sim.R` locally first.

## The job script

`run_sim.sbatch` reserves resources, loads R, and runs `sim.R`:

```bash
#!/bin/bash
## run_sim.sbatch: run sim.R as a job array of 4 tasks
#SBATCH --job-name=sim
#SBATCH --partition=epimodel
#SBATCH --cpus-per-task=2
#SBATCH --mem=4G
#SBATCH --time=00:30:00
#SBATCH --array=1-4
#SBATCH --output=logs/%x_%A_%a.out

## Load R from the lab's Spack installation
. /projects/epimodel/spack/share/spack/setup-env.sh
spack unload -a
spack load r@4.6.1

Rscript sim.R
```

The `#SBATCH` lines are Slurm options:

- `--job-name`: the name shown in `squeue` (and `%x` in the log file name).
- `--partition`, `--cpus-per-task`, `--mem`, `--time`: where to run, cores and memory per task, and the time limit (the job is stopped when it is reached). See [[Running R Interactively with srun|Running-R-interactively-with-srun#requesting-cores-memory-and-time]] for how to choose them.
- `--array=1-4`: run four copies of the script, numbered 1 to 4. Each is a separate task with its own `SLURM_ARRAY_TASK_ID`, which our script uses as the random seed. This is how we run many replicates of one scenario. Task numbers can go up to 1000 on this cluster.
- `--output`: where each task's printed output and errors go. `%A` is the job ID and `%a` the task number (for a job that is not an array, use `%j` for the job ID). Without `--output`, Slurm writes `slurm-<jobid>.out` in the folder you submitted from.

The rest runs as an ordinary shell script on the compute node. Aliases from your `.bashrc` do not work here, so the Spack lines are spelled out.

## Submit one job

```bash
sbatch run_sim.sbatch
```

Slurm replies with a job ID, for example `Submitted batch job 43055697`. Check on your jobs:

```bash
squeue --me
```

`ST` is the state: `PD` pending, `R` running. A job no longer listed has finished, successfully or not; read its log to find out:

```bash
cat logs/sim_43055697_1.out
```

To cancel, use the job ID: `scancel 43055697` cancels every task of that job, and `scancel 43055697_2` cancels only task 2. Only ever cancel your own job IDs. [[Monitoring and Managing Slurm Jobs|Monitoring-and-Managing-Slurm-Jobs]] covers checking and canceling jobs in more detail.

## Pass parameters with `--export`

Options on the `sbatch` command line override the `#SBATCH` lines in the script, and `--export` passes variables to it. To run the same job script with different parameter values:

```bash
sbatch --job-name=sim_ip0.4_ar2 --export=ALL,INF_PROB=0.4,ACT_RATE=2 run_sim.sbatch
```

`ALL` keeps the rest of your environment; then each `NAME=value` pair becomes an environment variable that `sim.R` reads with `Sys.getenv()`. This is the general pattern for parameter sweeps with plain Slurm: one job script, submitted once per parameter set.

## Submit a whole parameter sweep

`submit_all.sh` does that in a loop, submitting one job array for each combination of two parameters, and then a job that combines the results once every array has finished:

```bash
#!/bin/bash
## submit_all.sh: submit one job array per parameter combination, then a job
## that combines the results once every array has finished.
## Run it on the HPC login node with: bash submit_all.sh

## Stop at the first error, and work from the folder that holds this script
set -e
cd "$(dirname "$0")"

## Slurm does not create folders. If the --output folder is missing, the job
## fails at once and leaves no log.
mkdir -p logs output

## Parameter values to cross: 2 x 2 = 4 scenarios
INF_PROBS="0.2 0.4"
ACT_RATES="1 2"

JOB_IDS=""
for ip in $INF_PROBS; do
  for ar in $ACT_RATES; do
    ## --export passes the values to sim.R as environment variables, and
    ## --parsable makes sbatch print only the job ID so we can save it
    id=$(sbatch --parsable \
      --job-name=sim_ip${ip}_ar${ar} \
      --export=ALL,INF_PROB=${ip},ACT_RATE=${ar} \
      run_sim.sbatch)
    echo "Submitted job ${id}: INF_PROB=${ip} ACT_RATE=${ar}"
    JOB_IDS="${JOB_IDS}:${id}"
  done
done

## afterok: start only after every task of every array finished successfully
id=$(sbatch --parsable --dependency=afterok${JOB_IDS} combine.sbatch)
echo "Submitted job ${id}: combine, after jobs ${JOB_IDS#:}"
```

Run it on the login node:

```bash
bash submit_all.sh
```

It prints the job ID of each array and of the combine job. `--parsable` makes `sbatch` print only the job ID, so the script can collect the IDs, and `--dependency=afterok:<id1>:<id2>:...` holds the combine job (shown in `squeue` with the reason `Dependency`) until every task of every array finishes successfully. If any task fails, the combine job never starts; cancel it with `scancel`.

## Combine the results

Each task saved its own file in `output/`. `combine.R` stacks them and prints a summary:

```r
## combine.R: stack all saved batches into one data frame and summarize them

files <- list.files("output", pattern = "^sim_.*\\.rds$", full.names = TRUE)
if (length(files) == 0) stop("No sim_*.rds files found in output/")

all_sims <- do.call(rbind, lapply(files, readRDS))
saveRDS(all_sims, "all_sims.rds")
cat("Combined", length(files), "files and", nrow(all_sims), "rows into all_sims.rds\n")

## Mean prevalence at the last time step, by scenario
last <- all_sims[all_sims$time == max(all_sims$time), ]
last$prev <- last$i.num / last$num
print(aggregate(prev ~ inf_prob + act_rate, data = last, FUN = mean))
```

and `combine.sbatch` runs it:

```bash
#!/bin/bash
## combine.sbatch: run combine.R once all simulation jobs have finished
#SBATCH --job-name=combine
#SBATCH --partition=epimodel
#SBATCH --cpus-per-task=1
#SBATCH --mem=4G
#SBATCH --time=00:10:00
#SBATCH --output=logs/%x_%j.out

. /projects/epimodel/spack/share/spack/setup-env.sh
spack unload -a
spack load r@4.6.1

Rscript combine.R
```

When the combine job finishes, its log (`logs/combine_<jobid>.out`) shows the mean prevalence for each of the four parameter combinations, and `all_sims.rds` holds every simulation. Copy it to your computer (run this locally):

```bash
scp sph:/projects/epimodel/<netid>/EpiModeling/sbatchExample/all_sims.rds .
```

## Common problems

- The job disappears at once and there is no log: the `logs` folder does not exist. Create it and resubmit.
- `sbatch: error: Batch script contains DOS line breaks`: the file has Windows line endings. Run `dos2unix run_sim.sbatch` and resubmit (see [[Tips for Windows Users|Assorted-Tips-and-Tricks-for-Windows-Users#line-endings-in-scripts]]).
- `there is no package called ...` in the log: the package is not installed for the version of R the job loads. Install it in an `srun` session with the same `spack load r@...` line.
- A job pending with reason `PartitionTimeLimit` asked for more time than its partition allows; it will never start. Cancel it and resubmit with a shorter `--time`.
- To get an email when a job ends or fails, add `#SBATCH --mail-type=END,FAIL` and `#SBATCH --mail-user=<netid>@emory.edu`. This is the only record you get for a job that ends while you are away, since this cluster keeps no job history.

## What our projects use

Hand-written job scripts like these are fine for learning and for small one-off jobs, and every lab member should be comfortable with them. Our modeling projects build their jobs with the `slurmworkflow` and `EpiModelHPC` packages, which generate the job scripts, chain the steps, and restore each project's package versions on the HPC. See [[Running Project Workflows on the HPC|Running-Project-Workflows-on-the-HPC]].

Next: [[Monitoring and Managing Slurm Jobs|Monitoring-and-Managing-Slurm-Jobs]].
