1) Learn how to import MODIS data.

2) Choose a region/tile of interest to start with.
-Note: We could start by importing Landsat data (since we have code) and generating our phenology scripts for Landsat.  We can then convert to MODIS data once we figure that out.

3) Generate climate data (rainfall/temp extremes, trends) for region of interest.

Other:

Dealing with NaNs - interpolating spatially or temporally - probably interpolate spatially since difference in nearby pixels is likely to be less than difference in time steps.  