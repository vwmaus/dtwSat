# Plot the temporal patterns of a twdtw_knn model

This function visualizes the temporal patterns of a `"twdtw_knn"` model.
It produces a multi-faceted plot, where each facet has the temporal
patterns of a label of the model. Within each facet, different bands or
indices (attributes) are plotted as distinct lines, differentiated by
color.

## Usage

``` r
# S3 method for class 'twdtw_knn'
plot(x, bands = NULL, ...)

# S3 method for class 'twdtw_knn1'
plot(x, bands = NULL, ...)
```

## Arguments

- x:

  A model of class `"twdtw_knn"`, created by
  [twdtw_knn](http://r-spatial.github.io/dtwSat/reference/twdtw_knn.stars.md)
  or by [twdtw_knn](https://rdrr.io/pkg/twdtw/man/twdtw_knn.html).
  Models of class `"twdtw_knn1"`, created with earlier versions of the
  package, are plotted in the same way.

- bands:

  A character vector specifying the bands or indices to plot. If NULL
  (default), all available bands or indices in the data will be plotted.

- ...:

  Additional arguments passed to
  [`ggplot`](https://ggplot2.tidyverse.org/reference/ggplot.html).
  Currently not used.

## Value

A [`ggplot`](https://ggplot2.tidyverse.org/reference/ggplot.html) object
displaying the temporal patterns.

## See also

[twdtw_knn](http://r-spatial.github.io/dtwSat/reference/twdtw_knn.stars.md)

## Examples

``` r
# Read training samples
samples_path <-
  system.file("mato_grosso_brazil/samples.gpkg", package = "dtwSat")

samples <- st_read(samples_path, quiet = TRUE)

# Get satellite image time series files
tif_path <- system.file("mato_grosso_brazil", package = "dtwSat")
tif_files <- dir(tif_path, pattern = "\\.tif$", full.names = TRUE)

# Get acquisition dates from the file names
tif_names <- basename(tif_files)
acquisition_date <- regmatches(tif_names, regexpr("[0-9]{8}", tif_names))
acquisition_date <- as.Date(acquisition_date, format = "%Y%m%d")

# Create a 3D datacube
dc <- read_stars(tif_files,
                 proxy = FALSE,
                 along = list(time = acquisition_date),
                 RasterIO = list(bands = 1:6))
dc <- st_set_dimensions(dc, 3, c("EVI", "NDVI", "RED", "BLUE", "NIR", "MIR"))
dc <- split(dc, c("band"))

# Create a model with one temporal pattern for each label, smoothed with
# a generalized additive model of the package mgcv
if (requireNamespace("mgcv", quietly = TRUE)) {

  m <- twdtw_knn(
   x = dc,
   y = samples,
   resampling_fun = function(data) mgcv::gam(y ~ s(x), data = data),
   cycle_length = 'year',
   time_scale = 'day',
   time_weight = c(steepness = 0.1, midpoint = 50))

  print(m)

  # Visualize model patterns
  print(plot(m))

  # Classify satellite images
  print(system.time(lu <- predict(m, newdata = dc)))

  # Visualise land use classification. geom_stars() of the package stars
  # needs the package tibble
  if (requireNamespace("tibble", quietly = TRUE)) {
    print(ggplot() +
            geom_stars(data = lu["prediction"]) +
            theme_minimal())
  }

}
#> 
#> Model of class 'twdtw_knn'
#> ----------------------------
#> Call:
#> twdtw_knn(x = dc, y = samples, time_weight = c(steepness = 0.1, midpoint = 50), cycle_length = "year", 
#>     time_scale = "day", resampling_fun = function(data) mgcv::gam(y ~ s(x), data = data))
#> 
#> Data:
#>   5 temporal patterns, one for each label created with 'resampling_fun'
#>   Bands: EVI, NDVI, RED, BLUE, NIR, MIR 
#> 
#>           label patterns observations       from         to
#>   Cotton-fallow        1           23 1970-09-14 1971-08-29
#>          Forest        1           23 1970-09-14 1971-08-29
#>  Soybean-cotton        1           23 1970-09-14 1971-08-29
#>   Soybean-maize        1           23 1970-09-14 1971-08-29
#>  Soybean-millet        1           23 1970-09-14 1971-08-29
#> 
#> Root Mean Squared Error (RMSE) of smooth models:
#>      Cotton-fallow     Forest Soybean-cotton Soybean-millet Soybean-maize
#> EVI     0.07136100 0.07548927     0.09837789     0.08226513    0.07525433
#> NDVI    0.06365170 0.07833016     0.08682990     0.09166950    0.07688487
#> RED     0.02652048 0.01965245     0.02423174     0.02349431    0.02919917
#> BLUE    0.03433816 0.02759463     0.02846576     0.02259862    0.03894198
#> NIR     0.06386263 0.04957903     0.06525658     0.05132751    0.05900557
#> MIR     0.03972322 0.03681205     0.03498298     0.04140825    0.03800280
#> 
#> TWDTW Arguments:
#>  - time_weight: c(steepness=0.1, midpoint=50)
#>  - cycle_length: year
#>  - time_scale: day
#>  - origin: NULL
#>  - max_elapsed: Inf

#>    user  system elapsed 
#>   0.015   0.000   0.015 


# \donttest{
# Create a model with a custom resampling function:
# the mean of the samples on each date
m <- twdtw_knn(x = dc,
 y = samples,
 resampling_fun = function(data) lm(y ~ factor(x), data = data),
 cycle_length = 'year',
 time_scale = 'day',
 time_weight = c(steepness = 0.1, midpoint = 50))

plot(m)


# Create a model that keeps the time series of all samples
# and classify with the three nearest samples
m <- twdtw_knn(x = dc,
 y = samples,
 cycle_length = 'year',
 time_scale = 'day',
 time_weight = c(steepness = 0.1, midpoint = 50))

lu <- predict(m, newdata = dc, k = 3)

# The share of the votes of each label among the three nearest samples
lu_share <- predict(m, newdata = dc, k = 3, type = "prob")

# A data cube that does not fit in memory: a stars proxy object, which reads the
# images when their values are needed. The files have seven bands. The first six
# are selected after split(), and not with the argument RasterIO
dc_proxy <- read_stars(tif_files, proxy = TRUE, along = "time")
dc_proxy <- st_set_dimensions(dc_proxy, "time", values = acquisition_date)
dc_proxy <- st_set_dimensions(dc_proxy, "band",
                              values = c("EVI", "NDVI", "RED", "BLUE", "NIR", "MIR", "B7"))
dc_proxy <- split(dc_proxy, c("band"))[1:6]

# The model reads the rows of the images that have samples
if (requireNamespace("mgcv", quietly = TRUE)) {

  m <- twdtw_knn(x = dc_proxy,
   y = samples,
   resampling_fun = function(data) mgcv::gam(y ~ s(x), data = data),
   cycle_length = 'year',
   time_scale = 'day',
   time_weight = c(steepness = 0.1, midpoint = 50))

  # The images are read and classified in blocks of 10 rows
  lu <- predict(m, newdata = dc_proxy, chunk_size = 10)

}
# }
```
