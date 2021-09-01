# `Spike Detection Configuration` #
> _Tests and sets parameters prior to SD execution_

![image](https://user-images.githubusercontent.com/65619543/131698260-24d94a58-6afe-4630-8118-7dac34ddcdca.png)

## Tutorial
* Open with `nigeLab.libs.configSD(blockObj)`
* Automatically samples 1 minute from selected channel
* Adjust the sample time by moving the scroll bar in the bottom-right control panel
* Selecting "Resample" will randomly show another sample period from the same channel 
* Choose spike detection method and set parameters
* Press "SD" button to test-run on the sampled data
* Spikes identified with the method is labeled in the window with a red asterisk
* Artefactual data is highlighted with a green line
* Artifact rejection can be adjusted by changing the parameters in the bottom panel
* Re-run any changes by pressing the "ArtRej" button
* Spike profiles are also shown in a sub-panel 
* When you are satisfied with the SD parameters, use "Export" to apply settings to the spike detection function