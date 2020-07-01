# FileType #
(_Current as of **2019-11-23**_)  
Each matching element of **[FieldType](nigeLab_Concepts_FieldType)** and **[Field](nigeLab_Concepts_Field)** has a corresponding element in the **[FileType](nigeLab_Concepts_FileType)** cell array defined in **[nigeLab.defaults.Block](nigeLab#blockm)**. Currently, there are **four** unique elements that **[FileType](nigeLab_Concepts_FileType)** may correspond to, and these relate to the usage of the principal data storage library class, **[nigeLab.libs.DiskData](nigeLab_libs_DiskData)**. 

***  
# Contents #
1. [Hybrid](#Hybrid-back-to-list)
2. [Event](#Event-back-to-list)
3. [Other](#Other-back-to-list)
4. [Matfile](#Matfile-back-to-list)  

***  

## Hybrid ([back to list](#contents)) ##
The **Hybrid [FileType](nigeLab_Concepts_FileType)** is the main data read/write file type that is essentially the core of what makes `nigeLab` convenient.  Essentially, each **Hybrid** file contains a `1 x nSamples` vector in a single variable (`data`). Most `Channels` and all `Streams` disk files are saved using the **Hybrid [FileType](nigeLab_Concepts_FileType)**.   
See **[nigeLab.libs.DiskData](nigeLab_libs_DiskData#Hybrid)** for more details.

## Event ([back to list](#contents)) ##
The **Event [FileType](nigeLab_Concepts_FileType)** is larger than the **Hybrid [FileType](nigeLab_Concepts_FileType)**, storing a `nEvent x (nSamplesPerEvent+4)` matrix in a single variable (`data`). On the saved **Event** disk file, the first column of `data` corresponds to **[type](nigeLab_libs_DiskData#type)**; the second column of `data` corresponds to **[value](nigeLab_libs_DiskData#value)**; the third column of `data` corresponds to **[tag](nigeLab_libs_DiskData#tag)**; the fourth column of `data` corresponds to **[ts](nigeLab_libs_DiskData#ts)**; and the remaining columns correspond to **[snippet](nigeLab_libs_DiskData#snippet)**.   
See **[nigeLab.libs.DiskData](nigeLab_libs_DiskData#Event)** for more details.

## Other ([back to list](#contents)) ##
The **Other [FileType](nigeLab_Concepts_FileType)** is primarily in use for the **[Notes](nigeLab_Concepts_Field#Notes-back-to-list)**, **[Probes](nigeLab_Concepts_Field#Probes-back-to-list)**, and **[Video](nigeLab_Concepts_Field#Video-back-to-list)** `Field` members, this just denotes any other "non-standard" datatype (`*.txt`, `*.xlsx`, and `*.mp4` or `*.avi`, in each previous example).

## Matfile ([back to list](#contents)) ##
_Possibly deprecated._ The **Matfile [FileType](nigeLab_Concepts_FileType)** was the original **[nigeLab.libs.DiskData](nigeLab_libs_DiskData)** type that was used to store data streams.   
See **[nigeLab.libs.DiskData](nigeLab_libs_DiskData#Matfile)** for more details.
