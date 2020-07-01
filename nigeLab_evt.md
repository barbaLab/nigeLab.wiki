## **`+evt`**
> *Subclassed event-related data objects from the Matlab superclass `event.EventData`*  

### Contents ###

#### Table of `EventData` Classes ####
|     |     |     |     |
|:---:|:---:|:---:|:---:|
|[`assignClus`](#assignClus)|[`barCleared`](#barCleared)|[`barStarted`](#barStarted)|[`barStopped`](#barStopped)|
|[`figButtonUp`](#figButtonUp)|[`jobCompleted`](#jobCompleted)|[`progressChanged`](#progressChanged)|[`spikeAxesClicked`](#spikeAxesClicked)|
|[`splitCompleted`](#splitCompleted)|[`statusChanged`](#statusChanged)|[`toggleClusterVisible`](#toggleClusterVisible)|[`treeSelectionChanged`](#treeSelectionChanged)|
|||||

#### Table of `Events` (from `notify`) ####
Each custom `EventData` can be "seen" by objects listening to the corresponding `Event` issued by `Source`.

|Event|EventData|Source|
|:---:|:-------:|:----:|
|**`ClassAssigned`**|[`assignClus`](#assignClus)|[`nigeLab.libs.FeaturesUI`](nigeLab_libs#FeaturesUI), [`nigeLab.libs.SpikeImage`](nigeLab_libs#SpikeImage)|
|**`StateChanged`**|[`barCleared`](#barCleared), [`barStarted`](#barStarted), [`barStopped`](#barStopped)|[`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress)|
|**`JobCompleted`**|[`jobCompleted`](#jobCompleted)|[`nigeLab.libs.remoteMonitor`](nigeLab_libs#remoteMonitor) (from [`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress))|
|**`ProgressChanged`**|[`progressChanged`](#progressChanged)|[`nigeLab.Block/reportProgress()`](Block_reportProgress)|
|**`SpikeAxesSelected`**|[`spikeAxesClicked`](#spikeAxesClicked)|[`nigeLab.libs.SpikeImage`](nigeLab_libs#SpikeImage)|
|**`SplitCompleted`**|[`splitCompleted`](#splitCompleted)|[`nigeLab.libs.splitMultiAnimalsUI`](nigeLab_libs#splitMultiAnimalsUI)|
|**`StatusChanged`**|[`statusChanged`](#statusChanged)|[`nigeLab.Block/updateStatus()`](Block_updateStatus)|
|**`VisionToggled`**|[`toggleClusterVisible`](#toggleClusterVisible)|[`nigeLab.libs.SpikeImage`](nigeLab_libs#SpikeImage)|
|**`TreeSelectionChanged`**|[`treeSelectionChanged`](#treeSelectionChanged)|[`nigeLab.libs.DashBoard/treeSelectionFcn()`](nigeLab_libs#DashBoard)|
| | | |

---

### Summary of Event Classes ###

#### [`assignClus`](nigeLab_evt_assignClus) ####
Event for assigning subset of spikes to a cluster. Issued from the **`ClassAssigned`** event of [`nigeLab.libs.FeaturesUI`](nigeLab_libs#FeaturesUI) or [`nigeLab.libs.SpikeImage`](nigeLab_libs#SpikeImage) when a subset of spikes from one cluster is assigned to a new cluster, typically in the **[`nigeLab.Sort`](UI_Sort)** spike sorting interface.  

#### [`barCleared`](nigeLab_evt_barCleared) ####
This is issued by the [`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress) "progress bar" object via the **`StateChanged`** event notification when the progress bar is cleared from the queue by the user clicking the "red X" on the right of the status bar (or if it is otherwise removed). In this case, the `Type` property is `'Clear'`.  

#### [`barStarted`](nigeLab_evt_barStarted) ####
This is issued by the [`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress) "progress bar" object via the **`StateChanged`** event notification. This notification occurs when the [`nigeLab.libs.nigelProgress/startBar()`](nigeLab_libs#nigelProgress) method is invoked. In this case, the `Type` property is `'Start'`.

#### [`barStopped`](nigeLab_evt_barStopped) ####
This is issued by the [`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress) "progress bar" object via the **`StateChanged`** event notification when the job is completed and the status bar invokes the `indicateCompletion` event. In this case, the `Type` property is `'Stop'`.   

#### [`figButtonUp`](nigeLab_evt_figButtonUpEventData) ####
This is not currently used, but could be used to notify of the "click type" as a custom `ButtonUp` function.  

#### [`jobCompleted`](nigeLab_evt_jobCompleted) ####
This is used to update the status of graphical progress bars ([`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress)) that are used in the "Queue" panel of `nigeLab.libs.DashBoard` ([nigelDash](UI_Main)). The [`nigeLab.libs.remoteMonitor`](nigeLab_libs#remoteMonitor) issues the **`JobCompleted`** event notification, which triggers this event data.  

#### [`progressChanged`](nigeLab_evt_progressChanged) ####
The **`ProgressChanged`** event notification is issued by [`nigeLab.Block/reportProgress()`](Block_reportProgress) when the relative completion progress (ranging between 0 and 100) of a particular `doMethod` (or any method that uses `reportProgress`) has increased by some fixed minimum increment. This primarily interacts with [`nigeLab.libs.nigelProgress`](nigeLab_libs#nigelProgress), where the value of evt.progress is used to fill the "%" value on the right, and the value of evt.status is used to fill the middle text of the progress bar.  

#### [`spikeAxesClicked`](nigeLab_evt_spikeAxesClicked) ####
Issued alongside the **`SpikeAxesSelected`** event when the user clicks on a graphical axes object that is related to a given spike cluster index; typically mediated by [`nigeLab.libs.SpikeImage`](nigeLab_libs#SpikeImage), which has all the spike axes in it.  
 
#### [`splitCompleted`](nigeLab_evt_splitCompleted) ####
This event is paired with the **`SplitCompleted`** event that is issued once the "split multi-animal blocks" procedure is completed using the [`nigeLab.libs.splitMultiAnimalsUI`](nigeLab_libs#splitMultiAnimalsUI).  

#### [`statusChanged`](nigeLab_evt_statusChanged) ####
This event data is issued alongside the **`StatusChanged`** event that is invoked by [`nigeLab.Block/reportProgress()`](Block_reportProgress). It allows update of graphical elements associated with the Status of a particular **[Field](nigeLab_Concepts_Field)**.  

#### [`toggleClusterVisible`](nigeLab_evt_toggleClusterVisible) ####
This event is typically issued during spike sorting when the checkbox of a particular SpikeImage axes is toggled on or off. This removes the corresponding points from being plotted on all the features axes, and prevents them from being "circled" during any convex hull polygon "cutting" that might otherwise trigger a change of clusters for those spikes. It is issued alongside the **`VisionToggled`** event of [`nigeLab.libs.SpikeImage`](nigeLab_libs#SpikeImage).  

#### [`treeSelectionChanged`](nigeLab_evt_treeSelectionChanged) #### 
This is issued with the **`TreeSelectionChanged`** event notification of [`nigeLab.libs.DashBoard`](nigeLab_libs#DashBoard) any time the `nigeLab.libs.DashBoard.Tree` uiw.widgets.Tree object is clicked and the selection (highlighted nodes, which correspond to the currently-selected [`nigeLab.Block`](nigeLab_Block) objects) is changed.
