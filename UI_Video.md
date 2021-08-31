# Video Interfaces #
> _Tag video frames with metadata and synchronize videos with electrophysiologic data._  

![image](https://user-images.githubusercontent.com/65619543/131574052-43daed5a-999e-4966-b0ee-90a7895a8b00.png)

## Tutorial

### Set-up and file association
* Set the event structure in +defaults\Event.m
** As a default, there are pars.BeginTrial and pars.EndTrial structures which can be used to indicate the start and stop of a reach trial based on the digital input from the behavioral box. You can change the names of these, the digital signals used to indicate an event, or whether that signal should be high/low/etc.  
Make sure the name you are using for the digital input matches the naming scheme contained in the blockObj and not the file name you are referencing. You can check by typing blockObj.Streams.DigIO(1) in the command window.
	Change the settings to pair video naming scheme with corresponding blocks under +defaults\Video.m 
Set the following field as true and input either the experimental or animal folder containing the videos
pars.HasVideo = true;
pars.VidFilePath = ‘K:\Rat\Video\UnilateralReach\PH\R20-99’
Next, pars.UniqueKey.vars should have the information from the video metadata that matches the metadata contained in the recording name and pars.NamingConvention works to save the metadata from the entire video name (for reference, see the set-up section). You can also save a special variable like before. 
	Run program to match the videos to the respective block. The correct set-up above is key here.
blockObj.initVideos 
	You can check if it correctly associated the videos to the file and it should return under the Meta property a structure with the number of cameras you used for the block by the total number videos. If it’s empty, the set-up was likely incorrect.
 	blockObj.Cameras 
	Alternately, you can do it manually
path = fullfile('K:\Rat\Video\UnilateralReach\Experimental_Folder\Animal_Folder','R20-99_2020_1_11_0_Left_A_0.mp4');
camObj = nigeLab.libs.nigelCamera(blockObj,{path});
or with multiple video files for the block
path = {'K:\Rat\Video\UnilateralReach\Experimental_Folder\Animal_Folder\R20-99_2020_1_11_0_Left_A_0.mp4', 'K:\Rat\Video\UnilateralReach\Experimental_Folder\Animal_Folder\R20-99_2020_1_11_0_Left_A_1.mp4'};
camObj = nigeLab.libs.nigelCamera(blockObj, path);
	Run the event detection function to automatically recognize trials based on the digital input you set in +defaults\Event.m as the default. This will make it easier to go from trial to trial and help speed up scoring.
blockObj.doEventDetection


### Epoch Export

### Metadata Tagging