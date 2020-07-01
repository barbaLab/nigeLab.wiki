# `FieldType`
(_Current as of: **2019-11-23**_)  
Each of the `Block` **[Fields](nigeLab_Concepts_Field)** belongs to a certain **[FieldType](nigeLab_Concepts_FieldType)**. These parameters are currently configured in **[nigeLab.defaults.Block](https://github.com/m053m716/ePhys_packages/wiki/nigeLab#blockm)**, using two cell arrays that must contain the same number of elements. There are currently **five** unique elements of **[FieldType](nigeLab_Concepts_FieldType)**.

## Channels
This **[FieldType](nigeLab_Concepts_FieldType)** denotes that its associated **[Field](nigeLab_Concepts_Field)** should be linked to each individual electrophysiological recording channel. Common elements are 'Raw' (unfiltered recordings) and 'LFP' (decimated, low-pass-filtered recordings). **Note:** 'Spikes' and its associated **[Field](nigeLab_Concepts_Field)** entries ('Clusters' etc.) are defined as `Channels` and not `Events` **[FieldType](nigeLab_Concepts_FieldType)** due to this association with each recording channel. They are parsed differently during initiation and extraction by `nigeLab` due to the different associated **[FileType](nigeLab_Concepts_FileType)** (`Hybrid` for 'Raw' and 'LFP' vs. 'Event' for 'Spike' and 'Clusters'). 

## Streams
This **[FieldType](nigeLab_Concepts_FieldType)** denotes that its associated **[Field](nigeLab_Concepts_Field)** elements are independent of the electrophysiological recording channels, but were still still "streamed" in some way during the recording (for example, an analog or digital channel that is synchronized with the electrophysiological acquisition system).

## Events
This **[FieldType](nigeLab_Concepts_FieldType)** denotes that its associated **[Field](nigeLab_Concepts_Field)** elements are asynchronous entries that occurred at certain instants during the recording. An example would be manually scored behavioral events of interest, or automatically parsed digital "LOW-to-HIGH" events in one of the `Streams` **`Field`** elements. To properly parse these for your experiment, you will need to reconfigure `nigeLab.defaults.Event`.

## Videos
This **[FieldType](nigeLab_Concepts_FieldType)** denotes that its associated **[Field](nigeLab_Concepts_Field)** array elements are members of the `nigeLab.libs.VidStreamsType` class. Each array element corresponds to a video file from a video detected at **`pars.VidFilePath`** during `Block` initialization. In order to properly detect associated `Videos` elements, make sure that **`pars.HasVideo`** is set to `true`. and **`pars.HasVidStreams`** are both 

## Meta
This **[FieldType](nigeLab_Concepts_FieldType)** denotes that its associated **[Field](nigeLab_Concepts_Field)** relates to metadata that typically has to be parsed in a unique fashion. By default, the **[Fields](nigeLab_Concepts_Field)** 'Time', 'Notes', and 'Probes' all fall into this **[FieldType](nigeLab_Concepts_FieldType)**. Links below denote how metadata is structured (by default) for each meta field:

* **[Probes](nigeLab_Block_Meta_Probes)**
* **[Notes](nigeLab_Block_Meta_Notes)**
* **[Time](nigeLab_Block_Meta_Time)**

# _Ideas_
* Make this an `enumeration` class so that it is easier to define (may be more trouble than it's worth). 