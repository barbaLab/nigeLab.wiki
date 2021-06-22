## Filename considerations
For `nigeLab`, the two essential identifiers that must be parsed from the filename are:
* `AnimalID` - an identifier that indicates which animal the recording was taken from
* `RecID` - an identifier or tag that indicates what recording it is  
Suggested naming schemes with `'R20-01'` for `AnimalID` and `'0'` for `RecID` with a date might look like `'R20-01_0_2020_06_21'`
You can set up your naming convention under **[`Block.m`](nigeLab_Parsing_Block)**, but there is also a **[GUI](nigeLab_namingConfigurator)** that will help you rename your files if the name does not match the defaults set in the file

## About `SpecialMeta` ##

Once you've decided if there are similar (or identical) important identifiers for your experimental recordings, you should configure those identifiers using the `.Pars.Block.SpecialMeta.SpecialVars` cell array and `.Pars.Block.SpecialMeta` struct parameters. `.Pars.Block.SpecialMeta.SpecialVars` simply lists the field names of `.SpecialMeta` that should have "special" parsing. Any such field is required to have the following sub-fields:

* `.cat` : How are the parsed variables that go into the identifier concatenated? (Typically, `'-'` is good)
* `.vars` : What Variables (that have been parsed from `.Pars.Block.DynamicVarExp`) should be included in creating the identifier?

These "special" metadata use the `VarExprDelimiter` cell array to split upt the "special variables" into corresponding metadata; that way if there is a "coarse" parsing (e.g. using '_' to denote variables that correspond to some fixed thing like a video angle or trial block metadata), each "coarse" element can have a "nested" fine element (e.g. if the coarse parsed variable value is 'Left-A', the "fine" parsed variable values are 'Left' and 'A').

