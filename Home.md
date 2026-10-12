Welcome to the EpiModel Research Lab wiki. It is written for lab members (graduate students, postdocs, and staff) who build and run models with EpiModel and our extension packages, and it may help others who use the same tools. It covers how we develop models on our own computers and how we run them at scale on the Emory RSPH high-performance computing (HPC) cluster.

If you are new, work through the sections in order. Each page starts with who it is for and what to read first. Terms you do not know are in the [[Glossary]].

## 0. Start here

### Onboarding checklist

Some of these take several days, so start them on your first day.

- [ ] Emory NetID and Emory VPN access.
- [ ] A GitHub account, added to the [EpiModel organization](https://github.com/EpiModel). Ask Sam. You need this to see our private repositories, including EpiModelHIV-p.
- [ ] Access to the ARTnet data (see [ARTnetData](#artnetdata)).
- [ ] An RSPH HPC account (see [HPC setup](#hpc-setup)).
- [ ] An invitation to the lab Slack workspace.
- [ ] Software installed on your computer (see [[Setting Up Your Computer|Setting-Up-Your-Computer]]).

### Getting help

- Questions about our code and workflow (EpiModel, EpiModelHIV, `renv`, Spack, Slurm, slurmworkflow): ask in `#coding-help` on the lab Slack.
- Bugs in one of our packages: open an issue on that package's GitHub repository.
- HPC account, password, VPN, or cluster problems that are not about our code: email RSPH IT at help@sph.emory.edu, starting the subject line with "RSPH HPC cluster:" (see [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help#getting-help]]).
- Something on this wiki is wrong or unclear: fix it or tell us (see [[Contributing to This Wiki|Contributing-to-This-Wiki]]).

## 1. Set up your computer

We write and test all code locally and use the HPC only to run it at scale, so your own computer comes first.

- [[Setting Up Your Computer|Setting-Up-Your-Computer]]: R, RStudio, git, GitHub Desktop, compilers, recommended RStudio settings, and a GitHub personal access token.
- [[Tips for Windows Users|Assorted-Tips-and-Tricks-for-Windows-Users]]

## 2. Learn EpiModel

If you are new to network modeling, start here before your first project.

- [EpiModel](https://www.epimodel.org/): the platform home page, with a learning pathway for building network models.
- [Network Modeling for Epidemics](https://epimodel.github.io/sismid/): our short-course materials, with lectures and labs.
- [EpiModel documentation](https://epimodel.github.io/EpiModel/): function reference and [vignettes](https://epimodel.github.io/EpiModel/articles/) on parameters, network objects, and custom attributes.
- [EpiModel Gallery](https://epimodel.github.io/EpiModel-Gallery/): worked examples of custom models.
- [The EpiModel paper](https://doi.org/10.18637/jss.v084.i08) (Journal of Statistical Software, 2018) and [EpiModel in the scientific literature](https://github.com/EpiModel/EpiModel/wiki/EpiModel-in-the-Scientific-Literature).

### TERGM

Our network models are temporal exponential-family random graph models (TERGMs), fit with `netest()` and checked with `netdx()`. For background on ERGMs, TERGMs, and model formulas, see the course chapters on [ERGMs](https://epimodel.github.io/sismid/2_stat_models_theory/mod2-ERGM.html), [TERGMs](https://epimodel.github.io/sismid/2_stat_models_theory/mod2-TERGM.html), [estimation](https://epimodel.github.io/sismid/3_stat_models_practice/mod3.1-estimation.html), and [parameterization from egocentric data](https://epimodel.github.io/sismid/6_param/mod6-Intro.html).

## 3. Start your first applied project

1. [[Applied Modeling Project Structure|Applied-Modeling-Project-Structure]]: the project repository, your EpiModelHIV-p branch, and what happens on your computer, on GitHub, and on the HPC.
2. [[Getting Started with EpiModelHIV|Getting-Started-with-EpiModelHIV]]: create your project from the Template, run a first model, create your EpiModelHIV-p branch, and open your pull request.
3. The [EpiModelHIV-Template README](https://github.com/EpiModel/EpiModelHIV-Template#setup): the step-by-step setup and the four project chapters (networks, model development, calibration, interventions).
4. [[Using renv for Reproducible R Environments|Using-renv-for-Reproducible-R-Environments]]: how each project keeps its own package versions, on your computer and on the HPC.

### ARTnetData

Our HIV models are parameterized from the ARTnet study. The data are in the private `ARTnetData` package. To get access, email Sam to request the ARTnet data use agreement; once it is signed, you are given access on GitHub. Details are in the [ARTnet README](https://github.com/EpiModel/ARTnet#data-use-agreement). Without access, installing a project's packages fails with an error about ARTnetData.

EpiModelCOVID projects use the same two-repository pattern, with EpiModelCOVID as the software repository. There is no separate tutorial; ask Sam for a current example project.

## 4. Develop model code

- [[Writing and Debugging EpiModel Code|Writing-and-Debugging-EpiModel-Code]]
- [[Diagnostic of an EpiModel Module|Diagnostic-of-an-EpiModel-Module]]
- [[EpiModelHIV Code Conventions|EpiModelHIV-‐-code-conventions]]
- [[Adding Parameters, Attributes, and Modules to EpiModelHIV|EpiModelHIV-‐-New-Parameters-and-Attributes]]

## 5. Use the HPC

### HPC setup

Read these in order. Never run R or any computation on the login node.

1. [[Registering for and Logging in to the HPC|Registering-for-and-logging-in-to-HPC]]
2. [[Setting Up Your HPC Environment|Setting-up-your-HPC-environment]]: SSH keys, the `ssh sph` shortcut, and aliases.
3. [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help]]: cluster policies, where to put files, quotas, and backups.
4. [[Working with Files on the HPC|Working-with-files-on-the-HPC]]
5. [[Using Git on the HPC|Using-Git-on-the-HPC]]
6. [[Using R via Spack on the HPC|Using-R-via-Spack-on-the-HPC]]

### Slurm basics

All work on the cluster runs through the Slurm scheduler. Our projects generate their jobs with slurmworkflow (next section), but every HPC user should first learn to run R through plain Slurm: interactive sessions with `srun`, batch jobs with `sbatch`, including passing parameters to a script, and checking and canceling jobs with `squeue` and `scancel`.

7. [[Running R Interactively with srun|Running-R-interactively-with-srun]]: partitions, resource requests, and an interactive session.
8. [[Running R Batch Jobs with sbatch|Running-R-with-a-batch-job-with-sbatch]]: job scripts, job arrays, and passing parameters with `--export`. The [sbatchExample](https://github.com/EpiModel/EpiModeling/tree/main/sbatchExample) folder in the EpiModeling repository has the complete example.
9. [[Monitoring and Managing Slurm Jobs|Monitoring-and-Managing-Slurm-Jobs]]

### slurmworkflow

Project jobs are generated on your computer with `slurmworkflow` and `EpiModelHPC`, copied to the cluster, and started there.

10. [[Running Project Workflows on the HPC|Running-Project-Workflows-on-the-HPC]]: build, deploy, monitor, and download a workflow.
11. [[Running Network Models with Checkpoints|Running-network-models-with-checkpoints]]

Background: the [slurmworkflow documentation](https://epimodel.github.io/slurmworkflow/) and the EpiModelHPC article [Using slurmworkflow with EpiModel](https://epimodel.github.io/EpiModelHPC/articles/epimodelhiv-slurmworkflow.html).

## 6. Calibrate and analyze

1. [[Calibrating a Model|Calibrating-a-Model]]: targets, ballpark runs, and automated calibration with swfcalib.
2. [[Making a Restart Point|Making-a-Restart-Point]]: the saved burn-in that calibration and intervention runs start from, and when to make a new one.
3. [[Programmatically Defining Scenarios|Programmatically-Defining-Scenarios]]
4. [[Processing Intervention Results|Processing-Intervention-Results]]: outcomes, infections averted, and formatted tables.

The Template's [calibration guide](https://github.com/EpiModel/EpiModelHIV-Template/blob/HEAD/R/C-calibration/README.md) lists every file in chapter C, and the [swfcalib documentation](https://epimodel.github.io/swfcalib/articles/swfcalib.html) explains the package.

## 7. Publish

- [[Publishing Project Code|Publishing-Project-Code]]

## 8. Admin notes

For the people who maintain the lab's shared HPC setup and this wiki. You do not need these to do your research.

- [[HPC Admin Notes|HPC-Admin-Notes]]
- [[Contributing to This Wiki|Contributing-to-This-Wiki]]
