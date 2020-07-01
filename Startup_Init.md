# Initializing Data
## Step 1: Initialize a `nigeLab.Tank` object
If you want to use your own data, you need to understand the `Tank`, `Animal`, and `Block` organization. It may be helpful to look at the **[demo recordings and script](Startup_Install_Demo)** first. Otherwise, simply make sure htat `nigeLab` and the `+nigeLab` package are on your current Matlab `path` (this is done by either navigating your current folder to the folder containing the `+nigeLab` folder, or by adding that folder to the path using the `addpath()` Matlab function). Once you have `nigeLab` on the path, there are a few ways to initialize your Tank:

* Option 1: In the Matlab Command Window, enter
```matlab
% You can specify path info as arguments, 
% i.e. (for block construction only)
% >> blockPath = fullfile('recdrive/tankname/ANIMAL-ID/recording.rhd');
% >> animalPath = fullfile('savedrive/tankname/ANIMAL-ID/');
% >> blockObj = nigeLab.Block(blockPath,animalPath);
%
% or (for tank construction directly)
% >> tankRecPath = fullfile('recdrive/tankname/'); % Folder with animals
% >> tankSavePath = fullfile('savedrive/'); % Folder to contain tankname
% >> tankObj = nigeLab.Tank(tankRecPath,tankSavePath);
%
% otherwise it brings up a selection UI:
tankObj = nigeLab.Tank(); 
```
* Option 2: Bring up **[nigelDash](UI_Main)** using the Matlab Command Window to enter
```matlab
nigelDash = nigeLab; % Easy!
% Next step is optional. You could work entirely
tankObj = nigelDash.Tank; % from the GUI as well.
```

_Note: depending upon how large your `Tank` is, this could take some time; however, in general it should only take a few minutes._

...

(_To be continued; WIP 2019-12-31_)
