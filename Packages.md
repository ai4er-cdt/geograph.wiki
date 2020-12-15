
# `PyTROLL` community  <http://pytroll.github.io/>
 - has a slack channel etc. 

## SatPy. <https://www.youtube.com/watch?v=G-fz8L9xHIs>
  - <https://satpy.readthedocs.io/en/stable/>
  - on `pip`, `conda-forge`
  - Weather satellite data.
  - Works with sentinel etc.
  - Access to geostationary satellites.
  - works with `xarray` and `dask` for performance enhancements.
  - Reads satellite data formats automatically! NetCDF, HDF5, custom-binary etc.
    - use Scene object to specify format of data and turn the data into a `xarray.Dataarray`.
  - Make RGB composites using various bands by assigning attributes to different satellite bands. 
    - Correct angle of the sun etc.
 - `dask` makes all of these amazing things work on your laptop without hitting your memory limits (but think about your chunk sizes for optimal performance).
 - Resample object to preprocess after applying Scene.
 - Can read satellite data in 5 lines of code :).
 - Can also make a movie in a few lines.
 - Or use `cartopy` to make nice plots.


# A beginners tutorial using Rasterio.

Video:
<https://www.youtube.com/watch?v=j15MryznWn4>

Github:
<https://github.com/sarasafavi/remote-sensing-with-python>

Resolutions:
 - Spatial resolution: ground area per pixel.
 - Temporal resolution: frequency between image captures.
 - Spectral resolution: number of spectral bands measured.
- Radiometric resolution: bit depth of pixel values.

OpenCV doesn’t work well with geospatial data.

GDAL
  - Extensive library for reading and writing both raster and vector geospatial data.
 
PROJ4 or PROJ5
 - <https://proj.org//>
 - Used to transform between spaces in Python.

Rasterio
 - <https://rasterio.readthedocs.io/en/latest/>
 - Read and write geospatial raster data represented by N-dimensional arrays.
 - Clip it, reproject it.
 - Seems to work well with Google Earth Engine.
 - Google Earth Engine is quite generous about providing more storage.


  