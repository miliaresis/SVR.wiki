**Selective Variance Reduction, by George Ch. Miliaresis** 
**Exercise 1 of the Biophysical Image Analysis Techniques:**
 https://dl.dropboxusercontent.com/u/16217596/webOctave/_octave.html 

Other documents available in exercise 1 section
1. Data aspects: MYD11C3.ver006 & SRTM30 
2. References: References for SVR by regression 

Note that if a different algorithm  is used for the computation of eigenvalues some or all of the PCs (https://dl.dropboxusercontent.com/u/16217596/webOctave/outputs/2_eigenvectors.xls, the columns in the eigenvector table) might have opposite sign.This is  ok since there is no "natural" orientation for PCss. In other words we do not care where each PC axis is pointing (positive versus negative part) and axis pointing has no implication in SVR computations.
Selective variance reduction (SVR)

1. At the beginning SVR was presented as technique for spatial de-correlation stretch of multi-temporal monthly LST imagery.  It is the standardized version  (Miliaresis 2012 : 2014) that applies  elevation, latitude +/- longitude de-correlation stretch. 
2. On the other hand the un-standardized technique (Miliaresis 2016-) quantifies better the magnitude of both negative and positive LST or rainfall anomalies. 
3. The temporal resolution varies since annual imagery, monthly imagery and weekly (rather 8-day) averaged imagery were used. For example the methods are either applied to monthly, or weekly (Miliaresis 2016) multi-temporal LST data while a variant of the method is also applied to annual precipitation estimates for a 12 year period (Miliaresis 2016).
4. Experiments with night LST and diurnal LST range were implemented. It should be noted that SVR is better to be applied first to each single LST imagery  that participate  in the diurnal range computation before diurnal range is computed (as Miliaresis 2012 did rather on error). On the other hand a more sophisticated technique has been developed for diurnal range estimation, named Diurnal (Temperature) Oscillation Enhancement (Miliaresis 2014). 
5. The mixing of SVR and DOE is the subject of another exercise and it is rather more complicated subject since due to MODIS huge swath, the illumination conditions (local time) varies in between NE and SW portions of the swath. When refer to illumination conditions, sun heating exposure is meant for day imagery and surface cooling is meant for night imagery.
6. In Antarctica the independent variables included distance from the coastline, in addition to latitude, longitude, elevation while in Afar Depression only elevation and latitude were used.
7. The length of the time series in terms of  images (either monthly or annual) used is either 12 or 36 (for Antarctica) or 46 for 8-day averaged imagery
8. The co-ordinate systems included latitude, longitude grids and kartesian (x,y) grids 
9. The spatial resolution of data used is either 0.05 degrees for latitude longitude grids or 1 km for kartesian grids.
Read  the recommended  and the fore-coming papers for details.

Programming & statistical data analysis TASKS

Numerical methods (gradient descent & normal equations etc.) were implemented since there were some problems with the array allocation size (due to the great dimensions of the dataset) for the various packages of OCTAVE 4.0. The OCTAVE 4.0 is major improvement and it is expected to be an excellent numerical computing environment.

 A script for SVR data reconstruction is given. In the script PC1 ad PC2 filtering is applied for elevation, latitude, longitude. This might not be the case for the current data. You might modify the script in order to apply the elevation and latitude regression for PC1.  

In the script, normal equation solving is applied. You might selected gradient descent solving of linear equation if you want to visualize convergence, the cost function and assess possibly the linearity of the problem (be aware that GD standardize X thus theta vector (regression coefficients) is different from theta v. derived from normal equations). 
 
The key issue is to statistically model the given data and the reconstructed data in an attempt to interpret it's structure, the interrelation of features, stc.  It can be done either in OCTAVE, or in R, or in SPSS or in MATLAB or in SAS, etc. It is up to you to select the most convenient environment. 

 You are free to modify the script and the method. Innovation and creativity as well as interpretation are required, not just script implementation to given data. Some specific tasks that is recommended to deal with follow:

Specific task 1. Bending of Spring RLST
The LST vectors visualization before and after SVR implementation.

![LST vectors](https://dl.dropboxusercontent.com/u/16217596/webOctave/jpg/explore_data.JPG)

![SVR applied to LST vectors (RLST)](https://dl.dropboxusercontent.com/u/16217596/webOctave/jpg/recon_vectors.JPG)

The residual negative bending (LST anomaly range is small in magnitude) of the reconstructed LST vectors during  spring  versus  the positive bending in summer etc. is it either a METHOD ERROR (eg. due to the linear model used ?), or a LST DATA ERROR (seasonal underestimation / overestimation of LST?) or  is it due to a RESIDUAL PHYSICAL PROCESS (melting of snows, water flow, decrease of water table depth during spring, etc.) that might be consider as ERROR (noise) in relation to SIGNAL (LST anomaly) ?   Is the “ERROR” bending essential environmental information? (which are the “ERROR”'s applications ?).

Specific task 2. Visualize 4D spaces
Visualize and interpret the 4 dimensional spaces a) PC1, elevation, latitude, longitude and b)  PC2, elevation, latitude, longitude. Select various triplets of variables eg, (PC1, elevation, latitude) etc. and/or pairs of variables (PC1, latitude) etc. and project the linear 4 dimensional plane derived from the corresponding regression equation in each 3D/2D space. For example 
https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/pc1_regres_versus_H.jpg
https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/pc1_regres_versus_lat.jpg 
https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/pc1_regres_versus_lon.jpg
https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/pc2_regres_versus_H.jpg 
https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/pc2_regres_versus_lat.jpg
https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/pc2_regres_versus_lon.jpg 
What do you see? 

Specific task 3: R square
Check the R square for PC1 & PC2 for various independent variable combinations. Some examples are given in the excel files that included in the Exercise 1 documents 
PC1: https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/Rsquare1.xls 
PC2: https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/Rsquare2.xls
Is it valid to apply PC1 regression for elevation and latitude (longitude is rejected) ?
Why in PC2 regression, the R square is maximized significantly only if all the 3 independent variables are considered? 

Specific task 4: Co-linearity
Assess/interpret the co-linearity statistics provided n the excel files that included in the Exercise 1 documents 
PC1: https://dl.dropboxusercontent.com/u/16217596/webOctave/outputs/4_anova.xls
PC2: https://dl.dropboxusercontent.com/u/16217596/webOctave/casestudy1/anova2.xls 

Specific task 5: Map convergence and cost functions
Use the given gradient descent implementation (instead of normal equation) of solving the linear equation system for  both PC1 and PC2. Map the convergence (for example, PC2: https://dl.dropboxusercontent.com/u/16217596/webOctave/jpg/pca2_convergence.jpg)and / or the cost function. What do you see?  Be aware that independent variables are standardized in gradient descent, thus the coefficients for linear regression are different than those derived from normal equation.

Specific task 6: 
Suggest and implement a task of your choice. For example, a sort of validation.

**REFERENCES**

1. Miliaresis G., 2014, Spatiotemporal patterns of land surface temperature of Antarctica from MODIS Monthly LST data (MYD11C3). Journal of Spatial Science, 59(1)157-166 : DOI: 10.1080/14498596.2013.857382

2. Miliaresis G., 2013. Terrain analysis for active tectonic zone characterization, a new application for MODIS night LST (MYD11C3) dataset. International Journal of Geographical Information Science, 27(7):1417-1432 p., doi: 10.1080/13658816.2012.685172. 

3. Miliaresis G., 2013. Thermal anomaly mapping from night MODIS imagery of USA, a tool for environmental assessment. Environmental Monitoring & Assessment 185(2):1601-1612, doi: 10.1007/s10661-012-2654-5. 

4. Miliaresis G., 2012. Elevation, latitude and longitude decorrelation stretch of multi-temporal near-diurnal LST imagery. International Journal of Remote Sensing, 33(19):6020-6034, doi: 10.1080/01431161.2012.676690.

5. Miliaresis, G., 2012. Selective variance reduction of multi-temporal LST imagery in the East Africa Rift System.Earth Science Informatics 5(1):1-12 doi:10.1007/s12145-011-0091-6

6. Miliaresis G., 2012. Elevation, latitude/longitude decorrelation stretch of multi-temporal LST imagery. Photogrammetric Engineering & Remote Sensing, 78(2):151-160. doi: 10.14358/PERS.78.2.151

MYD11C3 –- version 006 – AQUA 
2007 -  monthly night LST averages (acquisition time 01:30)
lat, lon grid, horizontal datum: WGS84,   spacing: 0.050209205 degrees
lat range=  32 to 44 deg     lon range = -124 to -112 deg 

LINKs
http://dds.cr.usgs.gov/srtm/version2_1/SRTM30/
https://lpdaac.usgs.gov/dataset_discovery/modis/modis_products_table
https://lpdaac.usgs.gov/data_access/data_pool
http://e4ftl01.cr.usgs.gov/MOLA/MYD11C3.006/
 
Files
SRTM
1. w140n40.dem.zip
2. w140n90.dem.zip
LST
1. MYD11C3.A2007001.006.2015309201228.hdf
2. MYD11C3.A2007032.006.2015311084711
3. MYD11C3.A2007060.006.2015312192359
4. MYD11C3.A2007091.006.2015317181334
5. MYD11C3.A2007121.006.2015317215944
6. MYD11C3.A2007152.006.2015319135229
7. MYD11C3.A2007182.006.2015321232525
8. MYD11C3.A2007213.006.2015323134044
9. MYD11C3.A2007244.006.2015324225848
10. MYD11C3.A2007274.006.2015327192532
11. MYD11C3.A2007305.006.2015329101950
12. MYD11C3.A2007335.006.2015331141542