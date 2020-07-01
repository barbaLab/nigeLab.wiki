# In Progress
_Current **[project](https://github.com/m053m716/ePhys_packages/projects/3)** goals for 2019 collaboration_

## Fix Dependency Issues
With added complexity of toolkit, need to introduce something to ease the integration with other workflows.  
* **Addressed** 
  + _Added_: `nigeLab.Pars.doActions` and `nigeLab.Block/checkActionIsValid`
    - See **[wiki page](Collab_W2019_DoActions)**  

## Fix `qOperations` Remote Issues
Good work by **FB** to resolve some issues with queueing remote jobs to the Isilon and getting the progress bars to update on the `Dashboard` interface. Unfortunately this problem persisted and was pretty frustrating. 
* **Addressed** 
  + _(We were literally missing one '/' in `nigeLab.utils.getNigelPath`; that caused it to hang on `nigeLab.Block/updateParams` because it couldn't find `nigeLab.defaults` and so popped up a user-interface; I think that UI had been commented out previously, so that's on me --MM)_ 
  + Able to run extraction on the Isilon (_2019-12-31_)
    - See **[wiki page](Collab_W2019_SettingUpRemote)**  

## Add [Video Sync](Collab_W2019_VidSync)
Need to be able to easily sync a video file with an extracted nigel `Block` so that behavioral experiments can be analyzed.
* **Addressed/In Progress**: 
  + _Added_: `alignVideoManual` interface as method of `nigeLab.Block` that lets you click and "drag" the digital stream with reference to the "current video frame" marker so that you can manually adjust the offset between neurophysiological recording and video record as needed.
    - See **[wiki page](UI_Video_Align_Manual)**
  + _In Progress_: `alignVideoLED` interface that lets you set **ROI** bounding box on known LED regions so that sync can be automatically performed or approximated instead of manually (particularly for multiple videos on same recording).
    - See **[wiki page](UI_Video_Align_LED)**

## Add [Behavioral Scoring Interface](Collab_W2019_VidSync)
Need to port previous scoring interfaces (CPLTools) to NigeLab (already partially done with `scoreVideo.m` in `+libs`)
* **Addressed/In Progress**:
  + _Added_: `scoreVideo` interface as a method of `nigeLab.Block`, which allows user to tag metadata onto different video frames so that it can be precisely co-registered with the neurophysiological data.
    - See **[wiki page](UI_Video_Scoring)**

## Add Behavior "Video Streams"
For example, DeepLabCut kinematics streams from markerless tracking.
* **In Progress**:
  + _Added_: `VideosFieldType` (**[wiki](UI_Video_VideosFieldType)**) and `VidStreams` (**[wiki](UI_Video_VidStreams)**) classes to track videos and associated streams.
    - See **[wiki page](UI_Video)** (overview)