# -- Deprecated --

## Two building blocks
The two main kinds of objects you need to learn about to get up and running with this package are the "Tank" and "Block" objects (nomenclature shamelessly borrowed from TDT).  
	
* **Tank**
  * A set of experimental recordings that all relate to the same project or overall experiment are part of a tank. Creating a Tank object and pointing it to the directory where individual recorded data folders reside allows you to have a single object that you can use to efficiently organize your data for further analyses.
		
* **Block**
  * A single experimental recording with a preset format. A Tank object could contain multiple Blocks; the Blocks have methods for viewing data specific to a single recording whereas the Tank contains methods for aggregating data from multiple Blocks. 

***

### Tank Structure ###  
A Tank is a parent folder that contains one or more files as they are produced from the particular acquisition hardware and software used during data collection.
![](https://github.com/m053m716/ePhys_packages/blob/master/%2BnigeLab/img/TankBlockHierarchy_Initial.JPG "Fig. 1: Raw Tank acquisition hierarchy")
_**Figure 1:** Raw Tank hierarchy with acquisition files or folders._  

During the conversion process from raw acquisition file binaries to Matlab single-channel stream files, a second path is used to separate processed data from the initial data location. 

The file structure is similar to the initial acquisition recording structure, except that certain metadata, such as the Animal ID, are extracted automatically and used to sub-divide the recordings into Block folders. 

Because implants vary from animal-to-animal in details like the type of array or certain wires that are bad, these metadata can be stored in the individual Animal sub-folder. 

The Tank-level folder may also contain metadata files with a general description of the overall experiment as well as a file that indicates how the naming convention should be translated into metadata for downstream analyses. 

Although disk memory could be saved by keeping a single stream saved (or even just keeping everything in the raw binary format and reading it out every time), doing it this way makes it faster to work with in Matlab and prevents us from having too much data in the workspace at a given time as well.
![](https://github.com/m053m716/ePhys_packages/blob/master/%2BnigeLab/img/TankBlockHierarchy_Overview.JPG "Fig. 2: Processed Tank-Block hierarchy")
_**Figure 2:** Processed Tank-Block folder hierarchy overview._  
  
---  
### Block Structure ### 
![](https://github.com/m053m716/ePhys_packages/blob/master/%2BnigeLab/img/BlockStructure_Overview.JPG "Fig. 3: Block file hierarchy")
_**Figure 3:** Block folder and file hierarchy overview, after data processing and extraction has been applied to a recording file. The string inset at the top-right of the figure shows the recording naming convention used by the Nudo Lab (Cortical Plasticity Lab) at the University of Kansas Medical Center. The legend inset at the top-left of the figure shows the type(s) of file that are contained within a particular sub-folder or general grouping of types of files._   