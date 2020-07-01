# doAutoClustering #
Method of **[nigeLab.Block](nigeLab#Block)**. Generates the data linked to **[Clusters](nigeLab_Concepts_Field#Clusters-back-to-list)**. 

## Usage
Ultimately, this should be invoked from the `Dashboard` graphical user interface.

```Matlab 
blockObj = nigeLab.Block;
% Assuming that raw extraction, filtering, and spike detection are already completed...
blockObj.doAutoClustering;

```