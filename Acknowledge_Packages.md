## Open-source Contributions ##
This work would not have been possible without the following open-source packages and functions (in no particular order):

* **[`FilterM`](https://it.mathworks.com/matlabcentral/fileexchange/32261-filterm)** Copyright (c) 2011, [Jan Simon](https://www.mathworks.com/matlabcentral/profile/authors/869888-jan) 
  + We took advantage of the fast digital filter to perform the pre-processing stage.  

* **[`Scrollable GUI panels`](https://it.mathworks.com/matlabcentral/fileexchange/68325-attachscrollpanelto-add-scroll-panel-to-a-uipanel-or-axes)** Copyright (c) 2018, [Yair Altman](https://undocumentedmatlab.com/) 
  + We used this for the GUI. This code places the specified `uicontrol` or `uipanel` inside a panel with a scroll bar. Take a look at [undocumented Matlab](https://undocumentedmatlab.com/) by Yair Altman (sometimes referenced as **YMA** in our comments) for other useful code.  

* **[`InPolygon MEX`](https://it.mathworks.com/matlabcentral/fileexchange/20754-fast-inpolygon-detection-mex)** Copyright (c) 2009, [Guillaume JACQUENOT](https://www.mathworks.com/matlabcentral/profile/authors/1078117-guillaume-jacquenot) 
  + This MEX file implements a fast detection of points inside a polygonal region. It may be deprecated for more-recent Matlab versions, but we would like to acknowledge it here regardless since it was very helpful during development. 

* **[`SPC`](https://github.com/csn-le/wave_clus)** from wave_clus by Quian Quiroga. 
  + **Paper:** _[A novel and fully automatic spike sorting implementation with variable number of features.](https://doi.org/10.1152/jn.00339.2018)_ F. J. Chaure, H. G. Rey and R. Quian Quiroga. Journal of Neurophysiology; 2018.  
  + We make use of this in the `doAutoClustering` method, if the `'SPC'` option is set in `+defaults/AutoClustering.m`  

* **[`Freedrawhand`](https://it.mathworks.com/matlabcentral/fileexchange/7347-freehanddraw)** Copyright (c) 2009, [Brett Shoelson](https://www.mathworks.com/matlabcentral/profile/authors/845693-brett-shoelson) 
  + This function draws smooth lines freehand on images or plots and returns the handle and xy data of the line object.  

* **[`cprintf`](https://it.mathworks.com/matlabcentral/fileexchange/24093-cprintf-display-formatted-colored-text-in-the-command-window)** Copyright (c) 2015, [Yair Altman](https://undocumentedmatlab.com/) 
  + This code displays `sprintf`-formatted strings in the Command Window using the specified color/underline style.  

* **[`getopt`](http://mathforum.org/epigone/comp.soft-sys.matlab/sloasmirsmon/bp0ndp$crq5@cui1.lmms.lmco.com)** by dgleich 2003. 
  + The function returns a modified properties structure, given an initial properties structure, and a list of paired arguments. It is useful for parsing variable-length method input arguments.   

* **[`DataHigh`](https://users.ece.cmu.edu/~byronyu/software/DataHigh/download.html)** by [Benjo Cowley](https://github.com/BenjoCowley/DataHigh) and [Byron Yu](https://users.ece.cmu.edu/~byronyu/software/DataHigh/publications.html)
  + **Paper:** _[Graphical user interface for visualizing and interacting with high-dimensional neural activity](https://iopscience.iop.org/article/10.1088/1741-2560/10/6/066012)_, by B. R. Cowley, M. T. Kaufman, Z. S. Butler, M. M. Churchland, S. I. Ryu, K. V. Shenoy, and B. M. Yu. J Neural Eng, vol. 10, 2013, 066012.  
  + **Paper:** _[Gaussian-process factor analysis for low-dimensional single-trial analysis of neural population activity](http://users.ece.cmu.edu/~byronyu/papers/YuJNP2009.pdf)_, by B. M. Yu, J. P. Cunningham, G. Santhanam, S. I. Ryu, K. V. Shenoy*, and M. Sahani*. J Neurophysiol, vol. 102, 2009, pp. 614-635.
  + We drew inspiration from this excellent toolkit in the `HighDimsUI` for visualizing high-dimensional spike waveform snippets for sorting spike clusters in a high-dimensional space using `nigeLab.Sort`  

* **[`Widget Toolbox`](https://it.mathworks.com/matlabcentral/fileexchange/66235-widgets-toolbox)** Copyright (c) 2019, The MathWorks, Inc. Modular components and controls to efficiently develop advanced user interfaces in MATLAB.  
  + Most user interfaces make use of components from this toolbox, which may be deprecated for versions of Matlab more recent than R2017a (which was primarily used during development).  

* **[`Simple Clust`](https://github.com/open-ephys/simpleclust)** [Jakob Voigts](http://jvoigts.scripts.mit.edu/blog/about/) (v0.5, 2013) 
  + I don't think anything from simple_clust.m was implemented directly in the current version of `nigeLab`, but this toolkit was a source of inspiration for the "progress load circle" and (more importantly) the "flattening" procedure that allows cluster cutting on millions of spikes at a time in a more efficient way.

* **[`Rollover effect on pushbuttons`](https://www.mathworks.com/matlabcentral/fileexchange/11589-rollover-effect-on-pushbuttons)** by [Laurent Vaylet](https://www.mathworks.com/matlabcentral/profile/authors/870518-laurent-vaylet) (2020). MATLAB Central File Exchange. Retrieved January 3, 2020. 
  + This was adapted and used in the `nigelDash` interface to allow "mouse-over" highlight on `nigelButton` class.

* **[`Get Git Info`](https://www.mathworks.com/matlabcentral/fileexchange/32864-get-git-info)** Copyright (c) 2011 [Andrew Leifer](https://www.mathworks.com/matlabcentral/profile/authors/1946962-andrew)
  + This was used to associate versioning/release numbers with `nigelObj` objects.

* **[`LinePlotReducer`](https://www.mathworks.com/matlabcentral/fileexchange/40790-plot-big)** Copyright (c) 2015 by [Tucker McClure](https://www.mathworks.com/matlabcentral/profile/authors/781437-tucker-mcclure)  
  + This was used to reduce the graphics burden of some of the user interfaces, such as `nigeLab.libs.TimeScrollerAxes`  


---


**Please let us know if we have forgotten anyone!**