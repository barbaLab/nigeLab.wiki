# **`+defaults`**
> _Functions for customizing `+nigeLab` based on your workflow_

## Table of `+defaults` Functions ##
|     |     |     |     |
|:---:|:---:|:---:|:---:|
|[`Animal.m`](#Animalm)|[`AutoClustering.m`](#AutoClusteringm)|[`Block.m`](#Blockm)|[`doActions.m`](#doActionsm)|
|[`Event.m`](#Eventm)|[`Experiment.m`](#Experimentm)|[`Filt.m`](#Filtm)|[`LFP.m`](#LFPm)|
|[`nigelColors.m`](#nigelColorsm)|[`Notifications.m`](#Notificationsm)|[`Plot.m`](#Plotm)|[`Probe.m`](#Probem)|
|[`Queue.m`](#Queuem)|[`SD.m`](#SDm)|[`Shortcuts.m`](#Shortcutsm)|[`Sort.m`](#Sortm)|
|[`Sync.m`](#Syncm)|[`Tank.m`](#Tankm)|[`TDT.m`](#TDTm)|[`Tempdir.m`](#Tempdirm)|
|[`Video.m`](#Videom)||||
|||||

## `+defaults` Summaries ##

### [`Animal.m`](nigeLab_defaults_Animal) ###
Has a few fields for initializing `nigeLab.Animal` that are primarily used in the constructor or during the [`nigeLab.Tank/addAnimal()`](Tank_addAnimal) method.
* Click **[here](nigeLab_defaults_Animal)** for a list of all parameters and more-detailed explanations.  

### [`AutoClustering.m`](nigeLab_defaults_AutoClustering) ###
This contains the parameters controlling `nigeLab.Block/doAutoClustering()` method for aggregating spikes detected on the same channel into "clusters" based on the similarity of the filtered extracellular waveform in short (~1-2 ms) epochs around the detected spike peak. Because different parameters are associated with different methods for automated clustering, there is a "special" `+AutoClustering` package as well. It currently (_2020-01-02_) contains parameters for two clustering methods (which are selected by `pars.MethodName` in `~/+defaults/AutoClustering.m`):
* **`'KMEANS'`**: Typically this runs more-quickly. Generates `pars.MaxNClus` (currently, 9) clusters using k-means.
  + Click **[here](nigeLab_defaults_AutoClustering_KMEANS)** for a list of parameters and more-detailed explanations.
* **`'SPC'`**: Can take substantially longer depending on parameters. Has many parameters.
  + Click **[here](nigeLab_defaults_AutoClustering_SPC)** for a list of parameters and more-detailed explanations.  

### [`Block.m`](nigeLab_defaults_Block) ###
This is where most of the necessary parameter defaults are set (they relate to `Block` objects, which are the main class used to link data in `nigeLab`). Importantly, both **[Fields](nigeLab_Concepts_Field)** and **[FieldType](nigeLab_Concepts_FieldType)** are configured here, as well as **[File Types](nigeLab_Concepts_FileType)**. `FileNames` and `FolderNames` must contain the same number of elements as the previous variables; they are used in setting up the `Block` disk file hierarchy. The `TAG` variable is a struct that configures how naming conventions are parsed elsewhere, but probably shouldn't be changed.
* Click **[here](nigeLab_defaults_Block)** for a list of all parameters and more-detailed explanations.  

### [`doActions.m`](nigeLab_defaults_doActions) ###
This is used by the [`nigeLab.Block/checkActionIsValid()`](Block_checkActionIsValid) method to return "dependencies" for doActions. Each parameter (field) is the name of some _`doMethod`_. Each field contains a struct with the following fields:
* `'required'` :  cell array of fields that must evaluate to 'true' from [`nigeLab.Block/updateParams()`](Block_updateParams) method. Otherwise, that _`doMethod`_ will throw an error when called.
* `'enabled'`  :  true or false. If false, will be greyed out in the [nigelDash](UI_Main) context-menu that appears when right-clicking a `Block` to run a _`doMethod`_.
* Click **[here](nigeLab_defaults_doActions)** for a list of all parameters and more-detailed explanations.  

### [`Event.m`](nigeLab_defaults_Event) ###
This is where parameters are configured for members of the **`Events`** **[FieldType](nigeLab_Concepts_FieldType)**. 
* Click **[here](nigeLab_Parsing_Event)** for details about how to configure the relevant variables.
* Click **[here](nigeLab_defaults_Event)** for a list of all parameters and more-detailed explanations.  

### [`Experiment.m`](nigeLab_defaults_Experiment) ###
This is where parameters that are ubiquitous to your experimental workflow (such as relating to the default acquisition system in use at your lab, which may be less-likely to change than other parameters). It also contains the parameter `pars.File`, which by default points to `'Experiment.txt'` (also located in `~/+defaults/`). This file provides a "default" template for initializing experimental metadata that can be entered with [`nigeLab.libs.NotesUI`](nigeLab_libs#NotesUI) via the [`nigeLab.Block/takeNotes()`](Block_takeNotes) method. To create other default files, just make a text file in the same location (see: **[parsing Notes metadata](nigeLab_Parsing_Notes)**), and then change `pars.File` to the name of that file instead. In this way, you can have several different "default notes" templates (they do not even have to be in `~/+defaults/`, but if you do not put them there make sure you specify the full filename to the template instead of just the name of the file).
* Click **[here](nigeLab_defaults_Experiment)** for a list of all parameters and more-detailed explanations.  

### [`Filt.m`](nigeLab_defaults_Filt) ###
This is where the unit band-pass filter parameters are set and where the filter is created according to the sample rate used by your acquisition system. By default, the created filter is an elliptical IIR band-pass filter with the pass band for the design set between 300 Hz to 3000 Hz, stop-band attenuation set to 70 dB, and pass-band ripple set to 0.1 dB.  
* Click **[here](nigeLab_defaults_Filt)** for a list of all parameters and more-detailed explanations.  

### `LFP.m` ###
The only settings here relate to the cascaded anti-aliasing low-pass filters that are applied during the decimation of local field potential (LFP) signals (since in that case, we are only interested in signals that are substantially less than 1,000 Hz, but most signals are acquired at 20 or 30 kHz). As such, the only two parameters to change are:
* `pars.DecimateCascadeM = [5 3 2]`
  + Each element corresponds to a decimation factor. For 3-elements, the signal will be decimated 3 times (in this case: first by a factor of 5, then by a factor of 3, then by a factor of 2, yielding a 30-times decimated signal).
* `pars.DecimateCascadeN = [3 5 5]`
  + Each element matches the corresponding element from `pars.DecimateCascadeM` and indicates the Chebyshev low-pass filter order to use for anti-aliasing. 
  + If you are having trouble with pass-band ripple in the LFP, you can add more cascaded elements to reduce the filter order here during decimation (but I think this is unlikely to need changes).  

### `nigelColors.m` ###
Please do not change the colors! **Nigel** would be sad! In all seriousness, this is just where different colors are defined so that the color scheme for different UI elements is "standardized." So instead of arbitrarily defining a shade of green for one UI and then using a slightly different one elsewhere, it is better to just to use this function for reference (for example, if you want green): 
> ```matlab
> col = nigeLab.defaults.nigelColors('g');
> fig = figure('Color',col); % Uses standard "green"
> ```
To see a list of all color shortcuts, enter:
> ```matlab
> nigeLab.defaults.nigelColors('help');
> ```  

### [`Notifications.m`](nigeLab_defaults_Notifications) ###
Parameters for notifying the end-user via the Command Window or "progress" interfaces are located here. There are also some parameters, such as `pars.DBLoc` and `pars.DBFile` that are for troubleshooting and debugging on the Remote if needed. It should be unlikely that there is much need to change parameters in this file frequently.
* Click **[here](nigeLab_defaults_Notifications)** for a list of all parameters and more-detailed explanations.  

### [`Plot.m`](nigeLab_defaults_Plot) ###
This contains parameters for use with various kinds of graphical `plot` methods. It may be removed in the future and replaced with something more specific, depending on how development of those methods goes.
* Click **[here](nigeLab_defaults_Plot)** for a list of all parameters and more-detailed explanations.  

### [`Probe.m`](nigeLab_defaults_Probe) ###
There are not very many parameters to change here, but one that may change depending on your local machine configuration is **`pars.ElectrodesFolder`**, which is the folder containing _probe configuration files_ used for all recordings. The general strategy is that the probe metadata (e.g. the `ProbeID`) is associated with each recording in some way (this can be done using the `nigeLab.libs.NotesUI` in [`nigeLab.Block/takeNotes()`](Block_takeNotes), for example). The `ProbeID` then allows you to associate a _probe configuration file_ with a specific `nigeLab.Block`. A default `Probes.xlsx` file is provided in `~/+defaults/` to show what a probe configuration file might look like. This file is also used as the default in initializing new _probe configuration files_ when the metadata parsing cannot find a probe matching the `ProbeID` associated with your `nigeLab.Block`.  
  
For more information, click **[here](nigeLab_Parsing_Probes)** to read about setting up _probe configuration files_ and how this information is associated with your data. 
* Click **[here](nigeLab_defaults_Probe)** for a list of all parameters and more-detailed explanations.  

### [`Queue.m`](nigeLab_defaults_Queue) ###
This is really only important if you are taking advantage of the Matlab `Parallel Processing` and `Distributed Computing` toolboxes. If you would like to run everything serially, just change **`pars.UseParallel`** to false and **`pars.UseRemote`** to false. We use `nigeLab` to run some of the more memory-intensive methods (`doRawExtraction` and `doAutoClustering` being the chief use-cases) on the University of Kansas Medical Center **Isilon** computing cluster. If you have access to the **Isilon** and would like to use `nigeLab`, then **`pars.UNCPath.RecDir`** and **`pars.UNCPath.SaveLoc`** must be configured here to reflect your internal mapping to the **Isilon** drives. You also may have a different naming convention for the **Matlab Job Server(s)** that run the remote job queue; in that case, you will need to change **`pars.ClusterList`** to reflect the job server names.
* Click **[here](nigeLab_defaults_Queue)** for a list of all parameters and more-detailed explanations.  

### [`SD.m`](#nigeLab_defaults_SD) ###
Spike-detection parameter defaults are set here. With no re-configuration, the default spike detection uses a threshold-based peak-finding strategy on the **[smoothed nonlinear energy operator (SNEO)](https://ieeexplore.ieee.org/document/661266)**. The current auto-clustering strategy uses the wavelet-based super-paramagnetic clustering algorithm developed by the **[Quiroga Lab](https://github.com/csn-le/wave_clus)**, but has not been configured in our code to return optimal cluster groupings. Other options can be set according to comments next to each field of the **`pars`** struct in `nigeLab.defaults.SD`.  

### [`Shortcuts.m`](#nigeLab_defaults_Shortcuts) ###
"Shortcuts" for making indexing expressions more compact are enumerated here. Please don't change these settings, as modifications can cause terrible problems with the overloaded `nigeLab.Block/subsref()` and `nigeLab.Block/subsasgn()` methods. In general, these allow more compact expressions, such as:
> ```matlab
> blockObj = nigeLab.Block(); % Make Block
> blockObj.doRawExtraction(); % Extract raw data
> % Get samples 17 to 250 of channel-3:
> data = blockObj.Channels(3).Raw.data(17:250); 
> % This also works:
> data = blockObj.raw(3,17:250); % convenient
> ```
* If you still would like to make changes to `Shortcuts.m`, click **[here](nigeLab_defaults_Shortcuts).  

### [`Sort.m`](#nigeLab_defaults_Sort) ###  
This function contains defaults associated with `nigeLab.Sort()`, the modular **[spike-sorting interface](UI_Sort)**. It is most-likely that you would only want to change the following parameters to make it more convenient for your local machine:
* `pars.InFileDefDir`: this can be changed to your preferred "default Block location"
* `pars.TagOpts`: you may have other qualitative tags you prefer to associate with your clusters. Add or change those as elements of this cell array.  
  
* Click **[here](nigeLab_defaults_Sort)** for a list of all parameters and more-detailed explanations.  

### [`Sync.m`](#nigeLab_defaults_Sync) ###
_(WIP: This may contain more parameters when the [`nigeLab.Block/alignVideoLED()`](Block_alignVideoLED) is implemented. For now it only has `pars.DeBounce` (debounce time in milliseconds), and `pars.ID` which I am pretty sure is deprecated)_ 

### [`Tank.m`](#nigeLab_defaults_Tank) ###
Like [`~/+defaults/Animal.m`](#Animalm), this function does not contain too many parameters. You may find it useful to modify `pars.DefaultSaveLoc` and `pars.DefaultTankLoc` to reflect your local machine's paths. 
* Click **[here](nigeLab_defaults_Tank)** for a list of all parameters and more-detailed explanations.  

### [`TDT.m`](#nigeLab_defaults_TDT) ###
Because some TDT circuits have different stream naming conventions, this file was created to allow more flexibility in parsing experimental data acquired using the TDT system specifically. 
* Click **[here](nigeLab_defaults_TDT)** for a list of all parameters and more-detailed explanations.  

### `Tempdir.m` ###
This is more of a utility than anything; basically it just makes sure that the folder `temp` exists at the same level as `~/+defaults/` (in case an algorithm that creates files in that location is run on a new repository, for example).  

### [`Video.m`](#nigeLab_defaults_Video) ###
Defaults for parsing `VidStreams` (`Videos` **[FieldType](nigeLab_Concepts_FieldType)**) are set in this file. At a high-level, it is important that the dynamic variables (and associated data) parsed from your video file naming convention match up to those parsed from your `Block` naming convention, or `nigeLab` will not be able to associate the correct video files to your electrophysiological recordings. Click **[here](nigeLab_Parsing_VidStreams)** for details about how to configure the relevant variables.
* Click **[here](nigeLab_defaults_Video)** for a list of all parameters and more-detailed explanations.   