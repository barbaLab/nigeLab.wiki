## Example: LFP Decimation ##
**--deprecated--**
1. We have obtained a recording using an amplifier sampling rate (`fs`) of 30,000 Hz.  
2. We wish to decimate the recorded signal to a frequency of 1,000 Hz for **LFP** analysis.  
3. In **`nigeLab.defaults.LFP`**, we can set the decimation factor, using **`pars.DecimateCascadeM`**:
  * `pars.DecimateCascadeM=[5 3 2];`
4. We can also set the number of cascaded sections for each decimation, using **`pars.DecimateCascadeN`**:
  * `pars.DecimateCascadeN=[3 5 5];`


# to be completed