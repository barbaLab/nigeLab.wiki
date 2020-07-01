# -- Deprecated --

After instantiation of a tank, animal and block structure you may need to change something that can prevent the correct use of the tank. In order to avoid weird behaviors you need to run `updatePaths` at the tank, animal or block level depending on what you changed.

Cases in which you need to **updatePaths**:

+ **if you move the entire tank to a different location**. Steps:
  * *cut and paste* the entire folder with all the analysis to a different location: *NewFolderPath*
  * load the tank in Matlab
  * run `tank.updatePaths('NewFolderPath')`. This command will update all the Paths from Animal to Block accordingly.
+ **if you change the name of an animal**. Steps:
  * e.g. to change name of the second animal of the tank, run: `tank.Animals(2).Name = 'NewName';`
  * then run `tank.Animals(2).updatePaths` or, equivalently `tank.updatePaths`
  * note: this will not affect the radix of the name of each block. But will modify the .meta field in each Block
+ **if you change the name of a block**
  * e.g. to change name of the first block of the second animal of the tank, run: `tank.Animals(2).Blocks(1).Name = 'NewName';`
  * then run `tank.Animals(2).Blocks(1).updatePaths` or, equivalently `tank.updatePaths`