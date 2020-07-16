## Filename considerations
For `nigeLab`, really the only two identifiers that must be parsed from the filename are:
* `AnimalID` - An identifier that indicates which animal the recording was taken from, and
* `RecID` - An identifier or tag that indicates what recording it is.  
However, even these two "special" fields of the `Block.Metadata` property will be automatically "parsed" using a random alphanumeric `char` array if they are not explicitly configured in `+nigeLab/+defaults/Block.m`. So in general, you don't have too much to worry about; however, there are some considerations which you may find helpful as you think about how to name your files in a series of recordings toward a particular experiment:
...
*to be continued*

## About `SpecialMeta` ##

Once you've decided if there are similar (or identical) important identifiers for your experimental recordings, you should configure those identifiers using the `.Pars.Block.SpecialMeta.SpecialVars` cell array and `.Pars.Block.SpecialMeta` struct parameters. `.Pars.Block.SpecialMeta.SpecialVars` simply lists the field names of `.SpecialMeta` that should have "special" parsing. Any such field is required to have the following sub-fields:

* `.cat` : How are the parsed variables that go into the identifier concatenated? (Typically, `'-'` is good)
* `.vars` : What Variables (that have been parsed from `.Pars.Block.DynamicVarExp`) should be included in creating the identifier?

These "special" metadata use the `VarExprDelimiter` cell array to split upt the "special variables" into corresponding metadata; that way if there is a "coarse" parsing (e.g. using '_' to denote variables that correspond to some fixed thing like a video angle or trial block metadata), each "coarse" element can have a "nested" fine element (e.g. if the coarse parsed variable value is 'Left-A', the "fine" parsed variable values are 'Left' and 'A').

