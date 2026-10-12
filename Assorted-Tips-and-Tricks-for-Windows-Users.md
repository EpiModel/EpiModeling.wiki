Who this is for: lab members working on a Windows computer. Before you start: [[Setting Up Your Computer|Setting-Up-Your-Computer]].

Most of the lab works on Macs, and these tips have not all been tested on a Windows computer. If something here does not work as written, post the command and the error in `#coding-help` on the lab Slack so we can fix this page.

## Rtools and R Package Compilation

Installing R packages from source (any package that includes C or C++ code, which includes our GitHub packages and many packages that `renv` restores) requires [Rtools](https://cran.r-project.org/bin/windows/Rtools/) on Windows. The Rtools version must match your R version: as of October 2026, Rtools45 covers R 4.5 and R 4.6. When you install a new minor version of R, check whether it needs a new Rtools. To check that you can compile R packages, run:

```r
install.packages("ergm", type = "source")
```

If that installs without error, you are set.

## SSH in the RStudio terminal

If `ssh` fails with `ssh_askpass: posix_spawnp: No such file or directory`, clear the `DISPLAY` variable in that terminal and try again. The command depends on your terminal's shell:

- Command Prompt: `set DISPLAY=`
- PowerShell: `Remove-Item Env:DISPLAY -ErrorAction SilentlyContinue`
- Git Bash: `unset DISPLAY`

The error only happens when `ssh` needs to ask for a password, so it usually goes away once your SSH key is set up (see [[Setting Up Your HPC Environment|Setting-up-your-HPC-environment#connecting-to-the-hpc-with-an-ssh-key]]). You choose the shell for new RStudio terminals under Tools > Global Options > Terminal > "New terminals open with"; the HPC pages use PowerShell.

## Line endings in scripts

Windows ends lines in text files with `\r\n`, Linux with `\n`. `sbatch` refuses scripts with Windows line endings (`Batch script contains DOS line breaks`). Set RStudio to save with Linux line endings: Tools > Global Options > Code > Saving > Line ending conversion: Posix (LF). To fix a file already on the HPC, run `dos2unix <file>` there.

## Show file extensions

By default, File Explorer hides file extensions, so a file you save as `config` may really be `config.txt`, and programs that look for `config` will not find it. Turn extensions on: in Windows 11, View > Show > File name extensions; in Windows 10, tick "File name extensions" on the View tab.

## Paths on Windows

Windows paths use backslashes (`C:\Users\<you>\project1`), while paths on the HPC always use forward slashes. In a command that copies files to the HPC, each side keeps its own style, for example from PowerShell:

```powershell
scp -r workflows\interventions sph:/projects/epimodel/<netid>/<Project>/workflows/
```

## Where `~` points on Windows

In R on Windows, `~` is your Documents folder (`C:\Users\<you>\Documents`), so `~/GitHub/EpiModelHIV-p` means `C:\Users\<you>\Documents\GitHub\EpiModelHIV-p`, and `usethis::edit_r_environ()` edits `Documents\.Renviron`. In PowerShell, `~` is `C:\Users\<you>`. Keep this in mind when a command refers to `~/.Renviron` or `~/.ssh`: the SSH files live in `C:\Users\<you>\.ssh`, not in Documents.
