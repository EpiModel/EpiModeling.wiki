Who this is for: anyone who needs R on the HPC, which is everyone. Before you start: read [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help]] and [[Using R via Spack on the HPC|Using-R-via-Spack-on-the-HPC]].

## Slurm

The HPC uses the Slurm scheduler. You do not run work on the login node (`clogin01`). Instead you ask Slurm for CPUs and memory on a compute node, and Slurm starts your work when they are free. Every HPC user needs four Slurm commands, and the next pages teach them in order:

- `srun --pty bash` opens an interactive shell on a compute node, for testing code, installing packages, and short exploratory work. This page covers it.
- `sbatch` submits a script that runs unattended, for simulations, including passing parameters to the script. See [[Running R Batch Jobs with sbatch|Running-R-with-a-batch-job-with-sbatch]].
- `squeue` and `scancel` check on and cancel your jobs. See [[Monitoring and Managing Slurm Jobs|Monitoring-and-Managing-Slurm-Jobs]].

Our modeling projects generate their batch jobs with the `slurmworkflow` package (see [[Running Project Workflows on the HPC|Running-Project-Workflows-on-the-HPC]]), but those jobs are ordinary Slurm jobs underneath, so learn these basics first.

## Partitions

A partition is a named group of compute nodes with its own access rules and time limit. As of 10/12/26:

| Partition | Who can use it | Nodes | Per node | Time limit |
|---|---|---|---|---|
| `epimodel` | our lab only | 15 | 32 cores; 187 or 250 GB memory | none |
| `CIDMATH` | our lab and three other groups | 8 | 32 cores; 187 or 250 GB memory | none |
| `interactive-cpu` | all RSPH users | 2 | at most 16 cores usable per node; about 94 GB per job | 12 hours (8 if you do not set `--time`) |
| `short-cpu` | all RSPH users | 19 | 32 cores | 8 hours; the default if you do not give `-p` |
| `day-long-cpu`, `week-long-cpu`, `month-long-cpu` | all RSPH users | 20 to 22 | 32 cores | 1 day, 7 days (at most 6 nodes per job), 31 days (at most 4 nodes per job) |
| `largemem` | all RSPH users | 3 | about 1.5 TB memory | 7 days; only for jobs that need more memory than a regular node |

Use `epimodel` first. `sinfo -s` lists every partition; it also shows partitions that belong to other research groups, which reject our jobs. Older guides mention a `preemptable` partition, which no longer exists.

To see how busy our partitions are (CPUs allocated/idle/other/total):

```bash
sinfo -p epimodel,CIDMATH -o "%P %D %C"
```

`squeue -p epimodel` lists who is running there. Jobs share nodes, so a busy-looking queue does not mean the partition is full; the idle CPU count is what matters.

For batch jobs you can give several partitions separated by commas, and Slurm starts the job on whichever can run it first (our two dedicated partitions have the highest priority):

```bash
sbatch -p epimodel,CIDMATH,short-cpu,day-long-cpu my_job.sbatch
```

Time limits are not checked when you submit. A job that asks for more time than its partition allows is accepted and then waits forever with the reason `PartitionTimeLimit`.

## Requesting cores, memory, and time

- `--cpus-per-task` (or `-c`): cores for your R process. Match what your code uses (for example, `ncores` in `control.net()`).
- `--mem` or `--mem-per-cpu`: memory. If you set neither, you get 5 GB per core, so `-c 8` gets 40 GB.
- `--time`: wall time limit. Always set it; shorter limits usually start sooner.
- `--mem=0` takes all the memory on a node. Use it only together with all 32 cores (for example, for network estimation), because it blocks the rest of the node for everyone else.

Slurm on this cluster does not stop a job that uses more memory than it asked for. The memory request is what the scheduler uses to fit jobs onto nodes, so a job that goes over can run a node out of memory and crash other people's jobs along with its own. Size your requests from what similar jobs actually used (see [[Monitoring and Managing Slurm Jobs|Monitoring-and-Managing-Slurm-Jobs#checking-memory-use]]).

## Start an interactive session

```bash
srun -p epimodel --cpus-per-task=4 --mem=16G --time=04:00:00 --pty bash
```

This asks for 4 CPU cores and 16 GB of memory on `epimodel` for up to 4 hours and opens a shell on the node it gets. When it starts, the prompt changes from `clogin01` to the node's name, something like:

```text
srun: job 43048839 queued and waiting for resources
srun: job 43048839 has been allocated resources
[<netid>@node209 ~]$
```

Type `exit` to end the session and return to the login node.

Some etiquette, since everyone in the lab shares these nodes:

- The CPUs and memory stay reserved until you `exit` or the time runs out, even while you are not using them. Exit when you are done, and check `squeue --me` for sessions you forgot.
- Ask for what you need, as described above.
- Ask for a whole node (`--cpus-per-task=32 --mem=0`) only when you will run parallel code across all of its cores, for example when estimating a large network model.
- If `epimodel` is busy, `-p interactive-cpu` is RSPH's partition for interactive work (at most 16 cores and 12 hours).
- An interactive session ends if your VPN or `ssh` connection drops. Long work belongs in a batch job.

## Load R and install packages

In the session:

```bash
. /projects/epimodel/spack/share/spack/setup-env.sh
spack unload -a
spack load r@4.6.1
R
```

(With the aliases from [[Setting Up Your HPC Environment|Setting-up-your-HPC-environment#shell-aliases]], that is `lr` and then `R`.)

As a first test, install EpiModel:

```r
install.packages("EpiModel", repos = "https://cloud.r-project.org", Ncpus = 4)
```

The first time you install a package, R asks "Would you like to use a personal library instead?" and then whether to create a personal library in `~/R/x86_64-pc-linux-gnu-library/4.6`. Answer yes to both. On the HPC every package is compiled from source: EpiModel and its 67 dependencies took about 11 minutes on one core and about 4 minutes with `Ncpus = 8`, and used about 300 MB of your 25 GB home quota.

When you are done, quit R with `q()` and end the session with `exit`.

For project work, packages come from the project's `renv` lockfile rather than `install.packages()`; see [[Using renv for Reproducible R Environments|Using-renv-for-Reproducible-R-Environments]].

## Two things that differ from your laptop

- `parallel::detectCores()` reports all 32 cores on the node, not the number you asked for. Use `as.integer(Sys.getenv("SLURM_CPUS_PER_TASK"))` instead.
- Our Spack builds of R cannot make PNG or JPEG files (`png()` fails with "X11 is not available"). Save results and make figures on your own computer, or use `pdf()`. If you need PNG files on the cluster, `ragg::agg_png()` works with ragg 1.4.0 (`remotes::install_version("ragg", "1.4.0")`); newer ragg versions do not build on the compute nodes.

Next: [[Running R Batch Jobs with sbatch|Running-R-with-a-batch-job-with-sbatch]].
