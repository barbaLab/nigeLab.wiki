## Filename considerations
For `nigeLab`, really the only two identifiers that must be parsed from the filename are:
* `AnimalID` - An identifier that indicates which animal the recording was taken from, and
* `RecID` - An identifier or tag that indicates what recording it is.  
However, even these two "special" fields of the `Block.Metadata` property will be automatically "parsed" using a random alphanumeric `char` array if they are not explicitly configured in `+nigeLab/+defaults/Block.m`. So in general, you don't have too much to worry about; however, there are some considerations which you may find helpful as you think about how to name your files in a series of recordings toward a particular experiment:
...
*to be continued*