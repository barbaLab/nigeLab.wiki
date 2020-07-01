# `+nigeLab`
(_Current as of: **2019-11-23**_)


***


## Classes
Classes kept at this level of the package are primarily supposed to be inheritors of the `nigelObj` **[superclass](nigelObj)** (_work-in-progress_), except for the `Sort` class, which may see frequent use in practice and was kept at this level to prevent cumbersome 'dot'-indexing.  

### `Tank`
Hierarchically, the top-level `Parent` object within the `nigeLab` relational framework. A `Tank` may contain one or more `Animal` objects and is used to organize experiments.

### `Animal`
Hierarchically, `Animal` links `Tank` to `Block` classes. Each `Animal` may have multiple recording `Block` objects that could either be different recording epochs within the same acute preparation, or may reflect recordings made on different days for chronically-implanted animals.

### `Block`
The fundamental "building-block" of `nigeLab`, the `Block` class keeps track of metadata for a given recording and its methods are what do the basic data manipulation and access for different kinds of data that are tracked within `nigeLab`. Links to data are achieved primarily through the use of user-configurable **[defaults](https://github.com/m053m716/ePhys_packages/wiki/nigeLab#defaults)** that gather data from categories defined by combinations of **[Fields](nigeLab_Concepts_Field)** and **[FieldTypes](nigeLab_Concepts_FieldType)**.


***


## Sub-Packages ##
**Contents**
* [+defaults](#defaults)
* [+evt](#evt)
* [+libs](#libs)
* [+sounds](#sounds)
* [+utils](#utils)
* [+workflow](#workflow)

***


### **`+defaults`**
This is the main package that has quite a few files in it. Currently, this acts in a capacity similar to a `+config`, but in the future it should retain its state of just being the "default parameters" as opposed to the "configured parameters." Some of the more important `+defaults` are listed below, but for more thorough documentation, check **[here](nigeLab_defaults)** as well as looking at documentation within functions of the package (particularly for examples of how metadata parsing variables should be set up). 

#### `Block.m`
This is where most of the necessary parameter defaults are set (they relate to `Block` objects, which are the main class used to link data in `nigeLab`). Importantly, both **[Fields](nigeLab_Concepts_Field)** and **[FieldType](nigeLab_Concepts_FieldType)** are configured here, as well as **[File Types](nigeLab_Concepts_FileType)**. `FileNames` and `FolderNames` must contain the same number of elements as the previous variables; they are used in setting up the `Block` disk file hierarchy. The `TAG` variable is a struct that configures how naming conventions are parsed elsewhere, but probably shouldn't be changed.

#### `Events.m`
This is where parameters are configured for members of the **`Events`** **[FieldType](nigeLab_Concepts_FieldType)**. Click **[here](EventsParsing)** for details about how to configure the relevant variables.

#### `Queue.m`
This is really only important if you are taking advantage of the Matlab `Parallel Processing` and `Distributed Computing` toolboxes. If you would like to run everything serially, just change **`pars.UseParallel`** to false and **`pars.UseRemote`** to false. We use `nigeLab` to run some of the more memory-intensive methods (`doRawExtraction` and `doAutoClustering` being the chief use-cases) on the University of Kansas Medical Center **Isilon** computing cluster. If you have access to the **Isilon** and would like to use `nigeLab`, then **`pars.UNCPath.RecDir`** and **`pars.UNCPath.SaveLoc`** must be configured here to reflect your internal mapping to the **Isilon** drives. You also may have a different naming convention for the **Matlab Job Server(s)** that run the remote job queue; in that case, you will need to change **`pars.ClusterList`** to reflect the job server names.  

#### `SD.m`
Spike-detection parameter defaults are set here. With no re-configuration, the default spike detection uses a threshold-based peak-finding strategy on the **[smoothed nonlinear energy operator (SNEO)](https://ieeexplore.ieee.org/document/661266)**. The current auto-clustering strategy uses the wavelet-based super-paramagnetic clustering algorithm developed by the **[Quiroga Lab](https://github.com/csn-le/wave_clus)**, but has not been configured in our code to return optimal cluster groupings. Other options can be set according to comments next to each field of the **`pars`** struct in `nigeLab.defaults.SD`.

#### `Video.m`
Defaults for parsing `VidStreams` (`Videos` **[FieldType](nigeLab_Concepts_FieldType)**) are set in this file. At a high-level, it is important that the dynamic variables (and associated data) parsed from your video file naming convention match up to those parsed from your `Block` naming convention, or `nigeLab` will not be able to associate the correct video files to your electrophysiological recordings. Click **[here](nigeLab_Parsing_VidStreams)** for details about how to configure the relevant variables.

***  

### **`+evt`**
This package contains all the custom classes associated with `Event` notifications issued by `nigeLab` classes. Each file is a class that is a sub-class of the Matlab `event.EventData` super-class. For a complete list of `+evt` classes and their associated `Event` notifications and sources, click **[here](nigeLab_evt)**.


*** 

### **`+libs`**
Library of "helper" classes for `nigeLab`. The most important two are listed below. Click **[here](nigeLab_libs)** for the full list of library classes.

#### `DashBoard` 
Main **[GUI](UI_Main)** to visually interact with data linked via `nigeLab`. Hopefully convenient for those who dislike the Command Window.

#### `DiskData`
Core library class for storing and accessing data that is saved to a disk file. Essentially, this acts a pointer that allows `nigeLab` to avoid loading too much data into RAM all at once. Click **[here](nigeLab_libs_DiskData)** for more details.

***  

### **`+sounds`**
This is just a frivolous package that **MM** made to play notification sounds, such as the bell that rings when a job queued to a remote server is completed. Any modifications that make use of such notifications should make go here, in an attempt to try to keep the format similar for convenience. Specific details are **[here](nigeLab_sounds)**.

*** 

### **`+utils`**  
Functions and classes in **`+utils`** include all of the open-source code that we have **[taken advantage](Acknowledge_Packages)** of in building `nigeLab`. Typically, instead of adding a helper function to a particular file, by convention that utility goes here, in case it needs to be used in some other "parallel" method as well (such as **`nigeLab.utils.initChannelStruct`**). For a complete list of utilities, click **[here](nigeLab_utils)**.


***  

### **`+workflow`**
Functions in the **[+workflow](nigeLab_workflow)** package are used to make it easier to incorporate ad hoc workflows into the `nigeLab` format. Custom code written to integrate your personal workflow into `nigeLab` should go in this package. Handles to functions in this package can be assigned to fields of the `Block` struct property, **`MatFileWorkflow`**.  

Functions belong to one of three core types (fields of **`MatFileWorkflow`**): *ReadFcn*, *ConvertFcn*, or *ExtractFcn*. Any _ad hoc_ function added to **`+workflow`** should follow rules defined **[here](nigeLab_workflow#conventions)**. 


***  

## Other ##  
There are ~three~ two additional sub-folders at this level: ~**[img](#img)**~, **[setup](#setup)**, and **[temp](#temp)**. 

### `img` ###
~Contains all the beautiful images of **Nigel** himself! Also contains some images for documentation and poor attempts to animate Nigel's whiskers using real data.~ _(Moved **[here](https://github.com/m053m716/img_docs/tree/master/nigeLab)** on 2020-01-02)_

### `setup` ### 
Contains an **[installation](Startup_Install)** script, as well as a **[demo](Startup_Install_Demo)** script and associated (zipped) data from a short experimental recording.

### `temp` ###
Temporary files, such as those created during **[SPC](Block_doAutoClustering)** go here.

