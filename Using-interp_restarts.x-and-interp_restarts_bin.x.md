# Overview
The FV3 GridComp repository contains two executables that are used to regrid GEOS restarts on the cubed-sphere to a different cubed-sphere resolution. The first, interp_restarts.x regrids GEOS NetCDF restarts, and the second, interp_restarts_bin.x regrids GEOS binary restarts. In addition in one, interp_restart_bin.x also supports regridding restarts on a lat-lon grid to the cubed-sphere.

These are specialized tools that's sole purpose is to regrid GEOS restarts. They are not meant to be a general purpose tool nor should any attempt be made to use them as such. They must must be used with a minimum set of restarts, namely an fvcore_interanal_rst and a moist_internal_rst which are treated specially. In addition because the binary restarts have no metadata there are additional restrictions, for example, any additional restarts supplied must only contain 3D variables and they must all be on center locations.

Both of these can regrid both horizontally as well as to a different number of atmospheric levels. In addition they require the topography of the input and output grids. This is necessary as even if the number of levels does not change, they are still vertically remapped to take into account topography changes.

# Using interp_restarts.x
