### **`+libs`** ###
> *"Helper" classes for `nigeLab`*

|     |     |     |     |     |
|:---:|:---:|:---:|:---:|:---:|
|[`alignInfo`](#alignInfo)|[`behaviorInfo`](#behaviorInfo)|[`boxVideoParser`](#boxVideoParser)|[`ChannelUI`](#ChannelUI)|[`DashBoard`](#DashBoard)|
|[`DiskData`](#DiskData)|[`FeaturesUI`](#FeaturesUI)|[`graphicsUpdater`](#graphicsUpdater) | [`HighDimsUI`](#HighDimsUI) | [`nigelBar`](#nigelBar) |
|[`nigelButton`](#nigelButton)|[`nigelPanel`](#nigelPanel)|[`nigelProgress`](#nigelProgress)|[`NotesUI`](#NotesUI)|[`ProgressCat`](#ProgressCat)|
|[`ProgressCircle`](#ProgressCircle)|[`ratskull_plot`](#ratskull_plot)|[`remoteMonitor`](#remoteMonitor)|[`SpikeImage`](#SpikeImage)|[`splitMultiAnimalsUI`](#splitMultiAnimalsUI)|
|[`VideosFieldType`](#VideosFieldType)|[`vidInfo`](#vidInfo)|[`VidStreamsType`](#VidStreamsType)| | | |
| | | | | | |  

---

### Class Summaries ###
#### [`alignInfo`](nigeLab_libs_alignInfo)
Keeps track of synchronization information between video record and digital (neural) streams record. This class is used by the **[`nigeLab.Block/alignVideoManual`](Block_alignVideoManual)** method.  

#### [`behaviorInfo`](nigeLab_libs_behaviorInfo)
Similar to [`alignInfo`](#alignInfo), this class is used to relate video information to neural information. The main concept here is that each "trial," "event," "epoch," or "phase" (all somewhat synonymous here) is a discrete observation in a data table. Columns are variables that represent metadata associated with each row. `behaviorInfo` parses the "type" of metadata (which can either be timing relating to a single video frame), or a qualitative descriptor of that trial/event/epoch/phase (such as "successful"). This is used primarily in video interfaces that allow the appending of metadata to video frames, such as the **[`nigeLab.Block/scoreVideo`](Block_scoreVideo)** method.  

#### [`boxVideoParser`](nigeLab_libs_boxVideoParser)
(_WIP as of 2020-01-02_)  
This class is in charge of extracting trial/event/epoch/phase in an automated fashion for behavior videotaped in a way that contains an LED indicator of when the "trial" is running. There is a method to set a region of interest (ROI) for the pixels to set thresholds on the LED lighting up. Ultimately, this class should allow the automated export of a (**much-reduced in size**) subset of video frames as individual videos, which can then be handled much more easily by the other scoring interfaces (rather than the very-large high framerate videos from multiple GoPro angles, when 99% of the video is not of interest to the experiment).  

#### [`ChannelUI`](nigeLab_libs_ChannelUI)
This class is part of the "modular" interface design to `nigeLab`. It is simply a window with a dropdown box that gets the channel names from the current block or array of blocks. When a new channel is opened in the list, it emits a notification that the channel has been changed, which can be listened for by other classes that are used to handle analyses or curation of data that needs to be evaluated on a per-channel basis, such as the **[Spike Sorting UI](UI_Sort)**.  

#### [`DashBoard`](UI_Main)
Main **graphical user interface (GUI)** to visually interact with data linked via `nigeLab`. Hopefully convenient for those who dislike the Command Window.  

#### [`DiskData`](nigeLab_libs_DiskData)
Core library class for storing and accessing data that is saved to a disk file. Essentially, this acts a pointer that allows `nigeLab` to avoid loading too much data into RAM all at once.  

#### [`FeaturesUI`](nigeLab_libs_FeaturesUI)
User-interface that is accessed by the **[Spike Sorting UI](UI_Sort)** to give a graphical representation of features that have been estimated using snippets in short epochs around detected spike peaks.   

#### [`graphicsUpdater`](nigeLab_libs_graphicsUpdater)
This class updates graphic labels that display metadata tagged on a per-trial basis for [`nigeLab.Block/scoreVideo`](Block_scoreVideo). It works together with the [`behaviorInfo`](#behaviorInfo) class to make sure the desired trial metadata is displayed correctly next to the video display.  

#### [`HighDimsUI`](nigeLab_libs_HighDimsUI)
Idea borrowed from **[DataHigh](https://users.ece.cmu.edu/~byronyu/software/DataHigh/dimreduce_singletrial.html)**, except for visualizing high-dimensional spike features cluster space. Basically, we want to be able to "scroll" through all the wavelet features and find various orientations that allow us to understand if our spike clusters are well-separated in the given feature space. This class is invoked by the **[Spike Sorting UI](UI_Sort)** to populate another modular window that shows how rotating a given cluster along a given axis (feature) will change the "visible radius" (approximately) of each cluster.  

#### [`nigelBar`](nigeLab_libs_nigelBar)
Helper class that can be used to create a formatted "title bar" on a given interface.  

#### [`nigelButton`](nigeLab_libs_nigelButton)
Helper class that can be used to create a formatted "button" on a given interface. Follows the color-convention scheme used in the [`nigelDash`](UI_Main) interface by default.  

#### [`nigelPanel`](nigeLab_libs_nigelPanel)
Helper class that can be used to create a formatted uipanel for a given interface. Follows the color-convention scheme used in the [`nigelDash`](UI_Main) interface by default.  

#### [`nigelProgress`](nigeLab_libs_nigelProgress)
Helper class to create a formatted "progress bar" (used by the [`nigelDash`](UI_Main) interface only at this point). The bar can be canceled by clicking the red 'x', which hides it from the parent object. Each bar has an associated timer object, which is started using the `startBar` method. This timer can then be used to periodically update the progress of the bar by parsing the current tag of a job associated with the bar (if a job is run using parallel processing or on a remote), or using an event listener for the `ProgressChangedEvent` that is issued by [`nigeLab.Block/reportProgress`](Block_reportProgress) (if a job is run serially). `nigelProgress` bars are mediated by the [`remoteMonitor`](#remoteMonitor) class, so any bars that are added to an interface should be done so using the [`remoteMonitor`](#remoteMonitor) class.  

#### [`NotesUI`](nigeLab_libs_NotesUI)
Small application that can be used to enter in metadata about experiments after they were performed. Ideally, this is invoked on the constructor of each `nigeLab.Block` object to force the experimenter to make sure they have entered the metadata correctly (except most people find that annoying, so it's not). Notes entered here should follow the **[syntax](nigeLab_Syntax_Notes)** that allows dynamic variable creation and assignment of metadata to said variable names.  

#### [`ProgressCat`](nigeLab_libs_ProgressCat)
Class that indicates the completion of a process of interest by "animating" Nigel's whiskers, which are actually just time-shifted versions of some experimentally-obtained spike data. May be broken now since the `.svg` has been moved/removed. Federico doesn't like it but Max doesn't want to remove it from the repository yet.  

#### [`ProgressCircle`](nigeLab_libs_ProgressCircle)
Class that indicates the completion of a process of interest. Inspired by loading icon of [`simple_clust`](https://github.com/open-ephys/simpleclust).  

#### [`ratskull_plot`](nigeLab_libs_ratskull_plot)
Class to generate a stereotaxic spatial plot of a rat skull with objects of interest superimposed as a scatter that is normalized in units of millimeters relative to bregma. Useful for visualizing things, for example either with different colored scatter markers or different sizes of scatter markers, which may correspond to the known locations of implanted or acute electrodes.  

#### [`remoteMonitor`](nigeLab_libs_remoteMonitor)
Class that acts as an intermediate between a user-interface of interest and the [`nigelProgress`](#nigelProgress) class. Basically, it should be used in the constructor of a user-interface to initialize any number of `nigelProgress` progress bars (which are hidden as long as their index in `remoteMonitor` is NaN) that correspond to any `nigeLab.Block` object that is under consideration by the interface. Then, any time a job is run via the interface that uses data corresponding to a given `Block`, the `remoteMonitor/startBar` method should be invoked to start monitoring that job (if a job is submitted in parallel or remotely).  

#### [`SpikeImage`](nigeLab_libs_SpikeImage)
Class used by **[Spike Sorting UI](UI_Sort)** to display spikes without overlaying a million graphics objects onto a single plot. Instead, it uses the y-axis to quantize the spikes as if they were in an image, then displays the quantized "intensities" as pixels where many or few spikes crossed a given <relative-time-to-peak,amplitude> combination. Automatically colors different plots according to the default color scheme, so that waveforms of different clusters appear as different colors.  

#### [`splitMultiAnimalsUI`](nigeLab_libs_splitMultiAnimalsUI)
Class used to split blocks that were recorded simultaneously, as may occur during yolked experiments wherein one animal is a control that receives "random" stimuli in accordance to the exact same stimuli that are locked to the second (experimental) rat's behavior. Because of the hierarchical format of `nigeLab`, it is desirable to "split" the corresponding channels of a given recording; however, this may not always be done exactly in an identical way, so this interface allows the manual selection of a subset of channels from the original recording to be assigned to "Animal A," while a second subset of channels is assigned to "Animal B." The assignment is done from a Matlab `uiw.widget.Tree` object, wherein nodes containing the desired channels are dragged from the combined "multi-animal" block to the desired corresponding "individual animal" block. After the splitting is complete, `nigeLab` retains the information that these two animals were recorded "together" (since it may be desirable from an analytical standpoint), but puts the corresponding matfiles into separate folder hierarchies to keep them apart.  
  
In order to use this interface, the recording block **file** must follow a very specific [naming convention](nigeLab_Syntax_MultiAnimals), which typically requires that the `AnimalID` metadata field is split using "&&". For example, `R19-162&&R19-163_2019_12_31_1_Experimental&&Control.rhs` would split and assign R19-162 to "Animal A" and R19-163 to "Animal B"; in addition, if the corresponding metadata variable--see **[suggestions](nigeLab_Suggestions_Naming)**--is set, then R19-162 metadata for that variable will be 'Experimental' while R19-163 metadata for that variable will be 'Control'. See previous links in this section for more details.  

#### [`VideosFieldType`](nigeLab_libs_VideosFieldType)
Class used for the `.Videos` **[FieldType](nigeLab_Concepts_FieldType#videos)** of `nigeLab.Block`.  

#### [`vidInfo`](nigeLab_libs_vidInfo)
Class used in any **[Video UI](UI_Video)** to track information about the current video, such as current frame time or to interface with the `VideoReader` object and make sure it gets destroyed correctly on interface destruction (so that Matlab doesn't suddenly begin eating up RAM for apparently no reason).  

#### [`VidStreamsType`](nigeLab_libs_VidStreamsType)
Class that tracks **[VidStreams](nigeLab_Concepts_Field#VidStreams-back-to-list)**. This is a **[Field](nigeLab_Concepts_Field)** of `nigeLab.Block` that associates "pseudo-streams" that were extracted from video data (not the same as `Streams`, which are recorded directly by the acquisition hardware) with each [`VideosFieldType`](#VideosFieldType) object (elements of the `nigeLab.Block.Video` array that correspond to different videos from the recording).  
