#####Running list of notes/steps to replicate the Uganda analysis conducted in ArcGIS.
  
**Creating Raster Mask**
* Load the administrative boundaries
* Load in LSMS jittered (or unjittered) GPS data
* Create a 50 KM buffer around each household
* Create a clipped version of that admin boundaries removing the major lakes (Victoria & Albert)
* Clip the buffered LSMS layer with the administrative boundaries
* When kriging be sure to adjust the Environment Settings (```Environment Settings -> Raster Analysis -> Mask```) to apply the raster mask.  

**Empirical Bayesian Kriging  

Boundaries added 2.26.15 to folder Dropbox/Uganda/Processing/GIS/bnd (brent)

Data from 2011/12 Uganda National Household Panel Survey.