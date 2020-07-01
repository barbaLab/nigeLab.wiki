# `Sort`
> _Curate spike trains from multiple long recordings efficiently._

## Spike Sorting Interface
_WIP - This page is currently under construction..._

### Tutorial
From the nigelDash dashboard select the element you want to sort, right click to open the operations menu and select sort. The dashboard will close and the sorting interface will pop up. The main interface is composed by two figures:
#### SpikeImage
Here all the available clusters are shown in the time domain.
The maximum number of allowed clusters per channels is 9, with the first one being a noise cluster. 
#### FeaturesUI
Here all the available clusters are shown in the features domain. The 2-D plot shows a projection of the spikes in a two dimensional plane inside the n-dimensional feature space you have selected. The 3-D plot shows the same data expanded through time. 


### Shortcuts
Description  | Shortcut 
--------------|------------------
Recluster | Ctrl + R
Save | Ctrl + S
Checkpoint | Spacebar
Undo | Ctrl + Z
Move all to cluster [1-8] | Ctrsl + [1-8]
Move to noise  | Ctrl + N