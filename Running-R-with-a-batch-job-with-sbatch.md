In contrast to interactive jobs, batch jobs are set up ahead of time and run in a queue. A typical batch job will be one iteration of a model simulation scenario where the model is simulated and data saved for later exploration interactively. While we use `srun` for interactive jobs, `sbatch` is used to ask Slurm for a batch job. Whereas interactive jobs can be free form in terms of their setup, batch jobs for EpiModel projects usually consist of at least three layers:

1. *R script to run in batch mode.* This is a self-contained R script that loads packages, loads any input data, runs R functions, and saves the output into a data file.
2. *A bash shell script that calls the R script.* This is a self-contained .sh script that contains any standard Slurm commands for the batch job, loads R for the job, and then runs the R script in layer 1.
3. *An sbatch call.* This can either be entered interactively into the terminal or chained together with a series of `sbatch` calls into its own shell script that may be sourced.

## Examples

This example is 

```R
R
```

