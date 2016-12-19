#QuickReduce Roadmap

Latest deployed version is 2.2

##Version 2.3 - Early February 2017
* improve_mastercal.  
  Note: This is a significant architectural change as the storage schema
  for long-lived calibration products (fringe map, pupil ghost) will be modified. 
  Infrastructure work at PPA will be required.  However, this change will (should) 
   not affect the outcome of quick reduce.
*  improve_nonlinearity.  
   Change will only affect the off-site creation of non-linearity corrections.

## Version 2.4 - April 2018
TBD. 
Candidates are:
* photometric flat field correction. branch photcal
* improved WCS in the context of image stacking


##Unscheduled
* Photometric calibration to PanSTARRS catalog once it is released. branch improve_panstarrsphot
* Improvement of pupil ghost subtraction from science image.