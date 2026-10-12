Who this is for: anyone who has just logged in to the HPC for the first time. Before you start: finish [[Registering for and Logging in to the HPC|Registering-for-and-logging-in-to-HPC]].

## Getting familiar with the command line

On the HPC you work almost entirely at a command line. If that is new to you, these are good introductions:

- [The Linux Command Line](https://www.linuxcommand.org/tlcl.php), a free book recommended by RSPH IT. The first few chapters are enough to start.
- [Ubuntu's guide to the command line](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview)
- RSPH IT's [Getting Started](https://scholarblogs.emory.edu/rsph-hpc/getting-started/) and [Basic Linux Commands](https://scholarblogs.emory.edu/rsph-hpc/basic-linux-commands/) pages

A few tips:

- The Up and Down arrows step through commands you typed before.
- The Tab key completes command names and file paths. Press it twice to list the possible completions.
- Ctrl+R searches your command history: type a few characters and the last matching command appears. Press Ctrl+R again to cycle through older matches.

## Connecting to the HPC with an SSH key

An SSH key lets you log in without typing your password every time. You make a key pair on your own computer and copy the public half to the HPC. Do this once on each computer you use.

### Mac

In a terminal on your computer (not logged in to the HPC), replacing `<netid>` with your NetID:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "<netid>@emory.edu" -f ~/.ssh/emory-hpc-key
```

Press Enter twice to skip the passphrase. This makes `~/.ssh/emory-hpc-key` (your private key; never share or copy it) and `~/.ssh/emory-hpc-key.pub` (the public key). Copy the public key to the HPC; this asks for your HPC password one last time:

```bash
ssh-copy-id -i ~/.ssh/emory-hpc-key.pub <netid>@clogin01.sph.emory.edu
```

### Windows

Windows 10 and 11 include SSH. These commands are for PowerShell; in RStudio, choose it under Tools > Global Options > Terminal > "New terminals open with". Replace `<netid>` with your NetID:

```powershell
mkdir -Force "$env:USERPROFILE\.ssh"
ssh-keygen -t ed25519 -C "<netid>@emory.edu" -f "$env:USERPROFILE\.ssh\emory-hpc-key"
```

Press Enter twice to skip the passphrase. Windows has no `ssh-copy-id`, so copy the public key over and add it by hand. On your computer (this asks for your HPC password):

```powershell
scp "$env:USERPROFILE\.ssh\emory-hpc-key.pub" <netid>@clogin01.sph.emory.edu:
```

Then log in to the HPC with your password and run:

```bash
cat ~/emory-hpc-key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
rm ~/emory-hpc-key.pub
exit
```

The HPC creates `~/.ssh/authorized_keys` for you the first time you log in.

The Windows steps have not been tested on a Windows computer. If something does not work as written, post in `#coding-help` on the lab Slack so we can fix this page.

### Test the key

```bash
ssh -i ~/.ssh/emory-hpc-key <netid>@clogin01.sph.emory.edu
```

In PowerShell, use `-i "$env:USERPROFILE\.ssh\emory-hpc-key"`. You should be logged in with no password prompt. The `-i` option tells `ssh` which key file to use.

## Setting up an SSH config file

A config file lets you type `ssh sph` instead of the full command, and lets `scp` and `rsync` use `sph:` as the HPC address. The rest of this wiki assumes you have it. The file is `~/.ssh/config` on a Mac and `C:\Users\<you>\.ssh\config` on Windows. If it already exists, add the block below to it. To create it, use RStudio (File > New File > Text File) and save it in that folder as `config`, with no extension. On Windows, turn on file name extensions in File Explorer to check it was not saved as `config.txt`.

On a Mac, replacing `<netid>`:

```text
Host sph
    HostName clogin01.sph.emory.edu
    User <netid>
    IdentityFile ~/.ssh/emory-hpc-key
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 6
    Compression yes
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

The `ServerAlive` lines keep the connection alive through short VPN interruptions. The `Control` lines let a second `ssh` or `scp` reuse an open connection so it starts instantly. If a connection ever hangs after the VPN drops, run `ssh -O exit sph`.

On Windows, use the same block without the last three lines (Windows SSH does not support `ControlMaster`):

```text
Host sph
    HostName clogin01.sph.emory.edu
    User <netid>
    IdentityFile ~/.ssh/emory-hpc-key
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 6
    Compression yes
```

Now you can log in with:

```bash
ssh sph
```

## Shell aliases

An alias is a short name for a longer command; type `alias` on the HPC to see yours. These are useful to start with:

```bash
alias myq='squeue -u $USER'
alias epinodes='sinfo -p epimodel,CIDMATH -o "%P %D %C"'
alias lspack='. /projects/epimodel/spack/share/spack/setup-env.sh'
alias lr='lspack; spack unload -a; spack load r@4.6.1'
```

`myq` lists your jobs; `epinodes` shows allocated and idle CPUs on our partitions; `lspack` and `lr` load Spack and R without starting R (see [[Using R via Spack on the HPC|Using-R-via-Spack-on-the-HPC]]). Anything you type over and over is a good candidate for an alias.

Aliases go in `~/.bashrc`, which is read each time you log in. Open it with the `nano` editor:

```bash
nano ~/.bashrc
```

Move to the bottom with the arrow keys, paste the alias lines, save with Ctrl+O and Enter, and exit with Ctrl+X. Leave the lines already in the file alone (one of them sets up the SSH key the cluster uses between its own nodes). To use the new aliases right away:

```bash
source ~/.bashrc
```

Next: [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help]].
