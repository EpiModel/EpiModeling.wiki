### Rtools and R Package Compilation

Compiling R packages (those that include any lower-level code like C/C++) requires installation of [Rtools](https://cran.r-project.org/bin/windows/Rtools/) on Windows. The version of Rtools is specific to the version of R, so if you have a new version of R installed, also install a version of Rtools. To check that you can compile R packages correctly, try running:

```r
install.packages("ergm", type = "source")
```

If that installs without error, you should be good to go. 


### SSH / SCP

before running anything SSH related, be sure that the following line have been run in the terminal you are using:

```sh
set DISPLAY=
```