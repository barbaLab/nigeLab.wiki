# VidScorer #
> _Tag video frames and trials with metadata and synchronize videos with electrophysiologic data._  

![VideoScorer interface. ](https://user-images.githubusercontent.com/23075957/165522740-88bb2663-aba0-45ff-9c63-b833e7cd075b.png)

## Tutorial
[*See set-up*](UI_Video#set-up-and-file-association)

### Video Alignment

#### Open the video scoring GUI 

`nigeLab.libs.VidScorer(blockObj.Cameras)`

Wait until loading is complete. Three windows should open up: 
* The **Main Figure** with the controls, the plots and the data tree.
* A window displaying a video frame. This will have the same name as the nigelCamera it is sourced from (here **CamA**).
* The **Events Figure** with an Event and a Labels panel.

Most of the action takes place on the **Main Figure**: here you can scroll through the video by clicking anywhere on the **signal axes** where _trials_ (green rectangles) and _streams_ (here blue and orange traces) are visualized. A time indicator shows the time of the current displayed frames. On the **Data Panel** are shown all the data sources available to plot: _Block streams_ contains all the auxiliary data recorded together with the electrophysiological signal while _video streams_ (here CamA, CamB and CamL) contains all the auxiliary data extracted from the videos or externally provided. While Block Streams are linked to the BlockObj and thus are not editable, Video Streams can be added and removed from the contextual menu (See below).

A description of the available controls and their function is provided below:

1. Previous trial
2. Next trial
3. Shows the current trial number. If modified jumps to the provided trial.
4. Play/Stop Buttons | Control the video
5. Start/Stops buffering
6. Previous frame
7. Next frame
8. Adjust playback speed
9. Opens the _export_ panel
* A. Opens the _Camera Views_ panel
* B. Toggles zoom along x-axis on the signal axis. From the right-click menu is possible to zoom out to the default zoom.
* C. Toggles pan along x-axis along x-axis.
* D. Show/hide trials on the signal axis
* E. Toggles a 5-minutes autosave
* F. Starts performance monitor. This function makes a very basic estimate of how much time will be needed to complete scoring for the current video and at the current speed. When deactivated it displays the results in the command window.
10. Stretch mode. Together with the Synch mode it is used to align the videos with the ePhys data.
11. Synch mode. Together with the Stretch mode it is used to align the videos with the ePhys data.

## Hotkeys
The most used controls can also be accessed by keyboard hotkeys, defined in the file `+workflow\defaultVideoScoringHotkey.m`. 
Pressing `h` prints a formatted description of the current hotkeys configuration. 
Hotkeys can also be used to add events to the current frame or labels the the current trial.

## Video streams 
Streams can be extracted from the video or can be imported externally and are used to align videos and electrophysiologic data. 
The video extracted streams consist of normalized median luminance values computed and normalized over two user defined ROIs.
Externally imported streams have to be saved in a matlab readable format and either provide a time vector or be consistent with the video length.
To add a stream from videos:
* In the data panel, right-click on a camera you want to add a stream to and select “add stream from video”
* Two new video frames will open in succession— The first one to create a ROI box around a signal source (e.g. an LED whose driving signal was coregisterd with the ePhys) and the second one to create a larger box as a normalization factor
* To draw the ROI box click and drag. Press `space` to confirm.
* A sketchy progress bar will appear on screen. Wait until completion or stop the execution by pressing `Esc`
* The new video stream will appear in the data panel. It can be deleted or visualized using its context menu.

To add an external stream:
* In the data panel, right-click on a camera you want to add a stream to and select “add external stream”
* A file selector will pop up where you can select a matlab-format file containing the desired stream
  * If it has two variables in it the system will assume one is data and the other is the time vector, which has to be called `time` or `t` 
  * If only one variable is present, the user will be prompted to either select another mat-file containing the time vector or to use the same time basis as the video.

## Load trials from the digital stream
* Check the correct digital input under the "Block streams" expandable menu on the right side of the main panel
* The blue high/low signal should appear in the same window after a moment of loading 
* Check the "show trials" option near the bottom of the main panel and the digital signal should also be filled with a green color
* Each green block represents a trial as you have determined it in the [set-up](UI_Video#set-up-and-file-association)

## Align videos and ePhys
Through the **stretch** and **synch** functions videos and ePhys data can be aligned.
* Plot the video-streams to be used for alignment using their context-menu
* Select **Synch** by clicking the corresponding button. 
* Drag the video streams to overlap them with the rising/falling edges of the Trials overlay (or some other feature e.g. a Block stream)
* Zoom in to increase the accuracy of the match particularly at the beginning of the recording
* If the synchronization is lost over the course of the recording despite aligning at the beginning, there is a mismatch in the camera's and ePhys' clocks.
* Zoom in at the end of the recording and select **Stretch** to alter camera timing to fit the digital stream. 
* Drag the desired signal until it is aligned to the selected feature.
* Return to the beginning of the recording and select **Sync **to realign after the stretch
* Rinse and repeat until satisfaction (two time is usually enough)
 
### Set labels/events
* Clicking the plus sign under "Events" in the **Events figure** will tag a frame of interest
* Clicking the plus sign under "Labels" in the **Events figure** will tag the individual trial
* Clicking the eraser sign will delete the currently selected Event or Label
* Events and labels are shown only while displaying the trial they are on
* Events and Labels can be modified or deleted from the context menu
* After progress is saved, the tags and their timestamps can be accessed in `blockObj.Events` 

## Set-up and file association

#### Set the event structure in `+defaults\Event.m` to recognize digital streams
* As a default, there are `pars.BeginTrial` and `pars.EndTrial` structures which can be used to indicate the start and stop of a trial based on a digital input. You can change the names of these, the digital signals used to indicate an event, or whether that signal should be high/low/etc.  
* Make sure the name you are using for the digital input matches the stream name contained in the blockObj-- `blockObj.Streams.DigIO(1)` 

#### Run event detection to segment trials based on the digital input
`blockObj.doEventDetection`

#### Match videos to corresponding blocks under `+defaults\Video.m`
* Set `pars.HasVideo = true;` and input the folder containing the videos under `pars.VidFilePath`
* `pars.UniqueKey.vars` should have the metadata from the video name that matches the metadata contained in the recording name 
* `pars.NamingConvention` works to save the metadata from the video name similar to that done with parsing the [initial tank file name set-up](nigeLab_Suggestions_Naming)

#### Run `blockObj.initVideos` to pair the videos to the respective block in pars
* Check `blockObj.Cameras` for correct assignment which should result in a structure under the Meta property  with the number of cameras by the total number videos 

#### Alternatively, you can pair them manually

`path = fullfile('K:\Rat\Video\UnilateralReach\Experimental_Folder\Animal_Folder','R20-99_2020_1_11_0_Left_A_0.mp4');`

`camObj = nigeLab.libs.nigelCamera(blockObj,{path});`

*or with multiple video files for the block*

`path = {'K:\Rat\Video\UnilateralReach\Experimental_Folder\Animal_Folder\R20-99_2020_1_11_0_Left_A_0.mp4', 
'K:\Rat\Video\UnilateralReach\Experimental_Folder\Animal_Folder\R20-99_2020_1_11_0_Left_A_1.mp4'};`

`camObj = nigeLab.libs.nigelCamera(blockObj, path);`
