# Concepts #
Some organizational concepts about `nigeLab` for developers.

## Dynamic Structure ##
`nigeLab` takes advantage of metadata (particularly, naming metadata) parsing to dynamically create and assign struct field names and values. Until `+config` is available, this feature is basically implemented in the `+defaults` **[package](nigeLab#defaults)**.  

### Dynamic Assignment: `Block` ###
At the `Block` level, `nigeLab` uses three key concepts for dynamic variable parsing and assignment. Follow the links below for more information about each:
* **[Field](nigeLab_Concepts_Field)**
* **[FieldType](nigeLab_Concepts_FieldType)**
* **[FileType](nigeLab_Concepts_FileType)** 
* **[Metadata Parsing](nigeLab_Parsing)**