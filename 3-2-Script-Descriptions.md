**This page is under construction, please check back for final version**

* ## A0_movie2frames
   ### _Description:_

   This function outputs frames (images) from a movie file with a specified frame rate. This function may or may not need to be run first in the progression. It will typically be needed for movie files from UAS collects to obtain images for analysis. However, it can be utilized for any movie file even from a fixed station.

   ### _Input:_

   Input is entered by user into the script in Section 1 and 2.

   Section 1: Loading and Saving Information
   _Variable_ | _Description_
   -----------|---------------
   mpath| Filepath where movie is located. Movie should be a format readable by MATLAB and computer video CODEC. 
   oname| Output string of the basename prefix for the images to be saved under. Example:  DuckC1 will be DuckC1_00001, DuckC2_00002, etc.
   odir| Filepath where the output individual images will be saved. 

   **Section 2: Timing Information and Framerate**
   Variable_ | _Description
   -----------|---------------
   to| Enter the time of the first frame in [year, month, day, hr, min, sec] format. If unknown leave as all zeros. Timing will just refer the first frame as t=0s. 
   framerate| Enter the Desired Frame Rate in frames/second (fps). Note, desired frame rate should be a multiple or factor of the video orginal frame rate for equally timed frames. Example: for a video at 30 fps one can accurately export frames at 1,2,3,5,6,10,15 or 30 fps (multiples). Or for lower framerates (<1 fps) the framerate would be (1./(N+n/30)) where N is the integer number of seconds between frames and n is the fractional number of frames (A Frame every 2.5 seconds would be  1./(2+15/30)=.4 fps).

   ### _Output:_

   A series of images (.png) in odir. Timing information will be saved in the name of the file in epoch time. If initial time not specified, timing will be referenced to the first frame at 0s. Times will be rounded to the nearest milliscond and expressed in milliseconds.

   ### _Required Core Sub-Functions:_

   None.

***

* ## A_formatIntrinsics
   ### _Description:_

   This function initializes the intrinsics matrix for a given camera. It is to be run first in the progression. It should be run for each camera in a multi-camera fixed station, every time the focus is adjusted, a new lens is added, or a new enclosure is introduced.  For a UAS camera, it should be run for each type of recording mode (4K Video, 12MP snapshot, etc). It can entered manually or refer to a Cal-Tech Camera Calibration file, a third-party MATLAB repository to perform camera intrinsic calculations [3]. Note, this function assumes the calib_results is for a standard distortion model, not fish eye. Model is outlined in Section 5.

   ### _Input:_

   Input is entered by user into the script in Section 1, 2, and possibly 3.

   Section 1: Loading and Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the  intrinsic matfile to be saved under.
   odir| Output filepath where the  intrinsic mat file will be saved. 

   Section 2: Intrinsics
   _Variable_ | _Description_
   -----------|---------------
   iopath|Filepath of the saved Caltech calibration results (Calib_result.mat). If user is going to enter manually, this should be left empty {} and entered in Section 3. 

   Section 3: Manually Entered Intrinsics (Optional)
   _Variable_ | _Description_
   -----------|---------------
   intrinsics|A [1x11] vector describing the focal lengths and distortion of the camera/lens combination.  Distortion coefficients are defined by [3] and defined in Section 5.

   ### _Output:_

   A .mat file saved as oname_IO.mat in odir. Will contain following variables.

   _Variable_ | _Description_
   -----------|---------------
   intrinsics|A [1x11] vector describing the focal lengths and distortion of the camera/lens combination.  Distortion coefficients are defined by [3] and defined in Section 5.

   ### _Required Core Sub-Functions:_

   caltech2CIRN

***

* ## B_gcpSelection
   ### _Description:_

   This function initializes the GCP structure for a given camera.  The user will load a distorted image, click on GCPs, and the function will save the distorted UVd coordinates and image metadata for a given camera.

   How to use clicking mechanism: The user can zoom and move the image how they please and then hit 'Enter' to begin clicking mode. A left click will select a point, a right click will delete the nearest point to the click. After a left click, the user will be asked to enter a GCP number to identify the GCP in the command window. The user can then zoom again until hitting enter to select the next point. To end the collection, hit enter to enter clicking mode (the cross hairs) and click below the image where it says 'Click Here to End Collection.'  Be sure to be zoomed out completely when ending a collection. The user can click GCPs in any order they would like.

   For the uasDemoData, the first image is has been modified to provide GCP suggestions. Users should click on targets and provide the same numbering to work with the rest of the demonstration workflow. Figure 2 shows what the final window for the uasDemoData progression should be.

   ![Figure2](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig2.png)

   _Figure 2: Example GCP click window with specified GCP numbers  in B_gcpSelection for uasDemoData_

   This function is to be run second in the progression for each camera in a multi-camera fixed station or UAS flight (or if a recording mode was changed midflight). GCP calibration should occur any time a camera has moved for a fixed station, the first frame in a new UAS collect, or intrinsics have changed.

   ### _Input:_

   Input is entered by user into the script in Sections 1 and 2. Users will then enter information by clicking GCPs and entering an identifying number in the command window.

   Section 1: Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the GCP mat files to be saved under.
   odir|Output filepath where the GCP mat file will be saved. 

   Section 2: GCP Image
   _Variable_ | _Description_
   -----------|---------------
   imagePath|Filepath of the saved image for clicking. For UAS processing this should be the first image of the collection. For fixed station, it should be any frame where GCPs are visible. 

   ### _Output:_

   A .mat file saved as oname_gcpUVdInitial.mat in odir. Will contain following variables. 

   |_Variable_ | : _Description_ :||
   |-----------|--------------|----|
   |gcp|A structure with each entry corresponding to a GCP. Note, the index entry in the structure may not correspond with the GCP identifying number. Fields of structure are: ||
   |   |UVd|[1 x 2] Vector of distorted Image coordinates of GCP|
   |   |num|Identifying GCP number entered by user.| 
   |   |imagePath|String of filepath of image used for GCP clicking. Same as imagepath in Section 2.| 

   ### _Required Core Sub-Functions:_

   None.

***

* ## C_singleExtrinsicSolution
   ### _Description:_

   This function solves the extrinsics (EO) for a given camera for use in the toolbox.  The user will load gcp and intrinsic  (IO) information via input files. The user will specify coordinate system information as well as initial extrinsics rough guesses. The function will output the solved extrinsics in the form of the vector extrinsics, metadata  information in initialCamSolutionMeta, and a reprojection error figure.

   Note, the extrinsics solution will be in the same coordinate system as the GCPs. Regardless of what the user enters, this will be referred to as the WORLD coordinate system with a subscript W. It is encouraged that the user enter GCPs in a geographic coordinate system (State Plane, UTM, etc). The toolbox will complete a coordinate system rotation in subsequent functions. Also, the nlinfit solver is very sensitive to the initial guess; so it must be an educated guess. It is particularly sensitive to the guessed azimuth, tilt, and swing. If incorrect, nlinfit will error or provide a nonsensical answer. Please check veracity of provided extrinsics. Descriptions of the World Coordinate System and extrinsic definitions (particularly azimuth, tilt, and swing) are in Section 6.

   This function is to be run third in the progression for each camera in a multi-camera fixed station or for each  collection for a UAS platform. GCP calibration and geometry solution calculation should occur any time a camera has moved for a fixed station, the first frame in a new UAS collect, or intrinsics has changed.

   ### _Input:_

   Input is entered by user into the script in Sections 1-4.

   Section 1: Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the Extrinsic/Intrinsic Solution mat files to be saved under.
   odir|Output filepath where the Extrinsic/Intrinsic Solution mat file will be saved. 

   Section 2: Intrinsics
   _Variable_ | _Description_
   -----------|---------------

   Section 3: GCP Information
   _Variable_ | _Description_
   -----------|---------------

   ![Figure3](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig3.png)

   _Figure 3: Example GCP input txt file for C_singleExtrinsicSolution_

   Section 4: Solution Information
   _Variable_ | _Description_
   -----------|---------------
   extrinsicsInitialGuess|A [1x6] vector of the initial guess of extrinsics, the EO solution, for the corresponding camera image.   Extrinsics is formatted as [ x y z azimuth tilt swing] where xyz correspond to the same  world coordinate system as gcps entered in gcpXyzPath in Section 3. Azimuth, tilt and swing should be in radians. For UAS, this information can be estimated from the autopilot. For fixed camera stations it is suggested you survey in the location of the cameras. Further descriptions of the extrinsics vector and world coordinate systems can be found in Section 6. 
   extrinsicsKnownsFlag|Enter the number of knowns, or what you would like fixed in your EO solution. 1 represents fixed where 0 represents floating (solvable) for each value in extrinsics. Review [4] for a discussion of which extrinsics may float relative to the number of GCPs and the effect on rectification accuracy.

   ### _Output:_

   A .mat file saved as oname_IOEOInitial.mat in odir. Will contain following variables.

   _Variable_ | _Description_
   -----------|---------------

   A figure with the original ‘clicked’ GCPs plotted on the imagePath in red along with the reprojected GCP values using the extrinsic solution in yellow. Example from uasDemoData shown In Figure 4. Note, red is difficult to see because it is a high accuracy solution and yellow is directly on top.

   ![Figure4](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig4.png)

   _Figure 4: Example reprojection figure in C_singelExtrinsicSolution for uasDemoData to observe extrinsic solution accuracy._

   ### _Required Core Sub-Functions:_
   extrinsicsSolver
   xyz2DistUV
   intrinsicsExtrinsics2P
   distortUV
   distUV2XYZ
   undistortUV
   Requires Also: MATLAB Statistics and Machine Learning Toolbox 

***

* ## D_gridGenExampleRect
   ### _Description:_
   This function generates grids for rectification in both world global and world local rotated coordinate systems. The function rectifies a single oblique image into rectified imagery for a one or multiple cameras. The user will load an intrinsic and extrinsics solution (IOEO) for each camera via input  files. The user will specify the resolution and limits of the rectified grid and local rotation parameters for a local coordinate system. The user can enter the grid parameters in local or world coordinates; the function will make a corresponding grid encompassing the other system.  The function will produce figures and save .png images of the georectified imagery in both coordinate systems. In addition, the prescribed grids will be saved as well in a mat file.

   The user input of the code is prescribed for UASDemoData. However, one can uncomment lines in Section 4 for the FixedMultiCamDemoData.

   This function is to be run fourth in the progression to evaluate camera  extrinsic solutions and georectification grids. For UAS it should be run on the first image used for camera IOEO calibration. For fixed camera stations it can be ran on any imagery with the corresponding IOEO.

   ### _Input:_
   Input is entered by user into the script in Sections 1-4.

   Section 1: Saving + Output Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the example rectified images to be saved under.
   odir|Output filepath where the rectification grid mat file will be saved. 
   gname|String for the basename for the rectification grid.
   teachingMode|A flag to display intermediate steps in rectification, i.e showing transformation of XYZ points to Image UVd points. It is implemented in the sub-function imageRectification. For demo purposes, it should =1 to show intermediate steps. Otherwise set to 0 if not desired.

   Section 2: Loading Information
   _Variable_ | _Description_
   -----------|---------------

   Section 3: Rectification Information
   _Variable_ | _Description_
   -----------|---------------

   Section 4: Multi-Camera Demo
   Uncomment this section for the multi-camera demo. Impath and ioeopath should be entered as cells, with each entry representing a different camera. It is up to the user to ensure that entries between the two variables correspond. Extrinsics between all cameras should be in the same World Coordinate System. Note that no new grid is specified in this example since the data for the multi-cameras cover the same region as the UAV data; hence, the cameras and images are all rectified to the same gird.

   ### _Output:_
   A .mat file saved as GRID_gname.mat in odir. Will contain following variables. Variables left blank are the same as what is input by user above.

   _Variable_ | _Description_
   -----------|---------------
   X|
   Y|
   Z|
   worldCoord|
   localAngle|
   localOrigin|
   localX|
   localY|
   localZ|

   Example georectified images of those specified in impath and using specified grid parameters saved as oname_World.png and oname_Local.png in odir.

   Depending on teachingMode input, two figures for each camera showing complete georectification as well as XYZ grid points reprojected into UVd image space for both world and local coordinates. Examples shown below in Figure 5.

   ### _Required Core Sub-Functions:_
   imageRectification
   xyz2DistUV
   cameraSeamBlend
   intrinsicsExtrinsics2P
   distortUV
   localTransformExtrinsics
   localTransformPoints
   localTrasnfromEquiGrid 

   ![Figure5a](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig5a.png)

   ![Figure5b](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig5b.png)

   _Figure 5: Example figure output for D_gridGenExampleRect for uasDemoData for World (Top) and Local (Bottom) coordinates._

***

* ## E_scpSelection
   ### _Description:_
   This function initializes the SCP (stabilization control points) structure for a given camera for use in the toolbox.  The user will load a given DISTORTED image for where the IOEO has been calculated already using C_singleExtrinsicSolution and then select at least 4 bright or dark points that will be used to stabilize the image (i.e. they must be in the frame throughout the collection). Additional parameters such as expected movement radius and intensity threshold will also be entered.

   The clicking mechanism works similar to B_gcpSelection. The user can zoom and move the image until they hit enter to go into clicking mode (cross-hairs). Note, the click does not have to be as precise as B_gcpSelection. The user should click a bright (dark) target that is brighter (darker)  than what is around it and does not move. The bright target should not be in the water with breaking waves rushing past. The user will enter a SCP number, and radius (in pixels) to search for the point. It is best to be as small as possible and not include bright  (dark) pixels of other objects. For example, if on a pier, the radius should be small enough to exclude any water pixels. The radius should appear in the figure after entry in red. Hit enter with an empty input when done. An example SCP Click and Radius is in Figure 6. 

   ![Figure6](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig6.png)

   _Figure 6: Example SCP click and radius (red) in E_scpSelection for uasDemoData_

   Then the user will enter a threshold value in the command window deliminating bright points from dark points, it is the center of the bright (dark) points that will be considered the SCP point. Ultimately, any points above this threshold in the search radius will be considered good and below not; then the center of area of the good points will be considered the SCP. This will be updated in anew figure to show the estimated SCP center; an example of which is in Figure 7. If the threshold is very high, it is probably not a good SCP point and may error if any slight changes in pixel value (>245). Hit enter with an empty value when complete. When done with selection go in to clicking mode and click below the X axis. 

   The user should pick at least 4 points. Note, if GCPs are selected, SCP and GCP point numbers do not have to match. For uasDemoData, suggested thresholds, numbers, and radii are suggested in the image frame.

   Note: SCP 1 for uasDemoData is small and slightly difficult to see. However it is important to get a spread in SCPs across the image just like GCPs. This is why it is selected.

   ![Figure7](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig7.png)

   _Figure 7: Panel displaying pixel intensity values within search radius of SCP 1 and resultant center of area calculations (white dot)  when applying binary threshold in E_scpSelection for uasDemoData_

   ### _Input:_
   Input is entered by user into the script in Sections 1 and 2. Users will then enter information by clicking SCPs and entering an identifying number, radii, and threshold in the command window.

   Section 1: Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|String for the basename for the SCP mat files to be saved under.
   odir|Filepath where the SCP mat file will be saved. 

   Section 2: SCP Image
   _Variable_ | _Description_
   -----------|---------------
   imagePath|Filepath of the saved image for clicking. For UAS processing this should be the first image of the collection used in C-SingelExtrinsicSolution and B_gcpSelection (imagePath). For fixed station, it should be any frame where SCPs are visible and the previously known solution is viable. 
   brightFlag|String of either ‘bright’ or ‘dark’ to identify whether bright or dark SCPs will be identified. White objects on dark backgrounds should be ‘bright’ where dark objects on light backgrounds should be ‘dark’.

   ### _Output:_
   A .mat file saved as oname_scpUVdInitial.mat in odir. Will contain following variables; variables left blank are defined in the user input. 

   _Variable_ | _Description_
   -----------|---------------

   ### _Required Core Sub-Functions:_
   thresholdCenter

***

* ## F_variableExtrinsicSolution
   ### _Description:_
   This function generates extrinsics for a series of subsequent images for where the extrinsic solution of the first frame is known, calculated in C_singleExtrinsicSoltuion. Given a list of images, Stabilization Control Points UVd coordinates (from E_scpSelection), and SCP elevations, this function will determine the extrinsics of each subsequent frames. 

   Similarly to C_singleExtrinsicSolution, the script uses a nonlinear solver to minimize the error between the reprojected XYZ values reprojected in UV space and those indentified in the imagery. However, the images are not ‘clicked’ but rather found by the threshold center of area calculations. The XYZ SCP files are not provided by a text file, but rather determined from georectifying the UV coordinates using the previous frames extrinsics (the user does specify a SCP elevation estimate in the script). The script runs autonomously with no user-interaction, calculated SCP center of areas are plotted for each new frame in a figure; the function outputs a mat file with IOEO solutions for each frame as well as figure plotting the camera extrinsics as a function of time.

   This function is to be run sixth in the progression to solve extrinsics for a moving camera.

   ### _Input:_
   Input is entered by user into the script in Sections 1-3. 

   Section 1: Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the extrinsic solution mat file to be saved under.
   odir|Output filepath where the SCP mat file will be saved. 

   Section 2: Initial Frame Information
   _Variable_ | _Description_
   -----------|---------------

   Section 3: Collection Imagery
   _Variable_ | _Description_
   -----------|---------------
   imageDirectory|The directory where the collection images are stored. Note, the names of the images should be so that MATLAB lists them in order in the current directory window. To do this, images must be numbered with the same number of digits. Example: numbering should be 00001,00002,00003 etc. NOT 1,2,3. Also acceptible is any date number either in matlab datenum or epochtime as output in A0_move2frames. Also, only have the images in the folder. Nothing else.
   dts|Enter the dt in seconds of the collect. Should be 1./frameRate frin A0_movie2frames. If not known, leave as {}. Under t, images will just be numbered 1,2,3,4.
   to|The time of the initial image in MATLAB Datenum format; if unknown %  leave empty {}, to will be set to 0.

   ### _Output:_
   A .mat file saved as oname_IOEOVariable.mat in odir. Will contain following variables; variables left blank are defined in the user input. 

   _Variable_ | _Description_
   -----------|---------------

   A figure plotting the tracked (yellow) and reprojected (red)  SCP UVd  coordinates using the new extrinsic solution. The figure will update for each image/frame solved for (Figure 8).

   ![Figure8](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig8.png)

   _Figure 8: Figure in F_variableExtrinsicSolutions plotting tracked (yellow) and reprojected (red) SCPs for uasDemoData._

   A figure plotting the extrinsics (relative to the first frame) as a function of time or index once the script is complete (Figure 9).

   ![Figure9](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig9.png)   

   _Figure 9: Figure produced by F_variableExtrinsicSolution for uasDemoData highlighting solved for variable extrinsics (relative to the first frame)._

   ### _Required Core Sub-Functions:_

   thresholdCenter
   extrinsicsSolver
   xyz2DistUV
   distUV2XYZ
   intrinsicsExtrinsics2P
   undistortUV
   xyz2DistUV
   distortUV

***

* ## G1_imageProducts
   ### _Description:_
   This function generates statistical image products for a given set of images and corresponding extrinsics/intrinsics. The statistical image products are the timex (average intensity), brightest (maximum intensity), variance (variance in intensity), and darkest (minimum intensity). If specified, rectified imagery for each image/frame can be produced and saved as an png file. Rectified images and image products can be produced in world or local coordinates if specified in the grid provided by D_gridGenExampleRect. This can function can be used for a collection with variable (UAS)  and fixed intrinsics in addition to single/multi camera capability. 

   Note: Function can either have a temporally constant elevation grid with spatially varying Z or a spatially constant elevation grid with a temporally varying elevation value. The code needs to be modified to have both. If zVariable is non-empty, this will take precedent and make a spatially constant but temporally varying Z grid to rectify to

   This function is to be run sixth or fifth in the progression for fixed and UAS collections.

   The user input of the code is prescribed for UASDemoData. However, one can uncomment lines in Section 5 for the FixedMultiCamDemoData.

   ### _Input:_
   Input is entered by user into the script in Sections 1-5. 

   Section 1: Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the georectified images to be saved as.
   odir|Output filepath where the SCP mat file will be saved. 
   outputFlag|Flag if you would like individual frames rectified and saved in the odir. 1= yes, output individual frames. 0= no, only output image products. 

   Section 2: Collection Information
   _Variable_ | _Description_
   -----------|---------------

   Section 3:
   _Variable_ | _Description_
   -----------|---------------
   
   Section 4: Manual Entry of Time and Elevation
   _Variable_ | _Description_
   -----------|---------------
   t|A Tx1 vector of timing of each frame in datenum format. If t is not specified or loaded in the ioeopath mat file (as if produced from F), vector is just numbers 1,2,3, etc. T should be the number of images in imageDirectory.
   zVariable|A Tx1 vector of elevations in world coordinates and units.  f a Fixed station, most likely images will span times where Z is no longer constant. We have to account for this in our Z grid. To do this,  enter a z vector below that is the same length as t. For each frame, the entire z grid will be assigned to this value. If UAS or not desired, leave empty. It is assumed elevation is constant during a short collect.

   Section 5: Mulit-Camera Demo
   Uncomment this section for the multi-camera demo. ImageDirectory and ioeopath should be entered as cells, with each entry representing a different camera. It is up to the user that entries between the two variables correspond. Extrinsics between all cameras should be in the same World Coordinate System. Note that no new grid is specified, the cameras and images are all rectified to the same grid and time varying elevation. Also it is important to note for imageDirectory, each camera should have its own directory for images. The number of images in each directory should be the same (T) as well as ordered by MATLAB so images in the same order are simultaneous across cameras (i.e. the third image in c1 is taken at t=1s, the third image in c2 is taken at t=1s, etc). 
      
   ### _Output:_
   A .mat file saved as oname_gridmeta.mat in odir. Will contain following variables; variables left blank are defined in the user input. 

   _Variable_ | _Description_
   -----------|---------------

   Three pngs saved as oname_timex.png, oname_dark.png and oname_bright.png in odir. In addition, these are displayed in a Figures (Figure 10).

   ![Figure10](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig10.png)

   _Figure 10: Example ensemble output of G1_imageProducts for uasDemoData in a local rotated coordinate system._

   If outputFlag=1, T geo-rectified images in odir with the filename oname_(time or index).png. If time, time is referenced in epoch time in milliseconds.  World or local coordinates is dependent on input localFlag value.

   ### _Required Core Sub-Functions:_
   imageRectification
   cameraSeamBlend
   xyz2DistUV
   distortUV
   intrinsicsExtrinsics2P
   localTransformExtrinsics
   localTransformPoints
   plotRectification 

***

* ## G2_pixelInstruments
   ### _Description:_
   This function generates pixel instruments for a given set of images and corresponding extrinsics/intrinsics. It works very similar to G1_imageProducts however instead of rectifying a uniform grid for rectified images, we rectify a set of points for bathymetric inversion, surface current, or run-up calculations. Rectifications can be made in both world and a local rotated coordinate system. However, for ease and accuracy, if planned to use in bathymetric inversion, surface current, or run-up applications, it should occur in local coordinates.

   Note: Function can either have a temporally constant elevation grid with spatially varying Z or a spatially constant elevation grid with a temporally varying elevation value. The code needs to be modified to have both. If zFixedCam is non-empty, this will take precident and make a spatially constant but temporally varying Z grid to rectifiy to.

   This function is to be run sixth or fifth in the progression for fixed and UAS collections.

   The user input of the code is prescribed for UASDemoData. However, one can uncomment lines in Section 5 for the FixedMultiCamDemoData.

   ### _Input:_
   Input is entered by user into the script in Sections 1-5. 

   Section 1: Saving Information
   _Variable_ | _Description_
   -----------|---------------
   oname|Output string for the basename for the georectified images to be saved as.
   odir|Output filepath where the SCP mat file will be saved. 
   outputFlag|Flag if you would like individual frames rectified and saved in the odir. 1= yes, output individual frames. 0= no, only output image products. 

   Section 2: Collection Information
   _Variable_ | _Description_
   -----------|---------------

   Section 3: Manual Entry of Time and Elevation
   _Variable_ | _Description_
   -----------|---------------
   t|A Tx1 vector of timing of each frame in datenum format. If t is not specified or loaded in the ioeopath mat file (as if produced from F), vector is just numbers 1,2,3, etc. T should be the number of images in imageDirectory.
   zFixedCam|A Tx1 vector of elevations in world coordinates and units.  f a Fixed station, most likely images will span times where Z is no longer constant. We have to account for this in our Z grid. To do this,  enter a z vector below that is the same length as t. For each frame, the entire z grid will be assigned to this value. If UAS or not desired, leave empty. It is assumed elevation is constant during a short collect.

   Section 4: Instrument Information
   _Variable_ | _Description_
   -----------|---------------

   Section 5: Mulit-Camera Demo
   Uncomment this section for the multi-camera demo. Impath and ioeopath should be entered as cells, with each entry representing a different camera. It is up to the user that entries between the two variables correspond. Extrinsics between all cameras should be in the same World Coordinate System. Note that no new grid or instrument file is specified, the cameras and images are all rectified to the same grid, instrument points, and time varying elevation. Also it is important to note for ImageDirectory, each camera should have its own directory for images. The number of images in each directory should be the same (T) as well as ordered by MATLAB so images in the same order are simultaneous across cameras (i.e. the third image in c1 is taken at t=1s, the third image in c2 is taken at t=1s, etc). 

   ### _Output:_
   A .mat file saved as oname_pixInst.mat in odir. Will contain following variables; variables left blank are defined in the user input. 

   _Variable_ | _Description_
   -----------|---------------

   A figure for each camera with pixel instruments reprojected onto the first oblique image used (Figure 11).

   ![Figure11](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig11.png)

   _Figure 11: Example figure output for G2_pixelInstruments with instrument locations projected onto the first oblique image for uasDemoData_

   Figures plotting each pixel instrument Irgb value. Note, for grid instruments only the first snapshot in time is plotted (Figure 12).

   ![Figure12](https://github.com/Coastal-Imaging-Research-Network/CIRN-Introduction-to-Quantitative-Coastal-Imaging-Toolbox/blob/development/user_manual/Fig12.png)

   _Figure 12: Example Figure output for G2_pixelInstruments for (left to right): Grid, yTransect, and xTransect for uasDemoData_

   ### _Required Core Sub-Functions:_

   imageRectification
   cameraSeamBlend
   xyz2DistUV
   distortUV
   intrinsicsExtrinsics2P
   localTransformExtrinsics
   localTransformPoints
   plotRectification
   stackPlotter
   pixInstPrepXY