# Project
1) Learn how to import MODIS data.
-Note: Talk to someone who is more familiar with MODIS data and products?
Do we want to start with a derived product such as EVI/NDVI?  Or start from processed data and calculate our own?  (jbw - I'd prefer to start from the processed data with individual bands.)

2) Choose a region/tile of interest to start with.
-Note: We could start by importing Landsat data (since we have code) and generating our phenology scripts for Landsat.  We can then convert to MODIS data once we figure that out.

3) Generate climate data (rainfall/temp extremes, trends) for region of interest.

Other:

Dealing with NaNs - interpolating spatially or temporally - probably interpolate spatially since difference in nearby pixels is likely to be less than difference in time steps. 

# Technical
1) Set up individual branches for working on our code.