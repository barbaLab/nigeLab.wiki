## Filename considerations
For `nigeLab`, the two essential identifiers that must be parsed from the filename are:
* `AnimalID` - an identifier that indicates which animal the recording was taken from
* `BlockID` - an identifier or tag that indicates what recording it is  
Suggested naming schemes with 'R20-01' for `AnimalID` and '0' for `BlockID` with a date might look like 'R20-01_0_2020_06_21'
You can set up your naming convention under **[`Block.m`](nigeLab_Parsing_Block)**, but there is also a **[GUI](nigeLab_namingConfigurator)** that will help you rename your recordings if the names do not match the defaults set in the file

## About `SpecialMeta`

The `pars.Block.SpecialMeta` structure lists the field names that have "special" parsing under `pars.Block.SpecialMeta.SpecialVars`. These designated fields should have the following sub-fields:

* `.vars` : What variables (parsed from the filename using `pars.NamingConvention`) should be included in creating the new field identifier?
* `.cat` : How are the parsed variables that go into the identifier concatenated? (Typically, `'-'` is good)

These "special" metadata use the `VarExprDelimiter` cell array to split up the "special variables" into corresponding metadata; that way if there is a "coarse" parsing (e.g. using '_' to denote variables that correspond to some fixed thing like a video angle or trial block metadata), each "coarse" element can have a "nested" fine element (e.g. if the coarse parsed variable value is 'Left-A', the "fine" parsed variable values are 'Left' and 'A').

