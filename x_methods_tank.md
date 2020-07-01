## -- Deprecated --

### List of Tank Methods 
+ [Tank](#tank-1)  
+ [doRawExtraction](#doRawExtraction) 

+ Spike-related methods
  + [doUnitFilter](#doUnitFilter)
  + [doReReference](#doReReference)
  + [doSD](#doSD)
  + [doAutoClustering](#doAutoClustering)
+ LFP-related methods
  + [doLFPExtraction](#doLFPExtraction) 



+ [list](#list)  
  
---  
  
#### [Tank](#tank-1)
Construct the Tank Class object.

```Matlab
tank = nigeLab.Tank; % Will prompt Tank selection UI
```  
You will be asked to select:
1) The **source folder** containing all animals. For each animal you need a folder containing the recordings (Intan or TDT) which will become the blocks of your data structure.
2) The **destination folder** where nigeLab will put all the files. We reccomend to create a specific folder but you can also select the same folder of step 1.
 
Once you've completed step 1 and 2, nigeLab creates a new folder **with the same name of the source folder** within the destination folder.

You can create a programmatically... **TO CHECK**

```Matlab
tank = nigeLab.Tank('DIR','C:/Tank/Folder/Path');
```  
---  
  
#### [doRawExtraction](#doRawExtraction) 
Convert raw acquisition files, on all Animals and all Blocks within the Tank, to Matlab Block file hierarchical structure. It automatically saves those files (1 file x channel) within a subfolder (**CurrentBlockName_RawData**) within the corresponding block folder.

```Matlab
% Begin conversion with current Tank properties
flag = tank.doRawExtraction;
```
If all blocks within Tank are converted correctly, flag will be TRUE.

---  

#### [doUnitFilter](#doUnitFilter)
Perform multi-unit bandpass filter for spike detection for all Animals and Blocks within Tank.
```Matlab
flag = tank.doUnitFilter;
```  
---  

#### [doReReference](#doReReference)
Perform common-average re-reference for all Animals and Blocks within Tank.
```Matlab
flag = tank.doReReference;
```  
---  

#### [doSD](#doSD)
Perform spike detection and feature extraction (wavelet decomposition) on all Animals and all Blocks within the Tank
```Matlab
% Start spike detection and feature extraction
flag = tank.doSD;
```
If all blocks within Tank are successfully completed, flag will be TRUE.

---  

#### [doAutoClustering](#doAutoClustering)
Perform automatic spike clustering (based on SPC) on all Animals and all Blocks within the Tank
```Matlab
% Start spike detection and feature extraction
flag = tank.doAutoClustering;
```
If all blocks within Tank are successfully completed, flag will be TRUE.

---  

#### [doLFPExtraction](#doLFPExtraction) 
Decimate raw acquisition files to reach a sampling rate of 1kHz.

```Matlab
% Begin decimation with current Tank properties
flag = tank.doLFPExtraction;
```
If all blocks within Tank are decimated correctly, flag will be TRUE.

---  

#### [list](#list)  
List all Animals in Tank showing Properties: **'Animals', 'Recording_date'; 'RecordingType'; 'NumberOfBlocks'; 'NumberOfChannels'; 'Status'**

```Matlab
tank.list;
```  

If you want to get this variables in a table you can ask for an output:

```Matlab
tank_properties = tank.list;
```
---  


