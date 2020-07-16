# Installation #

We want to be sure that the installation process is as simple as possible. 

## 1) Download
`nigeLab` uses **[Git LFS](https://docs.github.com/en/github/managing-large-files/about-git-large-file-storage)**. You will have to install `Git LFS` on your local machine in order to ensure that `nigeLab` runs correctly. See instructions **[here](Config_GitLFS)** for installing `Git LFS` and ensuring that it is initialized with `nigeLab`.

### For New Users ###

Please download the latest **[release](https://github.com/m053m716/ePhys_packages/releases)** and unzip it where you would like `nigeLab` to run.

### For New Developers ###
You can easily fork this repository, clone it or download it as ZIP file. If this is your first github experience, take a look at these tutorials on how to **[fork](https://help.github.com/en/articles/fork-a-repo)** or **[clone](https://help.github.com/en/articles/cloning-a-repository)**. 

## 2) Run 
  1. Open Matlab
  3. Run the script: **install_nigeLab.m** that can be found in *ePhys_packages\+nigeLab\setup*

### **install_nigeLab tasks**:
+ It checks if you have the required toolboxes (wavelet, signal processing and parallel toolbox). The **wavelet toolbox** is used for the feature extraction for spike sorting. The **signal processing toolbox** is mandatory (please make sure you have it). The **parallel toolbox** is not mandatory but without it you will not exploit nigeLab at maximum speed. 
+ It automatically installs the **widget toolbox** that is needed for to create the GUI. 
+ It adds the repository to your path in a permanent way

## Next
If you have not used `nigeLab` before, it is recommended to run the **[Demo](Startup_Install_Demo)** first to familiarize yourself with the structure of `nigeLab`.