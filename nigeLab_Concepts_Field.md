# `Field`
(_Current as of **2019-11-23**_)  
These are the main categories of data that are held by a `Block` object. Because `Properties` cannot be assigned dynamically to a `Class` after construction, we chose to create a few "hard-coded" **[FieldTypes](nigeLab_Concepts_FieldType)** that are struct `Properties` of the `Block` class. Each **[Field](nigeLab_Concepts_Field)**, which describes a type of data that you may wish to associate with your experiment or recording, is assigned to a **[FieldType](nigeLab_Concepts_FieldType)**. The choice of **[FieldType](nigeLab_Concepts_FieldType)** associated with a **[Field](Field)** depends upon the type of data for that **[Field](nigeLab_Concepts_Field)**. At present, there are **twenty** default values of **[Field](nigeLab_Concepts_Field)**, although not all may be used in each recording.  

**Note:** if you are developing methods for nigeLab that require reference to a particular **[Field](Field)** that is not linked dynamically (the field name is "hard-coded" into the method), then **please** use the **[checkCompatibility](nigeLab_Block_checkCompatibility)** method and reference the "hard-coded" field as a check.


***

# **`Field`** Defaults 
A list of **[Fields](nigeLab_Concepts_Field)** in use by default for the **[KUMC & IIT collaboration](https://github.com/m053m716/ePhys_packages/wiki/collaborations)**.

## Contents ##

1. [Raw](#Raw-back-to-list)
2. [Filt](#Filt-back-to-list)
3. [CAR](#CAR-back-to-list)
4. [LFP](#LFP-back-to-list)
5. [Artifact](#Artifact-back-to-list)
6. [Spikes](#Spikes-back-to-list)
7. [SpikeFeatures](#SpikeFeatures-back-to-list)
8. [Clusters](#Clusters-back-to-list)
9. [Sorted](#Sorted-back-to-list)
10. [DigIO](#DigIO-back-to-list)
11. [AnalogIO](#AnalogIO-back-to-list)
12. [DigEvents](#DigEvents-back-to-list)
13. [VidStreams](#VidStreams-back-to-list)
14. [Stim](#Stim-back-to-list)
15. [DC](#DC-back-to-list)
16. [Time](#Time-back-to-list)
17. [Notes](#Notes-back-to-list)
18. [Probes](#Probes-back-to-list)
19. [Video](#Video-back-to-list)
20. [ScoredEvents](#ScoredEvents-back-to-list)


***


### Raw ([back to list](#contents)) ###
Each element of `Raw` corresponds to the anti-aliased, but otherwise unfiltered, "raw" electrophysiological recording data taken using high-gain bioamplifiers such as provided by **[Intan](http://www.intantech.com/)** or **[TDT](https://www.tdt.com/)**. A single element contains data from one electrode channel.  
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### Filt ([back to list](#contents)) ###
Each element of `Filt` corresponds to the **unit-filtered** (300-5,000 Hz bandpass) electrophysiological recording data taken using high-gain bioamplifiers such as provided by **[Intan](http://www.intantech.com/)** or **[TDT](https://www.tdt.com/)**. A single element contains data from one electrode channel.  
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### CAR ([back to list](#contents)) ###
Each element of `CAR` corresponds to the **unit-filtered** (300-5,000 Hz bandpass) electrophysiological recording data taken using high-gain bioamplifiers such as provided by **[Intan](http://www.intantech.com/)** or **[TDT](https://www.tdt.com/)**. A single element contains data from one electrode channel. `CAR` is identical to `Filt`, except that it has the common mode noise (estimated as the ensemble average for all channels on an array) removed from each element.  
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### LFP ([back to list](#contents)) ###
Each element of `LFP` corresponds to the **decimated** (**fs** = 1,000 Hz), anti-aliased electrophysiological recording data taken using high-gain bioamplifiers such as provided by **[Intan](http://www.intantech.com/)** or **[TDT](https://www.tdt.com/)**. A single element contains data from one electrode channel. `CAR` is identical to `Filt`, except that it has the common mode noise (estimated as the ensemble average for all channels on an array) removed from each element. An example of modifying the decimation cascade parameters is located **[here](LFP_Decimation_Example)**. 
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### Artifact ([back to list](#contents)) ###
Event data that indicates when detected spike parameters met thresholds for automatic artifact rejection.
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 0 (Channel-Related Event)
  + _`value`_: Amplitude of the artifact event
  + _`ts`_: Time stamp (seconds) of event occurrence relative to start of `Channels` recording

### Spikes ([back to list](#contents)) ###
Event data that indicates the timing of putative extracellular-detected action potentials from nearby cells.
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 0 (Channel-Related Event) 
  + _`value`_: Integer denoting spike cluster
  + _`tag`_: Integer key to qualitative descriptor (e.g. "Large Single Unit," etc.)
  + _`ts`_: Time stamp (seconds) of event occurrence relative to start of `Channels` recording
  + _`snippet`_: `CAR` samples from 0.4 ms prior to 0.8 ms after the spike peak

### SpikeFeatures ([back to list](#contents)) ###
Event data for the computed features of channel-related spiking activity. Has same dimensions as `Spikes`.
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 0 (Channel-Related Event) 
  + _`snippet`_: Coefficients describing `Spikes` waveforms, using methods such as **PCA** or **wavelet decomposition**.

### Clusters ([back to list](#contents)) ###
Event data for the auto-clustering results performed after spike detection. Has same dimensions as `Spikes`.
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 0 (Channel-Related Event) 
  + _`value`_: Integer for automatic assignment of **[Spikes](#Spikes-back-to-list)** _`value`_

### Sorted ([back to list](#contents)) ###
Event data for the results of manual spike cluster curation. Has same dimensions as `Spikes`.
* **`FieldType`**: [Channels](nigeLab_Concepts_FieldType#Channels)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 0 (Channel-Related Event) 
  + _`value`_: Integer for curated assignment of **[Spikes](#Spikes-back-to-list)** _`value`_

### DigIO ([back to list](#contents)) ###
Data streams that take discrete states (typically, from **TTL** inputs or outputs) and are synchronously acquired during the electrophysiological recordings (e.g. thresholded beam breaks; button press states; logic signals from pulse generator such as **[Master-8 or Master-9](http://www.ampi.co.il/)**; etc.)
* **`FieldType`**: [Streams](nigeLab_Concepts_FieldType#Streams)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### AnalogIO ([back to list](#contents)) ###
Data streams that take "continuous" states and are synchronously acquired during the electrophysiological recordings (e.g. non-thresholded IR beam breaks; force-sensitive resistors; any amplifier channel routed to the DAC for use with the **[FSM Detector](https://github.com/m053m716/Intan-DAC-State-Machine-Detector)** (paper **[link](https://iopscience.iop.org/article/10.1088/1741-2552/ab3319/meta)**); etc.)
* **`FieldType`**: [Streams](nigeLab_Concepts_FieldType#Streams)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### DigEvents ([back to list](#contents)) ###
Events parsed from `DigIO` or `AnalogIO` (e.g. timestamps of button presses, trials, etc.)
* **`FieldType`**: [Streams](nigeLab_Concepts_FieldType#Streams)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 1 (Recording-Associated Events)
  + _`value`_: Integer indicating some metadata about the trial
  + _`tag`_: Could be the same as _`value`_, this will depend on the workflow set-up
  + _`ts`_: Time stamp (seconds) of event occurrence relative to start of `Channels` recording
  + _`snippet`_: Empty by default, but could include things like spike rate estimates in epochs around each event.

### VidStreams ([back to list](#contents)) ###
Like **[Video](#Video-back-to-list)**, the **`VidStreams`** **[[Field]]** is _unique_ in that there is not actually any explicit struct field named **`'VidStreams'`**. Instead, the `VidStreams` corresponding to the _k-th_ **`Video`** can be accessed using the `VidStreamsType` object indexed at `Block.Videos(k).at`; this is because of the unique nature of this kind of data. Any streams that correspond 1:1 with video frames (e.g. some kind of value that is parsed directly from the video, such as a markerless tracking label) are parsed and added here if the configuration is set up correctly in **[nigeLab.defaults.Block](nigeLab#blockm)** and **[nigeLab.defaults.Video](nigeLab#videom)**. Because high frame-rate/pixel-count videos (e.g. those taken using any of the **GoPro Hero** series) are automatically "chunked" into several files, there may be multiple videos for even a single camera source. Each **`Video`** does not necessarily have to contain any **`VidStreams`**, but could also contain multiple **`VidStreams`** such that the _i-th_ **`VidStreams`** of the _k-th_ **`Video`** is indexed at `Block.Videos(k).at(i).data`. For more information about **`VidStreams`**, see **[setting up VidStreams parsing](syntax_vidstreams)**. 
* **`FieldType`**: [Videos](nigeLab_Concepts_FieldType#Videos)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### Stim ([back to list](#contents)) ###
For experiments involving the **[KUMC & IIT collaborations](collaborations)**, there is often the involvement of closed-loop delivery of **intracortical microstimulation (ICMS)**. Because each stimulus pulse has its own associated parameters, such as the total number of pulses delivered per trigger; the amplitude of current delivered; and the location of stimulus delivery, a separate **[[Field]]** was created to isolate **`Stim`** from `DigEvents` (although in theory they could be grouped together).
* **`FieldType`**: [Streams](nigeLab_Concepts_FieldType#Streams)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### DC ([back to list](#contents)) ###
The Intan **[RHS](http://intantech.com/products_RHS2000.html)** headstages associated with the **[Intan Stimulation and Recording Controller](http://intantech.com/stim_record_controller.html)** have low-gain amplifiers that allow the low-resolution acquisition of DC potentials.
* **`FieldType`**: [Streams](nigeLab_Concepts_FieldType#Streams)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### Time ([back to list](#contents)) ###
Although this is essentially a `Streams` type, because it should be present in **every** recording (as a "quick reference" for time so that various other streams can be synchronized easily), the `Time` **[[Field]]** gets its own unique entry as a `Meta` **[[FieldType]]**. This is typically a stream of times related to every amplifier sample, so it should have the same number of samples as any of the `Channels` or `Streams` elements.
* **`FieldType`**: [Meta](nigeLab_Concepts_FieldType#Meta)
* **`FileType`**: [Hybrid](nigeLab_Concepts_FileType#Hybrid)

### Notes ([back to list](#contents)) ###
Metadata included in `notes.txt`. See **[formatting notes](syntax_notes)** for more details.
* **`FieldType`**: [Meta](nigeLab_Concepts_FieldType#Meta)
* **`FileType`**: [Other](nigeLab_Concepts_FileType#Other) -- _(e.g. *.txt)_

### Probes ([back to list](#contents)) ###
Metadata that relates to the probe spatial layout for microwire or microelectrode arrays. May include information that associates **intracortical-microstimulation (ICMS)** somatotopy with each channel, for example. See **[formatting probe layouts](syntax_probes)** for more details.
* **`FieldType`**: [Meta](nigeLab_Concepts_FieldType#Meta)
* **`FileType`**: [Other](nigeLab_Concepts_FileType#Other) -- _(e.g. *.csv, *.xls, *.xlsx, etc.)_

### Video ([back to list](#contents)) ###
Like **[VidStreams](#VidStreams-back-to-list)**, the **`Video`** **[Field](nigeLab_Concepts_Field)** is _unique_ in that there is not actually any explicit struct field named **`'Video'`**. Instead, the _k-th_ element of `Video` can be accessed using the `VideosFieldType` object indexed at `Block.Videos(k).v`; this is because of the unique nature of this kind of data. Any videos associated with the recording are parsed and added here if the configuration is set up correctly in **[nigeLab.defaults.Block](nigeLab#blockm)** and **[nigeLab.defaults.Video](nigeLab#videom)**. Because high frame-rate/pixel-count videos (e.g. those taken using any of the **GoPro Hero** series) are automatically "chunked" into several files, there may be multiple videos for even a single camera source. 
* **`FieldType`**: [Videos](nigeLab_Concepts_FieldType#Videos)
* **`FileType`**: [Other](nigeLab_Concepts_FileType#Other) -- _(e.g. *.mp4, *.avi, etc.)_

### ScoredEvents ([back to list](#contents)) ###
Events parsed from Video Scoring or in some other "curated" manner (e.g. Grasp Onset from video frames, etc.)
* **`FieldType`**: [Streams](nigeLab_Concepts_FieldType#Streams)
* **`FileType`**: [Event](nigeLab_Concepts_FileType#Event)
  + _`type`_: 1 (Recording-Associated Events)
  + _`value`_: Integer indicating some metadata about the trial
  + _`tag`_: Could be the same as _`value`_, this will depend on the workflow set-up
  + _`ts`_: Time stamp (seconds) of event occurrence relative to start of `Channels` recording
  + _`snippet`_: Empty by default, but could include things like spike rate estimates in epochs around each event.
