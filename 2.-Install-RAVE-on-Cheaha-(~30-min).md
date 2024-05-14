## Create `rave-cheaha` project using RStudio builtin wizard

> This section only needs to run once. If you have RAVE installed, please skip this section.

Launch RStudio server on Cheaha (if you haven't done so, check the [previous section](https://github.com/rave-ieeg/rave-cheaha/wiki/Launch-RStudio-Server-on-Cheaha).

* On the up-right of the screen, click on `Project (None) > New Project...`

<img width="200" src="https://github.com/rave-ieeg/rave-cheaha/assets/8163576/2fe3ea8e-4b65-4397-8360-bba14de18c35">


* Choose `Version Control` in the pop-up menu, then choose `Git`
* Next, enter the following URL into `Repository URL`. Make sure the directory name is `rave-cheaha` and you are creating the project as subdirectory of `~` (your home directory)

```
https://github.com/rave-ieeg/rave-cheaha/
```

<img width="60%" src="https://github.com/rave-ieeg/rave-cheaha/assets/8163576/3f0058ff-2b21-4f00-a9f7-412dde857e4a">


* Click on `Create` button. An isolated environment will be created for RAVE. Upon successfully creating the project, RStudio will restart and you will see the following messages:

<img width="60%" src="https://github.com/rave-ieeg/rave-cheaha/assets/8163576/d77c61ec-15d9-4472-be6b-06f70421360b">


## Install & Configure RAVE

Open up `setup.R` from the `Files` panel (usually at bottom-right) and run the script line by line (you can use `ctrl+enter` or `command+return` key to run code in R)

```r
# ---- setup.R ----------------------------------------
# Bootstrap R
source("renv/utils.R")
pkg_install("renv")
renv::restore(prompt = FALSE)

# If you fail at this step, go to `session > Restart R`
#  and wait for R to finish the initialization. 
pak::pak_install_extra()

# Set up R & Python libraries (20-25 min) 
ravemanager::install(python = TRUE)
```

In some cases, this script could fail at `pak::pak_install_extra()`. Simply go to `session > Restart R` (navigation bar) and restart R. The error should go away

## Check RAVE versions

In the console, run 

```r
ravemanager::version_info()
```

The script will tell you the version information

## Update RAVE

Copy-paste the following code into the R console and run to update `ravemanager` first.

```r
renv::update("ravemanager")
renv::activate()
```

Wait until the RStudio sets down, then update `RAVE` via

```r
ravemanager::update_rave()
```

