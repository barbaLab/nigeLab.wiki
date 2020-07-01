# Contributor Guidelines
Part of the impetus behind developing **`nigeLab`** was to facilitate the exchange of analytical techniques between members of the KUMC and IIT groups. Having a unified framework for development would mean that analyses would be more reproducible, without multiple engineers re-inventing the same methods, while simultaneously providing a good on-boarding tool for new students. 

We are more than happy for others to contribute to **`nigeLab`**. The following are standards and practices we have established, so if you would like to contribute, please try to adhere to the conventions described below (otherwise Nigel gets grumpy).

***

## Code Guidelines
We aren't super strict about coding guidelines, but there are a few practices that we are trying to enforce currently.

### What Goes Where?
Contributions are most likely going to go as a method under the Block, Animal, or Tank classes (or, preferably, all three). The other folders contain:

* `+nigeLab/+evt` is for custom eventData that might be useful for various listeners.
* `+nigeLab/+libs` is for libraries that are helpful to the main classes, but which shouldn't be at the main level of the package as they won't be called on their own very often.
* `+nigeLab/+utils` is similar to `+nigeLab/+libs`, but is for utilities that might be more generic than the helper functions in `+nigeLab/+libs`.
* `+nigeLab/+sounds` is where custom sounds (for example different kinds of notifications) can be placed and then accessed using `nigeLab.sounds.play('soundFileName');`
* `+nigeLab/setup` contains code for installing nigelab and running a demo.

### Capitalization
* Methods & Functions are generally camel-case, with the first letter always lower-case (e.g. `linkADC(blockObj)`).
* Inside the code, variables are generally lower-case, but there might be a mixture of lower-case-starting variables that have camel-case due to not establishing conventions immediately. Matrices tend to be single (capital) letters.
* Class Properties & Functions in +defaults start with upper-case letters (e.g. `nigeLab.Block()`)

### Commenting Structure
We understand this is not always possible, for example with @Nabarb, when only the threat of physical violence will make code comprehensible. All joking aside, while not required, a suggested template for methods is as follows:

```matlab

function out = myFunction(in,varargin)
%% MYFUNCTION	Helper function to add comments to other functions.
%
%	out = MYFUNCTION(in);
%	out = MYFUNCTION(in,'NAME',value,...);
%
%  --------
%   INPUTS
%  --------
%     in          :     Function handle to poorly-documented function.
%
%
%  varargin       :     (Optional) 'NAME', value input argument pairs.
%
%  --------
%   OUTPUT
%  --------
%    out          :     Function handle to new-and-improved commented function.
%
%
% By: Freddy Barban  v1.0  MM/DD/YYYY  Original Version (R2017a)

```
Formatting in this way works well with the existing Matlab `help` and `doc` commands.

### Small Chunks Please
Ideally, a method deals with one small functionality so that the inputs and outputs are easily understood, making the code easier to organize and debug. @m053m716 far and away prefers to do pull request reviews on many small commits than on large chunks of complicated code. 

### Hard-Coded Parameters in +defaults
Any hard-coded parameter that is used should go in the associated function within `+nigeLab/+defaults`. For example, the decimation and interpolation values for the cascaded filters applied to downsample LFP data are in `+nigeLab/+defaults/LFP.m`. 

Any file in `+defaults` should return a struct, `pars`, which has the relevant (descriptive) field name that corresponds to the variable that would otherwise be hard-coded. This way, it is easy for users to change the "configuration" by changing hard-coded values that should all reside in one place (the +defaults folder).


***


## Git Guidelines


### Issues
If you are unsure whether to contribute, or have any questions, please submit an [Issue](https://github.com/m053m716/ePhys_packages/issues/new/choose). Likewise, if you find a BUG in our code, please let us know by submitting a [bug report](https://github.com/m053m716/ePhys_packages/issues/new?assignees=Nabarb%2C+m053m716&labels=bug&template=bug_report.md&title=%5BBUG%5D).

### How to contribute (external)
1. Fork this repository.
2. Make a branch with the naming convention `feature/thingYouAreAdding`
3. Add whatever thing you want to this branch. 
4. When you are done, issue a Pull Request to the `develop` branch for your branch. Code goes into `develop` first as an "unstable working" version until it has been tested for a while. Once a feature has been working in the `develop` branch for a while, we will review it to add to the master branch. 

### How to contribute (internal collaborators)
1. Clone this repository (instead of fork).
2. Work as described in steps above.

### Hotfixes
There will probably be bugs for code in the `develop` branch, since it may not be tested for all systems or workflows initially by whomever contributes it. To fix bugs in `develop` branch directly (without a new `feature` branch), make a sub-branch `develop/bugIdentifier` with something that generically identifies the bug. Once you have fixed the bug, issue a pull request to merge back into `develop` as described above. 

### Pull Requests
Any commit that is merged to the master branch must first pass at least one successful code review from @m053m716, @Nabarb, or @sbuccelli. 
