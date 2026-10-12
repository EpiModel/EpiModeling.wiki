Who this is for: new lab members who need an account on the Emory RSPH high-performance computing (HPC) cluster. Before you start: you need an Emory NetID. Start the account request early, since it can take a few days.

## Initial access requests

1. Email Sam (samuel.m.jenness@emory.edu) to request HPC access, and include your Emory NetID. Sam will ask RSPH IT (help@sph.emory.edu) to create your account and add you to the `epimodel` group. This usually takes a day or two.

2. RSPH IT will send you a welcome email with your initial password. RSPH IT maintains the official [HPC Getting Started Guide](https://github.com/RSPH-HPC/Documentation/blob/master/HPC%20Getting%20Started%20Guide%20V.2.0.pdf) (V2.0, revised 11/3/23; newer versions will appear in the [RSPH-HPC/Documentation](https://github.com/RSPH-HPC/Documentation) repository). It is the reference for cluster policies, which you agree to by using the cluster, so read its "Important Cluster Policies" section (pages 3 and 4) once. The rest of the guide covers general Linux and Slurm use. This wiki adds how our lab works on the cluster, and where the two differ (for example, we load R with Spack instead of `module load R`), follow the wiki. Some details in the guide are out of date; see [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help]].

3. The HPC is only reachable through the Emory VPN. Install the VPN client (the BIG-IP Edge Client, for Mac or Windows) from the [Emory VPN page](https://it.emory.edu/security/vpn.html) and log in to the VPN. Then reply to the IT welcome email to confirm that your VPN connection works. IT will request the extra VPN permission that lets your connection reach the HPC and will tell you when it is done.

Your account is sponsored by Sam and stays active while you are working with the lab. See [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help#leaving-the-lab]] for what to do before you leave.

When you email RSPH IT about the cluster later, start the subject line with "RSPH HPC cluster:" so it reaches the right team.

## Logging in to the HPC

Start your VPN session first: the VPN must be connected to reach the HPC.

You log in from a terminal. In RStudio, open one with Tools > Terminal > New Terminal; other good options are Terminal or iTerm2 on a Mac and PowerShell on Windows. We recommend keeping two terminals open side by side, one on your own computer and one connected to the HPC. In RStudio you can open several terminals and switch between them with the arrows to the left of the Terminal drop-down menu.

<img width="340" alt="RStudio Terminal tab, showing the Terminal drop-down menu and the arrows for switching between open terminals" src="https://user-images.githubusercontent.com/2521570/192573874-ac6b5e6a-2773-4429-a49d-b4017bc0b092.png">

Windows users: if `ssh` fails in the RStudio terminal with a `DISPLAY` error, see [[Tips for Windows Users|Assorted-Tips-and-Tricks-for-Windows-Users#ssh-in-the-rstudio-terminal]].

### First login

In one of the terminals, type:

```bash
ssh <netid>@clogin01.sph.emory.edu
```

replacing `<netid>` with your NetID, in lowercase. The `0` in `clogin01` is a zero. Type the password IT sent you.

On first login you must change that password. The new password must be at least 10 characters and include a lowercase letter, an uppercase letter, a digit, and a punctuation mark. If it is rejected, the system logs you out and you start again.

When you are in, you will see a welcome banner that ends something like this:

```text
High Performance Computing (HPC) Cluster

***  AUTHORIZED USE ONLY ***

-->>>  DO NOT RUN APPLICATIONS ON THE LOGIN NODE <<<---
       Please submit ALL computations, including small
       interactive ones, to compute nodes.

[<netid>@clogin01 ~]$
```

You are now on the login node, `clogin01`. Take the banner at its word: the login node is only for logging in, moving files, running `git`, and submitting and checking jobs. Never run R there, even briefly. All computation goes to a compute node through Slurm, which later pages cover. [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help]] explains why.

### Your home directory and the lab folder

You start in your home directory, `/home/<netid>`. It has a 25 GB quota (check with `pan_quota`). Other HPC users can read files in home directories, so do not keep data or anything secret there without restricting it.

Keep project work in our group directory, `/projects/epimodel`, which only lab members can read. Make your own folder there, named with your NetID:

```bash
mkdir /projects/epimodel/<netid>
cd /projects/epimodel/<netid>
```

`cd` with no arguments returns to your home directory, and `exit` logs you out.

Next: [[Setting Up Your HPC Environment|Setting-up-your-HPC-environment]], so you can log in with `ssh sph` and no password.
