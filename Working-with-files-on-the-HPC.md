Who this is for: anyone moving files around on the HPC or between the HPC and their own computer. Before you start: set up the `sph` shortcut in [[Setting Up Your HPC Environment|Setting-up-your-HPC-environment#setting-up-an-ssh-config-file]]. If you have not, replace `sph` below with `<netid>@clogin01.sph.emory.edu`.

## Code by git, data by copying

We move the two kinds of files in different ways:

- **Code** travels through GitHub. Commit and push from your computer, then `git pull` on the HPC (see [[Using Git on the HPC|Using-Git-on-the-HPC]]). Do not copy code files with `scp`, and never `rsync` over a `.git` folder.
- **Data and results** (files your `.gitignore` excludes, such as fitted networks and simulation output) travel with `scp` or `rsync`, described below.

## Listing files

`ls` lists the files in a folder. To show sizes in readable units and include hidden files (those starting with `.`):

```bash
ls -lah
```

To list another folder, put its path at the end:

```bash
ls -lah /projects/epimodel/<netid>
```

To check on a running job, use `squeue --me` and read its log, not repeated listings of a large output folder, which load the shared file system (see [[HPC Rules, Storage, and Getting Help|HPC-Rules-Storage-and-Getting-Help#be-gentle-with-shared-storage]]).

## Copying files within the HPC

To copy a file from one folder on the HPC to another, use `cp`; add `-r` to copy a folder:

```bash
cp /oldpath/filename /newpath/filename
cp -r /oldpath/folder /newpath/
```

To move a file, use `mv` instead. `mv` also renames files:

```bash
mv /oldpath/filename /newpath/filename
```

## Copying files between the HPC and your computer

Run these in a terminal on your own computer, not one logged in to the HPC. We recommend keeping one terminal logged in to the HPC and another local one, as described in [[Registering for and Logging in to the HPC|Registering-for-and-logging-in-to-HPC#logging-in-to-the-hpc]].

### scp

`scp` (secure copy) works like `cp`, with `sph:` in front of the HPC path. From the HPC to your computer:

```bash
scp sph:/projects/epimodel/<netid>/project1/file.rds ~/project1/
```

From your computer to the HPC:

```bash
scp ~/project1/file.rds sph:/projects/epimodel/<netid>/project1/
```

To copy a whole folder, add `-r`:

```bash
scp -r sph:/projects/epimodel/<netid>/project1/data/run/ ~/project1/data/
```

On Windows, paths on your own computer use backslashes (`C:\Users\<you>\project1`), but HPC paths always use forward slashes.

### rsync (Mac and Linux)

`rsync` copies only files that are new or changed, so it is faster than `scp` for refreshing a folder of results. Macs include it; Windows does not.

```bash
rsync -av sph:/projects/epimodel/<netid>/project1/data/run/ ~/project1/data/run/
```

The trailing slashes matter: `data/run/` means "the contents of `run`", while `data/run` (no slash) copies the folder itself into the destination, giving `data/run/run`. Before a large copy, do a dry run with `-n`, which lists what would be copied without copying it:

```bash
rsync -avn sph:/projects/epimodel/<netid>/project1/data/run/ ~/project1/data/run/
```

## Graphical file transfer

We recommend learning the command line, but graphical programs can help with moving files. [FileZilla](https://wiki.filezilla-project.org/Documentation) works on Mac and Windows; [WinSCP](https://winscp.net/) (Windows) and [Cyberduck](https://cyberduck.io/) (Mac and Windows) are alternatives. Connect with these settings:

- Protocol: SFTP
- Host: `clogin01.sph.emory.edu`
- Port: 22
- User: your NetID
- Key file: the private key you made in [[Setting Up Your HPC Environment|Setting-up-your-HPC-environment#connecting-to-the-hpc-with-an-ssh-key]] (`emory-hpc-key`)

Next: [[Using Git on the HPC|Using-Git-on-the-HPC]].
