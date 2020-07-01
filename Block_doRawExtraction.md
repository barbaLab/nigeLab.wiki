# doRawExtraction #

Method of **[nigeLab.Block](nigeLab#Block)**. Creates the **[Hybrid](nigeLab_Concepts_FileType#Hybrid)** files containing unfiltered electrophysiological recording signals that are linked to **[Raw](nigeLab_Concepts_Field#Raw-back-to-list)**. 

## Usage

This method should hopefully be invoked from the **[GUI](UI_Main)** most of the time. Since it is one of the more memory-intensive methods, it may be a good idea to run as a remote job on the **Isilon** by configuring the relevant **[Queue](nigeLab#queuem)** parameters. 

```Matlab
blockObj = nigeLab.Block;
blockObj.doRawExtraction;
```