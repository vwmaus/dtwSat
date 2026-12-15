# Resubmission

This is a resubmission of version 1.0-1. As requested in the review:

* The examples are no longer wrapped in \dontrun{}. The same example is in
  three help pages, `twdtw_knn.stars`, `twdtw_knn_predict.stars`, and
  `plot.twdtw_knn`. The automatic check of our upload on 2026-12-15 reported
  5.3 seconds for the example of `plot.twdtw_knn` on Debian. The second part
  of the example, which shows further options of the model and the
  classification of a data cube that is not in memory, is now in
  \donttest{}. The rest runs in less than 2 seconds on each page in our local
  check with `--as-cran`, and the whole example passes the check with
  `--run-donttest`.

* The parts of the example that need the suggested packages 'mgcv' and
  'tibble' are wrapped in `if (requireNamespace("mgcv", quietly = TRUE)) {}`
  and `if (requireNamespace("tibble", quietly = TRUE)) {}`. 'tibble' is needed
  by `stars::geom_stars()`, which draws the land use map. Without these
  packages, the rest of the example runs, which we checked with
  `_R_CHECK_DEPENDS_ONLY_=true`.

# Test environments

* Local Ubuntu 24.04.5 LTS, R 4.6.2
* GitHub Actions, Ubuntu 26.04.1 LTS, R-devel (2026-12-13 r91077)
* GitHub Actions, Ubuntu 26.04.1 LTS, R 4.6.2
* GitHub Actions, Ubuntu 26.04.1 LTS, R 4.5.3
* GitHub Actions, macOS Tahoe 26.7.3 (arm64), R 4.6.2
* GitHub Actions, Windows Server 2022, R 4.6.2

All environments used 'twdtw' 1.1-0 from CRAN.

# REVIEWS

## v1.0-1

This is a resubmission of an archived package. 'dtwSat' 1.0.0 was archived on
2023-10-31 as check problems were not corrected in time.

* The check problem was a segmentation fault in the tests
  (<https://cran-archive.r-project.org/web/checks/2023/2023-10-31_check_results_dtwSat.html>).
  It was caused by a memory error in the package 'twdtw', which is fixed in
  'twdtw' 1.1-0. This version requires 'twdtw' (>= 1.1-0). We reproduced the
  segmentation fault with 'twdtw' 1.0-1, and it does not occur with 'twdtw' 1.1-0.

* Improves flexibility for user defined smoothing models. The arguments `formula`
  and `sampling_freq` of `twdtw_knn1()` were replaced by `resampling_fun` and
  `resampling_freq`, and 'mgcv' is now a suggested package.

* The k-nearest neighbour model and its `predict()` method are now in the
  package 'twdtw' (>= 1.1-0), for any time series. 'dtwSat' adds the methods
  for data cubes: `twdtw_knn()` takes the time series of the training samples
  from a 'stars' data cube, and `predict()` returns the land use map.
  `predict()` can classify with more than one nearest neighbour (argument
  `k`). The class of the model was therefore renamed from `twdtw_knn1` to
  `twdtw_knn`. `twdtw_knn1()` is deprecated and calls `twdtw_knn()`, and the
  methods for the class `twdtw_knn1` remain for models created with version
  1.0.0.

* Fixes the use of the start and end dates of the training samples and the order
  of the observations of the temporal patterns. NEWS.md lists all changes.

* The tests now check the results. The test file of version 1.0.0 ran the
  examples without expectations.

* R CMD check results: there were no ERRORs, WARNINGs, or NOTEs on GitHub
  Actions. The local check with `--as-cran` returned 1 NOTE, 'New submission'
  and 'Package was archived on CRAN', because this is a resubmission of an
  archived package.

* The words KNN, TWDTW, phenological, and 'Maus et al.' in the DESCRIPTION are
  spelled correctly.

* There are no reverse dependencies on CRAN.

## v1.0.0

* Major release that removes obsolete dependencies, such as raster, rgdal, and sp.

* Substantially reduced the number of dependencies.

* Introduced sf and stars for spatial data handling.

* Provided a workflow compatible with other image classification workflows.




## v0.2.8

* Fixes errors from https://cran.r-project.org/web/checks/check_results_dtwSat.html

* Speed improvements

## v0.2.7

* Fixes error in cost TWDTW weighting function

* Drop support to parallel processing

* Drop projection method for twdtwRaster class as it was used only internally 

* Fixes errors from https://cran.r-project.org/web/checks/check_results_dtwSat.html

## v0.2.6

* Fixes warnings from https://cran.r-project.org/web/checks/check_results_dtwSat.html

## v0.2.5

* The DOI in the CITATION is for a new JSS publication that will be registered after publication on CRAN.

## v0.2.4

## v0.2.3

* Fix check error 
   checking re-building of vignette outputs ... [1s/1s] WARNING 
   Error in re-building vignettes: 
   ... 

## v0.2.2

## v0.2.1

* Fix Solaris installation errors. 
    Replacing the GNU extension ISNAN with pure Fortran code to check for NAN. 

## v0.2.0

* Single quote software names in the Descriptoin.
  
    - Using dtwSat the user 
    + Using 'dtwSat' the user 

* Please reduce to < 5 MB, I do not believe this is not possible. 
  
    gdal_translate COMPRESS=DEFLATE reduced the size of the tiff files. 
  
* build_win() latex compilation error: 

I have successfully built and compiled the latex of the vignette using a personal Windows machine. However, 'build_win' gives an error while compiling the latex of vignette. The error message given by the server is unclear to me:

    * checking re-building of vignette outputs ... WARNING

    Error in re-building vignettes:

    ...

    Error: processing vignette 'applying_twdtw.Rmd' failed with diagnostics:

    Failed to compile applying_twdtw.tex.

    Execution halted





There were no ERRORs or WARNINGs. 

There was 1 NOTE:

* checking installed package size ... NOTE
  installed size is  7.3Mb
  sub-directories of 1Mb or more:
    lucc_MT   6.1Mb

  This version includes 'tif' files used to reproduce the examples in the vignette and documentation. The data set is the smallest that is still meaningful for a spatiotemporal analysis of land cover changes. This examples and data sets are crutial for the user to learn how to use the package. 

* Optimization 
 
  + Fortran code for optimization. 

## v0.1.0

* authors / copyright holder

  - C code removed from the package 
 
* checking R code for possible problems ... NOTE
plotCostMatrix: no visible global function definition for 'gray.colors'

  + importFrom("grDevices", "gray.colors") added to NAMESPACE

* DESCRIPTION file

  - Description: The dtwSat provides ...
  + Description: Provides ...

* Functions documentation 

  General review in the documentation.


## R CMD check --as-cran results
There were no ERRORs or WARNINGs. 

There was 1 NOTE:

* checking CRAN incoming feasibility ... NOTE
  Maintainer: 'Victor Maus <vwmaus1@gmail.com>'
  New submission

  This is my first submission.
